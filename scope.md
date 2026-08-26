# dockedpip scope

Append-only. If a decision changes, add a new dated entry saying what changed
and why — never edit or delete an earlier entry.

## 2026-08-26 — Concept: inset-driven docked PiP for crDroid (blazer)

**Context:** normal Android PiP is a small unanchored floating window that
tends to end up tucked at a screen edge, occluding whatever's under it. Idea
originated from wanting something that displaces the foreground app's layout
cleanly instead — closer to how the on-screen keyboard pushes content out of
the way than to how a floating PiP window overlaps it. Reached through a long
back-and-forth (several rejected intermediate mechanisms below); this entry
captures the settled concept before any code is written. crDroid tree is
`~/homelab/crDroid` (see `docs-consolidated/70-crdroid-rom.md`); ROM is
platform-signed with the Termux key, so the platform-signing side of this is
already available.

**Rejected approaches, and why (in the order discussed):**
1. **Invent a brand-new custom `WindowInsets.Type` bit for the dock.**
   Rejected: the automatic "framework pads for you with zero app code"
   behavior in `ViewRootImpl` only applies to a small legacy-compat bucket —
   status bar, nav bar, IME (the old `systemWindowInsets()` trio). A
   brand-new type doesn't get that treatment even for legacy/non-opted-in
   apps; only apps you personally patch would ever react to it. Useless for
   arbitrary third-party apps.
2. **Masquerade the dock as the IME (`WindowInsets.Type.ime()`).** Rejected:
   IME visibility is treated as a semantic signal by code well outside insets
   dispatch — Compose's `imePadding()`, WebView's resize-on-keyboard
   handling, back-gesture-closes-keyboard, apps that pause autoplay when they
   think a keyboard opened. Faking that signal risks side effects in any app
   that special-cases "keyboard is up." It's also bottom-anchored by
   convention in every consumer, not top.
3. **Directly modify `CentralSurfaces`' own status bar height computation**
   (`frameworks/base/packages/SystemUI/src/com/android/systemui/statusbar/phone/CentralSurfaces.java`,
   `PhoneStatusBarView.java`) to grow the real status bar window. Rejected in
   favor of (4) below: this would require deciding what happens to the real
   status bar's own chrome (clock/battery/notification icons) every time the
   dock expands, and couples the feature to SystemUI's actual status bar
   layout code instead of sitting alongside it.

**Chosen mechanism (source-verified against the actual crDroid tree this
session, not just general Android knowledge):**

- The current, general vehicle for "a window declares itself as an
  additional contributor to an existing inset type" in this tree is
  `WindowManager.LayoutParams.providedInsets` — an `InsetsFrameProvider[]`
  (`@hide`, platform/SystemApi-tier, not part of the public SDK — usable
  because the dock component would be platform-signed).
  - Type: `frameworks/base/core/java/android/view/InsetsFrameProvider.java`.
  - Registration path:
    `frameworks/base/services/core/java/com/android/server/wm/DisplayPolicy.java`
    (~L1300–1328): for each `InsetsFrameProvider` a window declares, WMS calls
    `getOrCreateSourceProvider(provider.getId(), provider.getType())` — each
    provider gets its **own** `InsetsSourceProvider` keyed by a distinct id,
    separate from the real status bar's own source id, but sharing the same
    `WindowInsets.Type` bit (`statusBars()`). Aggregation unions all sources
    of a matching type, so the dock's contributed Rect adds to (not
    replaces) the real status bar's — the real status bar's own window and
    chrome stay completely untouched. This directly answers the concern from
    rejected approach (3): no coexistence problem, because there's nothing to
    coexist with — the real status bar window is unmodified.
  - Self-exclusion:
    `frameworks/base/services/core/java/com/android/server/wm/InsetsPolicy.java`
    (~L398–407) — `enforceInsetsPolicyForTarget` strips a window's own
    `providedInsets` sources from what's dispatched back to that same window,
    standard pattern, nothing dock-specific needed here.
  - `TYPE_STATUS_BAR_ADDITIONAL` (`WindowManager.java:2591`) turned out **not**
    to be the insets-declaration mechanism — in this tree it's only used for
    z-order/visibility grouping (`DisplayPolicy.java`, `WindowState.java`),
    orthogonal to `providedInsets`. Corrected mid-session; don't reuse the
    earlier framing that conflated the two.

- **Visibility without destruction** (the property that matters for keeping
  PiP video content warm across dock collapse/expand):
  `frameworks/base/services/core/java/com/android/server/wm/InsetsSourceProvider.java`
  — `setServerVisible`/`setClientVisible` → `updateVisibility()` (~L593).
  Confirmed real: a source stops contributing to the aggregated inset the
  moment it's marked invisible, independent of whether the underlying
  `WindowState`/`SurfaceControl` is destroyed. Dock collapse = flip this
  flag, not tear down the window.

