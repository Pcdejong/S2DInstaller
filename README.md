# S2DInstaller

S2DInstaller is a small Android app that runs in the background and feeds profile files to **Datalogic Scan2Deploy**, so devices can be staged without scanning barcodes.

## What it does
- Watches `sdcard/Download/S2Dinstaller/` for **`.tar`** (sent as `profile-path`) and **`.json`** (sent as `json-path`, unencrypted JSON) files.
- Waits until a file has stopped growing, then sends the Scan2Deploy `START_SERVICE` intent to `com.datalogic.scan2deploy/.S2dServiceReceiver`, asking for feedback.
- Receives the Scan2Deploy feedback and records the result.
- Opening the app shows the handled files with timestamp and status (SUCCESS, FAILED, COMPLETED, UNCONFIRMED), and a log.

## Install
1. Download the APK (`S2DInstaller-<version>.apk`) from the [latest release](../../releases/latest).
2. Install it (`adb install S2DInstaller-<version>.apk`, or via your MDM). Requires Android 9 or later and Scan2Deploy on the device.
3. Open the app once and grant **All files access** (needed to read the folder) and accept the battery-optimization exemption.
4. Copy `.tar` / `.json` files to `sdcard/Download/S2Dinstaller/`.

Scan2Deploy must have enterprise backup enabled to use `profile-path`.

## Start the watcher with an intent
The watcher also starts at boot and after an app update. To start or stop it from adb, Scan2Deploy or another app:

```
adb shell am broadcast -n com.datalogic.s2dinstaller/.ControlReceiver -a com.datalogic.s2dinstaller.START
```
```
intent:#Intent;component=com.datalogic.s2dinstaller/.ControlReceiver;action=com.datalogic.s2dinstaller.START;end
```
Use action `com.datalogic.s2dinstaller.STOP` to stop it.

## Processing, retries and reboots
- Files are handled one at a time. Before sending, a file is moved to `sdcard/Download/S2Dinstaller/processed/` and recorded as SENT.
- On **success** the record becomes SUCCESS.
- On an **error** reported by Scan2Deploy the file is retried once; if it fails again it is marked FAILED and not processed again.
- If a project reboots the device (for example a firmware install), no feedback arrives. After the restart the record is marked **UNCONFIRMED (rebooted before feedback)** and the file is never sent again, which prevents boot loops.
- Nothing is scanned for 60 seconds after the device boots.
- A file with the same name, size and date as an already handled one is skipped.

## Updates never re-process (1.2)
An app update, boot or normal START never re-sends projects. A file in the inbox is treated as already handled when its name and size match a history entry, or a file with the same name and size is in `processed/`. On the first run after upgrading, files still in the inbox are recorded as `BASELINE (not sent)` instead of being sent. To send an identical file again, use RESTART or tap the entry in the list.

## RESTART: re-apply existing projects (1.2)
Only this intent re-applies existing projects. It starts the watcher and queues **every .tar/.json in `processed/` and in the inbox** (oldest first), sending them **one at a time**, each logged as `RESTART`. The queue lives in memory only, so a reboot during RESTART does not continue it (bootloop-safe).

```
adb shell am broadcast -n com.datalogic.s2dinstaller/.ControlReceiver -a com.datalogic.s2dinstaller.RESTART
```
```
intent:#Intent;component=com.datalogic.s2dinstaller/.ControlReceiver;action=com.datalogic.s2dinstaller.RESTART;end
```

## Manual retry (1.1)
In the **Processed** list, tap any entry (tar or json, any status, e.g. FAILED or UNCONFIRMED (rebooted before feedback)) and confirm to send it to Scan2Deploy again. The file is sent from `processed/` (or the inbox if still there), recorded as SENT before sending, and handled with the same feedback logic. It is logged as a manual retry. Retries are never started automatically after a reboot.

## Logging
The in-app Log tab lists every step with a timestamp (detection, send, feedback, retries, reboot handling).

## Notes
A silent, low-priority notification is shown because Android requires one for background services.

