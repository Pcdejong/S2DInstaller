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

## 1.3: strictly one project at a time, settle delay
Fixes a case where a project queued right after a firmware install was lost: Scan2Deploy reports success when the profile script ends, but the firmware service reboots the device a moment later, so the next intent was dropped while its file was already marked as sent.
- After each feedback the app waits before sending the next file: 30 s normally, 5 minutes when the feedback shows the project starts a system/firmware update (it looks for SystemUpgradeService, systemupdate, reboot, firmware, targetFW). If the device reboots during that time, the remaining files stay in the inbox and are sent after the 60 s boot delay.
- A file that was sent but never confirmed by feedback (device rebooted or timeout) is now shown as **UNCONFIRMED** instead of completed. It is not resent automatically (boot loop protection); tap it in the Processed list to Retry.
