# HANDOFF — Docked PiP (inset-driven, crDroid/blazer)

> For: the next agent (or the user's own future self). Machine: **comrade**
> (build), device: **blazer** (Pixel 10 Pro, crDroid). Source lives in
> `~/homelab/crDroid`, not in this directory — this directory holds
> `scope.md` (architecture decisions), this HANDOFF, and nothing else.

## Resume from here (as of 2026-08-26, late session)

**Stage A is confirmed working, live-verified on-device.** The dock window
(`providedInsets`/`TYPE_STATUS_BAR_ADDITIONAL`, no PiP wiring) correctly
displaces real app content. Not in question, don't re-verify.

**Stage B (redirecting real PiP into the dock) has been through four
iterations tonight, the last of which (v4) is built, pushed to the phone's
`/sdcard/Download/`, and NOT YET TESTED:**

- **v1** (leash reparent via raw `SurfaceControl.Transaction`, into the
  legacy `com.android.wm.shell.pip.PipTransition`): wrong file entirely —
  this device runs `enable_pip2=true`
  (`adb shell device_config list multitasking` confirms), so the real
  entry path is `com.android.wm.shell.pip2.phone.PipTransition`, a
  differently-structured class. v1's edits were dead code. Caught before
  wasting a flash cycle on it specifically, but the reparent approach itself
  survived into v2 against the *correct* file.
- **v2** (same reparent approach, correctly targeting pip2): flashed,
  tested. Real, confirmed damage — PiP visually stretched (wrong aspect
  ratio) and, on swipe-to-dismiss, **crashed SystemUI** and left a
  **genuine ANR** behind: `dumpsys dropbox` showed *"Input dispatching
  timed out (Application does not have a focused window)"* on an unrelated
  activity (Device Controls), proving the raw leash reparent corrupted
  WMS's own focus/input tracking system-wide, not just PiP's own touch
  handling. This is exactly the risk flagged as "genuinely unverified" back
  when Stage B was first planned — confirmed real, not hypothetical.
- **v3**: redesigned per user's call — **no leash reparent at all.** PiP
  stays a completely normal WMS-tracked floating task; only its bounds
  change via plain `wct.setBounds()` (the same WMS-native path any ordinary
  PiP resize already uses safely). The dock window becomes a transparent
  tap-target sitting above it (system-layer windows already composite
  above normal app windows) — tapping it calls `wct.setBounds()` back to
  the normal floating position. No cross-window input handling of any
  kind. This eliminates the whole class of risk v2 hit.
  Also reworked *where* the dock controller lives this same round: v1/v2
  used a static `DockedPipBridge` holder to reach across from Shell's
  `WMComponent` Dagger graph into a `DockedPipWindowController` living in
  `SysUIComponent`. Moved it into Shell's own graph instead
  (`com.android.wm.shell.pip.dockedpip.DockedPipWindowController`,
  registered via `ShellInit.addInitCallback()` — the same mechanism
  `PipTaskOrganizer` itself uses), so `PipTransition` can `@Inject` it
  directly. No bridge, no `DockedPipCoreStartable`, both deleted.
- **v3 tested: reported "identical" to v1/v2** — dock band still just sits
  there, PiP still visibly stretched. The user's own catch, and it's
  correct: stretching happening at all is proof the resize *did* fire (a
  no-op trigger wouldn't distort anything), so the bug isn't "nothing is
  happening," it's specifically that `wct.setBounds()` was fed the raw
  dock-band rect (full width × 200dp) with zero regard for the PiP
  content's actual aspect ratio.
- **v4** (current, pushed, untested): fixes exactly that —
  `fitAspectRatioWithinDock()` in `PipTransition.java` now letterboxes a
  correctly-proportioned rect (via `mPipBoundsState.getAspectRatio()`,
  16:9 fallback) inside the dock band instead of stretching content to
  fill it. Also added `Log.i` at every real decision point (instance
  identity hashes for both `DockedPipWindowController` and `PipTransition`,
  every `onPipTransitionStateChanged` transition, every
  `isDockEligible()`/`maybeSnapToDock()` branch) — so if v4 *still* looks
  wrong, this time there's actual evidence instead of another "identical,
  no idea why" report.

**Next action:** install `dockedpip-systemui-stageB-v4.zip` (already on the
phone's Download folder) via APatch Manager, reboot, test docking (swipe
home while something's playing is the only trigger confirmed available —
no app with an explicit "enter PiP" button was found tonight). **Capture
logcat to a file this time** (`adb logcat -v time > somefile.log`, not just
piped through grep live) — per tonight's own hard lesson, live-only
captures vanish the moment the device reboots, which happened at exactly
the wrong time twice tonight.

## The phone-lockout incident (2026-08-26, mid-session) — read before assuming it's resolved

While testing v2 (the crashy reparent build), the phone got stuck in a
genuine unlock→instant-relock loop with an audible lock click — not a
touchscreen/PIN failure, confirmed via `dumpsys power`: the system was
logging `WAKE_REASON_POWER_BUTTON` roughly every 4 seconds, waking then
immediately re-dozing. Confirmed via `getevent` that this was **not** a
real hardware button press or an evdev-level injection — something was
calling into the Android wake/lock APIs directly, above the kernel layer.

**Root cause was never conclusively found.** Things ruled out:
- Not Cybersyn — force-stopping it briefly correlated with a quiet window,
  but the loop resumed, and a later direct retest showed no change at all.
- Not Diana — user was locked out of the phone at the time, so nothing
  requiring an unlocked foreground app (including Diana's `Game` activity,
  which does have a fresh uncommitted FIFO-write-to-Cybersyn diff from
  tonight, see below) could have been running.
- The keyguard's own `FromGoneTransitionInteractor` was logging *"asked to
  transition from GONE -> LOCKSCREEN, but we last transitioned to DOZING...
  should never happen"* — a real internal state-machine confusion, but
  likely a downstream symptom of the wake-cycling, not its cause.
- A comrade-side correlation was found (Apollo/Sunshine crash-restart-looping
  and comrade's own desktop session bouncing, same ~1 minute window,
  timestamps cross-checked GMT-vs-CEST) but no confirmed mechanism connects
  that to the phone specifically — Diana wasn't running to bridge the two.

**Resolved by a plain reboot** (not a wipe, not a module removal — the
dockedpip module was already off at that point). Stayed resolved after.
If this recurs, it's worth treating as its own investigation, not
assumed-fixed just because it went away once.

## Related uncommitted work (not part of dockedpip, found while chasing the above)

`~/builds/android/artemis-patch` (Diana) has a real uncommitted diff from
earlier tonight — `Game.java` (+226 lines), `GameMenu.java`,
`PreferenceConfiguration.java`, new `AnchorDragGestureRecognizer.java`, plus
its own `scope.md`. This is the touch/gesture engine work referenced in
`apollo-xrandr/scope.md`'s 2026-08-26 entries — anchor-drag window-move,
IME-visibility→Cybersyn publishing, Oppo volume mirroring. Not touched or
broken by tonight's dockedpip work, just noting it's sitting there
uncommitted in case it gets mistaken for stale/abandoned.

## Key files

- `~/builds/android/dockedpip/scope.md` — architecture decisions, append-only
- `~/.claude/plans/kind-seeking-rainbow.md` — the approved implementation plan
- `~/homelab/crDroid/device/google/blazer-secur/DOCKED_PIP.md` — ROM-tree
  tracking note (this feature isn't in `APPS_MANIFEST.md`, it's in-tree
  SystemUI/Shell source, not a prebuilt import)
- `frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/pip/dockedpip/DockedPipWindowController.java`
- `frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/pip2/phone/PipTransition.java` (edited — `isDockEligible`, `maybeSnapToDock`, `onDockedPipTapped`, `fitAspectRatioWithinDock`, logging)
- `frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/dagger/pip/Pip2Module.java` (edited — threads `DockedPipWindowController` into `providePipTransition`)
- Module zips (built, in `$CLAUDE_JOB_DIR/tmp` on comrade — not durable,
  rebuild from source if gone): `dockedpip-systemui-stageB-v4.zip` is the
  current one, already pushed to the phone.