- **PiP interception point:**
  `frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/pip/PipTaskOrganizer.java:801`
  — `onTaskAppeared(ActivityManager.RunningTaskInfo info, SurfaceControl
  leash)`. Reparent the PiP task's leash into the dock's own surface
  container here (`SurfaceControl.Transaction.reparent`) instead of letting
  default PiP bounds/animation apply, and apply a scale matrix
  (`tx.setMatrix()`) to fit the dock slot.

- **Expand/collapse motion:** mirror how the real IME animates, not a flat
  visibility toggle — during the transition, animate a real transform on the
  leash *in sync with* the `InsetsSourceProvider`'s reported frame shrinking
  (this is what makes the app's content visually unpad in step with the dock
  sliding, the same coordination `WindowInsetsAnimation` gives the real IME).
  Once settled at rest, stop animating and just flip
  `setServerVisible(false)` — surface stays allocated and warm, so the next
  expand doesn't pay any `MediaCodec` `setOutputSurface`/recreation cost.

**Known open risk, not yet a blocker:** apps that cache
`status_bar_height` from resources once at startup instead of listening to
live insets (old pre-insets-API pattern) will show stale top padding while
the dock is expanded — a cosmetic misalignment, not a crash, and shrinking as
API 35 edge-to-edge enforcement pushes current apps onto live insets
handling. Not designing around this; just noting it as an accepted
edge case.

**Genuinely unverified — spike before deeper implementation:**
1. **Input-hit-testing transform.** Android tracks input window
   hit-testing geometry separately from the SurfaceFlinger transform. If the
   leash is reparented/scaled into the dock without also updating the
   corresponding input window's frame/crop to match, the dock will look
   correct but eat touches in the wrong place. Located the relevant class
   this session:
   `frameworks/base/services/core/java/com/android/server/wm/InputWindowHandleWrapper.java`
   — `applyChangesToSurface(Transaction, SurfaceControl)` (~L62),
   `setTouchableRegion`/`setTouchableRegionCrop` (~L140/250), driven from
   `WindowState.updateSurfacePosition(Transaction)` (~L5279). **Still open:**
   this is all WMS-side (system_server), tied to the PiP task's own
   `WindowState` — but the leash reparenting we're doing
   (`SurfaceControl.Transaction.reparent`) happens Shell-side in
   `PipTaskOrganizer`, on the raw leash, not through `WindowState`. Need to
   confirm whether reparenting the leash alone leaves the task's
   `WindowState`/`InputWindowHandle` frame stale (most likely, since nothing
   above touches it automatically) and, if so, where in `PipTaskOrganizer` or
   `PipTransitionController` to push a matching bounds/crop update so the two
   stay in sync. Not yet spiked.
2. **Permission/allowlist for the new dock component itself.** `providedInsets`
   didn't show any dedicated extra permission check beyond normal hidden-API
   + window-add-permission gating in this pass, but per
   `reference_android_signature_permission_allowlist` this ROM has a known
   history of a *separate* signature-permission allowlist
   (`AppIdPermissionPolicy`/`etc/permissions`) that fails near-silently even
   for platform-signed components — check whether the dock's chosen window
   type needs an allowlist entry before assuming platform signing alone is
   sufficient.
3. **Window type for the dock itself** (e.g. a privileged overlay type vs.
   something in the `TYPE_STATUS_BAR_*` family) — not decided; affects
   z-ordering/focus behavior independent of the `providedInsets` mechanism.

**OTA path:** everything above lives in `frameworks/base` (WMS/Insets) and
Shell (`PipTaskOrganizer`), i.e. the system partition — no vendor/kernel
touch, ships through the existing `blazer-ota-build` gated pipeline like the
rest of this ROM's work.

**Not started.** Scoping/architecture discussion only, captured before
implementation begins, per the standing append-only-scope-doc rule (see
global `~/.claude/CLAUDE.md`).

## 2026-08-26 (same day, follow-up) — Both open spikes resolved by source reading

