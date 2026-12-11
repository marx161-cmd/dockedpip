# dockedpip

Docked/top-stash PiP for crDroid on Pixel 10 Pro (blazer). Redirects PiP's
own left/right edge auto-stash into a fixed top slot next to SysUI's
dynamic-bar pill, and makes tap-to-expand pop to a true edge-to-edge,
flush-under-status-bar floating PiP — both via `PipMotionHelper`/
`wct.setBounds()`, no leash reparenting, no custom dock window.

- `topstash.patch` — git diff against crDroid's `frameworks/base`
  (`libs/WindowManager/Shell/.../pip2/phone/PipMotionHelper.java` +
  `PipTouchHandler.java`), apply with `git apply` from that repo's root.
- `src/` — full snapshots of the two changed files, for reference without
  needing the patch context.
- `scope.md` — full design history, append-only: everything tried before
  landing here (leash reparent attempts, why they broke, dead ends).
- `HANDOFF.md` — Stage A/B handoff note (mostly superseded by scope.md's
  2026-08-26/27 entry now that this shipped, kept for the earlier history).

Build: `SKIP_KERNEL_BUILD=true mka SystemUI` (see scope.md for why that
env var matters). Deploy as an APatch module overlaying the real
`system_ext/priv-app/SystemUI/SystemUI.apk` path — never `adb install -r`
or `blazer-sysapp-update`, both silently drop SystemUI's priv-app
permission grants.

## Credits & licence

The two files in `src/` and the code `topstash.patch` changes are from AOSP / crDroid
`frameworks/base` (Copyright The Android Open Source Project, Apache-2.0); their headers are kept.
My changes are Apache-2.0 as well (see `LICENSE`). Built for a Pixel 10 Pro on crDroid 16;
proof of concept, not maintained.