## OS updates and reboots (1.4)
A Scan2Deploy OS-update project reports success when its script ends, but the update installs and reboots later. When a project references an OS/firmware update (com.datalogic.systemupdate, SystemUpgradeService, targetFW, REBOOT, firmware), the app shows **REBOOT PENDING** and sends nothing more until the device has rebooted (or 90 minutes passed (Engine.REBOOT_WAIT_MS)). Files not yet sent stay in the inbox (not marked SENT) and are processed **alphabetically by file name**, so prefix names like 01_, 02_ to control the order. The wait for Scan2Deploy feedback is also 90 minutes (downloads can be slow). The UI and log show the remaining wait. After any feedback the app waits 30 s; after a boot it waits 60 s. Files sent without confirmed feedback show as **UNCONFIRMED** and can be retried by tapping them.

## Device info (1.5.2)
The top of the main screen shows the serial number, firmware version (Datalogic build) and Espresso firmware version. Serial and firmware version come from the Datalogic SDK shared library (SYSTEM.SERIAL_NUMBER, SYSTEM.getVersions()[FIRMWARE]), loaded by reflection so the app also runs on non-Datalogic devices (anything unreadable shows Unavailable). 

## 1.6.1
REBOOT PENDING fallback is 90 min and the feedback timeout 90 min (remaining wait shown in the UI and log). The extra 10 min wait after a reboot (added in 1.6) is removed: after the reboot is detected only the 60 s boot delay and the 30 s settle remain.

## Scan2Deploy monitoring (1.7)

While a file is in flight the app watches Scan2Deploy's foreground service (via Usage access). If the service starts and then stops without feedback (killed, crashed or restarted), the entry is marked `UNCONFIRMED (Scan2Deploy stopped without feedback)`, the queue is released (no 90-minute wait), and nothing is resent automatically - use Retry. If the service does not start within 90 s this is logged. Grant it once: Settings > Special app access > Usage access > S2DInstaller (or tap the status line in the app, or `adb shell appops set com.datalogic.s2dinstaller GET_USAGE_STATS allow`). Without it the app works as before (timeouts only). The main screen shows the monitor state.


**1.7.1:** a reboot wait is now triggered only by the commands in a JSON profile's "script"/"action" (not by words such as 'firmware' in its description), so projects like a plain zip cleanup no longer wait up to 90 minutes after success.


## Rules (1.8): skip files or wait for battery

Put ONE optional file `rules.json` in `sdcard/Download/S2Dinstaller/` (it is never treated as a project; the app writes a documented `rules.example.json` there). Rules are evaluated right before a file is sent, with the current device values. A missing or invalid `rules.json` is ignored (the parse error is logged) and files are processed without rules.

```json
{
  "waitingBlocksLaterFiles": false,
  "rules": [
    { "match": "*espresso*.tar",
      "skipIf": [ { "field": "espresso", "op": "equals", "value": "3.29.008" } ] },
    { "match": ["*firmware*.json", "*update*.json"],
      "runOnlyIf": [ { "field": "battery", "op": "atLeast", "value": 20, "orCharging": true } ] }
  ]
}
```

- `match`: file name or wildcard (`*`, `?`, case-insensitive), a string or a list.
- Fields: `espresso` (Espresso factory version), `firmware` (Datalogic build, as shown in the app), `androidBuild`, `model` (Build.MODEL, wildcards allowed with equals/notEquals), `battery` (percent; `"orCharging": true` also accepts a connected charger).
- Operators: `equals` (`=`, `==`), `atLeast` (`>=`), `below` (`<`), `notEquals` (`!=`). Espresso and firmware are compared as dotted numbers (`3.29.008` = `3.29.8`; a trailing suffix such as `s` is ignored).
- `skipIf`: all listed conditions true, then the file is skipped. The file is deleted, with status `SKIPPED` and the reason kept in the history and log (edit rules.json and download it again to run it). `runOnlyIf`: all must be true, otherwise the file is not run (non-battery conditions: SKIPPED).
- Battery condition not met: the file is NOT skipped. It stays in the inbox with status `WAITING (battery)`, is re-checked every minute and when the charger is connected, and is sent when the condition holds. By default later files are not blocked (`waitingBlocksLaterFiles: false`); set it to `true` to keep strict alphabetical order.
- Unknown value (e.g. Espresso version not readable): fail-open. skipIf does not match and runOnlyIf is treated as satisfied, with a warning in the log.
- Several matching rules: skip wins over wait, wait wins over run.
- Tap a WAITING entry and choose **Run anyway** to send it once ignoring the rules. RESTART also ignores rules.