**Spike 1 (input hit-testing transform) — resolved, real PiP already solves
this exact problem, reuse its mechanism.** `PipTaskOrganizer.java` never
reparents/scales the leash as a bare `SurfaceControl.Transaction` on its own
— every place it does (`applyEnterPipSyncTransaction` ~L904-917,
`scheduleFinishResizePip` area ~L639-680) bundles that transaction into a
`WindowContainerTransaction` via
`wct.setBounds(mToken, destinationBounds)` +
`wct.setBoundsChangeTransaction(mToken, boundsChangeTransaction)`, submitted
together as one atomic WCT. WMS applies the bounds change (which updates the
task's real `WindowState` frame, and from there `InputWindowHandleWrapper`)
in the *same* transaction as the surface transform, so they're never allowed
to go out of sync — this is exactly how today's real PiP stays correctly
touchable while being dragged/pinch-resized by its leash. **Answer:** don't
invent anything new here — when reparenting the leash into the dock slot,
compute the dock-slot bounds as a real `Rect` and route the transform through
`WindowContainerTransaction.setBoundsChangeTransaction(mToken, tx)` the same
way, instead of applying `tx` directly to `mLeash`. No longer an open
question; still needs a live spike to confirm behavior specifically for the
"leash lives inside a foreign dock surface container" case, since existing
usages keep the leash under WMS's own PiP container — genuinely new
territory is whether `setBoundsChangeTransaction` still keeps input synced
once the leash's *parent* is your dock surface rather than the task's normal
PiP container. Test that specifically before trusting this fully.

**Spike 2 (window type / permission allowlist) — resolved, no allowlist
entry needed.** Read the full add-window permission gate:
`PhoneWindowManager.checkAddPermission()`
(`frameworks/base/services/core/java/com/android/server/policy/PhoneWindowManager.java:3778-3830`).
`TYPE_STATUS_BAR_ADDITIONAL` is explicitly listed (~L3822) in the group that
returns `ADD_OKAY` directly — comment says "the window manager will check
these" — *without* requiring `INTERNAL_SYSTEM_WINDOW`, unlike the fallthrough
default at L3829-3830 that applies to any type not in that list. Checked
`WindowManagerService.addWindow()` (~L1629-1706) for any further type-specific
gate layered on top — found none; `mPolicy.checkAddPermission()`'s result is
authoritative here. So: **use `TYPE_STATUS_BAR_ADDITIONAL` as the dock's
window type** (resolves the open "spike 3" from the first entry too) — it
passes the add-window check with no signature permission at all, meaning no
`AppIdPermissionPolicy`/allowlist entry is needed, unlike the Cybersyn
`DIAGNOSTIC`/`VIRTUAL_INPUT_DEVICE` case in
[[reference_android_signature_permission_allowlist]]. That memory's gotcha
doesn't apply here — noting explicitly so it isn't wrongly assumed to be a
blocker later. The remaining requirement is hidden-API access to
`LayoutParams.providedInsets`/`InsetsFrameProvider` (both `@hide`), which
this ROM's existing privileged system apps already solve as a standard
Android.bp platform-build pattern — not a new problem to re-solve.

**Both findings are source-reading, not runtime-verified.** Live-test once
there's an actual build: (a) does `setBoundsChangeTransaction` keep input
synced when the leash's parent is the dock's own surface, not WMS's normal
PiP container; (b) does `TYPE_STATUS_BAR_ADDITIONAL` actually add cleanly
with `providedInsets` set, end to end, on-device.

## 2026-08-26/27 — Stage B abandoned entirely; replaced by "forced states"
approach (leash never reparented, never hosted in a separate window) —
**CONFIRMED WORKING live on-device**

**Everything above this entry (Stage A's inset/displacement dock band,
Stage B v1-v4's leash-reparent-into-dock-band attempts, and the
same-session pivot to reparenting into a SysUI dynamic-bar pill instead)
is now dead — the whole `DockedPipWindowController` class was deleted, all
its wiring removed from `PipTransition`/`Pip2Module`, confirmed via
`git diff HEAD` returning byte-identical-to-stock on every file that had
carried it.** Root cause chain, for whoever picks this up needing the
full picture:

- **v1/v2 (raw leash reparent into the dock band's own
  `TYPE_STATUS_BAR_ADDITIONAL` window):** real ANR confirmed via dropbox
  (input dispatch losing focus tracking on an unrelated activity,
  Device Controls), plus SystemUI crash on swipe-dismiss. Root cause
  found later, precisely: `InputMonitor.isTrustedOverlay()` classifies
  `TYPE_STATUS_BAR_ADDITIONAL` as a trusted overlay, and
  `RootWindowContainer.notifyActivityPipModeChanged()` already marks a
  PiP task's own leash `setTrustedOverlay(true)` while pinned (stock
  AOSP, not something we caused) — reparenting one trusted-overlay
  surface inside another isn't a supported shape; `WindowManagerInternal`
  explicitly docs trusted-overlay containers as "UI completely under the
  control of the system, without 3rd party content."
- **v3/v4 (drop the reparent, `wct.setBounds()`-only into the dock
  band):** no crash, but never actually docked — `isDockEligible()`
  always bailed. Root cause never fully pinned (the test night also had
  an unrelated, pre-existing, already-mitigated `dropbear`/`tailscaled`
  boot-crash-loop contaminating that test's evidence — see Cybersyn
  profile `DropbearTailscaledCrashLoopBoot`, do not re-investigate that
  as if novel).
