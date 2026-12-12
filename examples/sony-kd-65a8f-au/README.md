# Sony KD-65A8F OLED (Australia)

BRAVIA 4K GB ATV3, Android 9, build `672201` (the final release for this model). Cleaned on 2026-12-10;
the list is in `debloat.txt`. Nothing was uninstalled. The launcher installer disabled the stock Home
`com.google.android.tvlauncher` after `com.gathin.tvhome` was confirmed as Home.

## Black panel after a night in standby (not caused by the cleanup)

Some mornings the panel stays black for 5-15 minutes while Android, sound and the remote work; a reboot
brings the picture back. The owner had it before the cleanup, so do not re-enable packages to chase it.

Ruled out: Demo mode and Picture reset mode are Off, nothing cuts mains power overnight, the Self-Diagnosis
screen (`Display`, `5`, `Vol -`, `Power` from standby) shows all `000`, and `672201` is already the latest
firmware. Android logs of a dark boot and a normal one look the same, which puts the cause below Android,
in the panel path (a timed OLED compensation cycle or the panel electronics). Not proven.

## Workaround that fixed it (confirmed 2026-12-12 & 2026-12-13)

- **Simple IP control On**, to keep the TV in light standby rather than dropping into deep sleep and
  cold-booting overnight.
- The TV had been dropping off Wi-Fi (`reason=0`) on screen on/off, for up to ~2 hours, while on a 5 GHz
  DFS channel. Moving the access point to a non-DFS channel (36) and turning off Wi-Fi suspend optimisation
  steadied it:
  `settings put global wifi_suspend_optimizations_enabled 0`
  (undo: `settings put global wifi_suspend_optimizations_enabled 1`).
- Kept HDMI-CEC (Bravia Sync) On, because a Shield wakes the TV through it. The Sonos soundbar is on optical.
- **Verified:** after both a 12h 45m daytime standby and a 10h 25m overnight standby (~48h continuous uptime,
  zero cold boots), the picture came up immediately on wake both times.

## Home-screen settings used

The `launcher/` build used `dock_apps` YouTube, Netflix, Prime Video, Play Store, `hidden_apps`
`com.sony.dtv.tvx` and `com.sony.dtv.tvxlauncher.programguide`, and `live_tv_package` `com.sony.dtv.tvx`.

## Known on this model

The physical Apps button does nothing once the stock Home is disabled, and the Google Play button needed
`com.google.android.videos` disabled (done above). No key-filter helper was enabled (it breaks held-volume repeat).