### skipIf vs runOnlyIf (common mistake)

- `skipIf`: the file is **skipped when ALL conditions are true**. To skip a project when the device is already on firmware 3.29.028 or newer: `"skipIf": [{"field":"firmware","op":"atLeast","value":"3.29.028"}]`.
- `runOnlyIf`: the file **runs only when ALL conditions are true**. `runOnlyIf firmware atLeast 3.29.028` therefore runs the file when the device is *already* on 3.29.028 (the opposite of skipping). Use `runOnlyIf firmware below 3.29.028` for "only run on older firmware".
- `firmware` is the Datalogic build version (shown as "Firmware version"), `espresso` is the Espresso firmware version.
- Since 1.8.1 the main screen lists the loaded rules (or the parse error), and the log shows, for every file, the detected values and the outcome of each matching rule (e.g. `Rule 2 runOnlyIf: firmware (3.29.028.20261118s) >= 3.29.028 -> TRUE => ok`).

## 1.9: no processed/ folder
Files are deleted after successful or skipped handling (failed ones are kept for Retry) and never moved. UNCONFIRMED files (reboot without feedback) are still deleted. An existing processed/ folder from older versions is left untouched (delete it manually if you want). Files are deleted only after feedback is final; the file is deleted only if it is a .tar/.json project, never rules.json.


## Version comparison (1.9.1)
For the irmware and espresso fields only the leading dotted number (at most major.minor.build) is compared on both sides: `3.29.028.20261118s` and `3.29.028_20241212` are `3.29.028`; leading zeros are ignored (028 = 28). Device info, the Rules tab and the log all show the normalised version (e.g. 3.29.028). For a failed runOnlyIf the log states exactly which condition failed.


## UI (1.9.2)
The main screen shows Device info, the status line and the history list with the buttons **Processed**, **Log** and **Rules**. The Rules tab shows the loaded rules (or the parse error) and the last rule evaluations. The Scan2Deploy monitor line is gone from the main screen; the monitor still runs when Usage access is granted (Settings > Special app access > Usage access > S2DInstaller, or `adb shell appops set com.datalogic.s2dinstaller GET_USAGE_STATS allow`) and logs to the Log tab.


## Battery rules (1.9.4)
A battery condition only applies to files whose own rule contains it: put the `runOnlyIf` battery condition in the rule that matches that file (e.g. the Espresso `.json`). The log now shows e.g. `battery (15%, not charging) >= 20% or charging -> FALSE => WAIT` and notes when no battery condition applies to a file. Note that `adb shell dumpsys battery set ac 0` alone may leave USB power on; use `dumpsys battery unplug` and `dumpsys battery reset` afterwards.


## 1.9.5
Device info shows the complete firmware string again (rules still use the normalised leading version). The 'Watching ...' line is removed from the main screen; the status line shows 'Ready' or the reboot-pending message.


## 2.0.0
- New look (dark-blue branding, status card, device card, activity cards with status chips); Log and Rules stay behind buttons. App name is now **S2D Installer**; the launcher icon uses the same dark blue.
- Settle delay after a clean success is 3 s (`SETTLE_SUCCESS_MS`); it stays 30 s after errors/unconfirmed results and after a reboot. A profile that triggers an OS update/reboot still holds the queue (REBOOT PENDING) until the device really reboots; the Scan2Deploy service monitor and the one-profile-at-a-time feedback wait protect against sending while S2D is still busy.


## 2.0.1
Brand colour changed to #002596 (app bar, status/navigation bar, launcher icon background, titles).