- **Same-session pill-hosting reparent idea (into SysUI's
  `AxDynamicBarExpandedPanel`, `TYPE_STATUS_BAR_SUB_PANEL` — confirmed
  NOT trusted-overlay, a genuinely better target type):** built
  (`Pip.dockToSurface`/`undockFromSurface` in `PipTransition`/`Pip.java`
  interface), then **fully reverted before any build/test** once the
  user's actual hard requirement surfaced: reliable pull-back-into-a-
  usable-PiP is non-negotiable, and a raw reparent has no proven reverse
  path (Shell has no supported API to recover a task's original
  WMS-tracked parent surface once manually reparented away from it).
  Never live-tested; don't resurrect without solving the undock problem
  first.

**What actually shipped, confirmed working:** two "forced states" on the
**existing, completely stock, never-reparented** PiP task, driven purely
through `PipMotionHelper`/`wct.setBounds()` — the same safe primitive
normal PiP resize/drag already uses. No leash reparent, no custom dock
window, no `DockedPipWindowController` at all.

- **`PipMotionHelper.java`**: `animateToStashedClosestEdge()` rewritten —
  side (left/right) edge auto-stash retired entirely; every stash now
  resolves to a fixed top slot next to the SysUI dynamic-bar pill:
  `STASH_TOP_X_PX = 348` (real device px, read directly off a screenshot
  — this ROM's "Hide Display Cutout" dev setting zeroes the actual
  `DisplayCutout` data at the framework level, confirmed via
  `dumpsys window displays`, so there's no live source to derive this
  from instead), height = 2× the pill's own `ChipHeight` (24dp in
  `AxDynamicBarChip.kt` → 48dp), width derived from the PiP content's
  real aspect ratio (never hardcoded — stays small regardless of source
  video shape, never reaches the cutout). `stashEndActionIfNeeded()`
  repurposed: same drag/fling-off-edge trigger condition as before,
  redirected to the top slot instead of setting a left/right state.
- **`PipTouchHandler.java`**: `animateToUnStashedState()` rewritten —
  tapping the stash slot expands to fill the width truly edge-to-edge
  (raw `mPipBoundsState.getDisplayBounds()`, NOT
  `PipBoundsAlgorithm.getInsetBounds()` — that Rect bakes in
  `config_defaultPictureInPictureScreenEdgeInsets` = 16x16dp, a
  deliberate PiP-only safety margin from the real screen edge, confirmed
  in `WindowManager/Shell/res/values/config.xml`; using it was the cause
  of a visible gap on every side in an earlier live test), top = `0`
  (absolute screen top, same starting position as the status bar itself
  — "tucked underneath it" means z-order-behind + top-aligned, NOT
  positioned below where the bar ends; got this backwards once live
  before landing on `top = 0`), height from real aspect ratio at full
  width.

**Live-verified 2026-08-26/27, user confirmed:** drag/fling PiP off
either edge → top-pinned stash next to the pill, correctly sized, no
longer the old side-stash. Tap it → expands full-width edge-to-edge,
flush under the status bar, correct aspect ratio, no reparent, no crash.

**Build/deploy notes for next time (painful lessons, don't re-learn
these):** `lunch` unconditionally calls `build_kernel()`
(`build/envsetup.sh` → `vendor/lineage/build/envsetup.sh`) on every
invocation regardless of build target, which does a full `repo init` +
`repo sync --force-sync` of the entire GKI kernel source tree over the
network — completely irrelevant to a `mka SystemUI` app-only build.
**Always export `SKIP_KERNEL_BUILD=true`** before `source
build/envsetup.sh && lunch ... && mka SystemUI`. Separately, plain
backgrounded shell builds got killed 3x mid-build for a cause that could
not be traced at the OS level after real forensics (dmesg: no OOM;
`systemd-oomd`: no action logged; `auditd`: no kill/tgkill watch rule
existed to retroactively check; no dedicated resource-limited cgroup
found) — signal was SIGTERM (graceful), not SIGKILL, ruling out resource-
exhaustion killers specifically. **Fix: launch the build via
`systemd-run --user --unit=<name> --collect --setenv=SKIP_KERNEL_BUILD=true
--working-directory=<crDroid> bash -lc "..."`** instead of a plain
backgrounded shell command — survives independently of whatever was
killing the backgrounded-task mechanism, same pattern `blazer-ota-build`
already uses for full OTA builds. Query with `systemctl --user status
<unit>` / `journalctl --user -u <unit>`; note `--collect` removes the
unit from `systemctl status` once finished (use journalctl, which
retains history, not systemctl, to check a finished build).
