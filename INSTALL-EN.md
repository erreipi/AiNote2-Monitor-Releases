# AINOTE 2 Monitor 0.4.1

**Installation and user guide**

Windows x64 · Android 14 and up

## What goes where?

- **PC** — Unzip everything into a folder of your own, somewhere you have write access.
- **AINOTE 2** — Just the one file, `AINOTE2-Monitor-0.3.4.apk`. Copy it over, install and open it. “Waiting for USB frame” is fine. The app’s waiting for a connection.
- **Cable** — USB-C, with data. A charge-only lead won’t do.

> Coming from 0.3.4, 0.3.5 or 0.4.0? Just swap out `AINOTE2-Monitor.exe`. Same tablet app, same driver. If you’re moving folders, copy `platform-tools` over too.

## First run on the PC

Open `AINOTE2-Monitor.exe`. If ADB is missing, go through these in order.


**Get ADB → Review Google’s terms → Refresh → Check setup**

If the tablet asks, approve only a PC you trust.

ADB sees the AINOTE 2? Leave USB settings as they are.

No tablet listed?
- Try another USB data cable.
- Check the ADB driver on the PC.
- USB debugging menu on the tablet? Check the setting there.
- Look on the tablet for a prompt to allow this PC.

## For a desktop of its own

Once per PC

**Add virtual display → Virtual Driver Control → Dashboard → Display driver lifecycle → Download & install**

Admin approval required. Driver already installed? Skip to Refresh.

## Two ways to get a picture

### 1. Automatic connection

Select one AINOTE 2 over USB. Tick the box below.


**☑ Restore and stream the virtual display when this AINOTE 2 connects**

That’s it, no Start streaming button to press. Leave both apps open. Unplug, plug back in and streaming picks up where you left off.

With just one MttVDD virtual screen, a disconnected screen comes back on the far left, portrait to begin with.

### 2. Manual connection

Pick Extend in Windows Display settings if needed.

1. Click Refresh.
2. Pick the AINOTE 2 and the virtual display.
3. Click Start streaming.

> Mind the screen you pick here. Pick a physical second monitor and you’ll see the very same picture on it and the tablet.

### How do I get a window onto the AINOTE 2?

Click the window on the PC, then use one of these shortcuts.

| Shortcut | Action |
| --- | --- |
| Win + Shift + ← | Move the window one monitor to the left |
| Win + Shift + → | Move the window one monitor to the right |

## Resolution and frame rate

| Setting | Value |
| --- | --- |
| Portrait | 1920 × 2560 |
| Landscape | 2560 × 1920 |
| Default | 5 FPS |
| Range | 1–8 FPS |

Set the orientation in Windows. Auto sizing is for one secondary MttVDD only. No resizing of physical screens.

Adding a missing resolution? The app saves a backup of the driver XML beside the EXE. You may get a Windows prompt to restart the virtual device. Open windows can shift around. Several virtual screens or limited permissions may leave you at the old resolution.

Lag or ghosting? Try a lower FPS setting. Small edits go across as one rectangle, the whole screen every so often and on rotation.

## How to stop

Stop streaming lets the current frame finish. Up to 8 seconds to stop if USB hangs.

No retries till you click Start streaming or reopen the PC app. To forget the tablet, stop and untick the automatic connection box.

> Keep `ainote-auto.txt` out of any copies you pass on. It holds your device registration details.

Still an extra desktop after stopping? Disconnect it in Windows Display settings or remove the driver in Virtual Driver Control.

## Trying another PC

- [ ] Unzip into a fresh folder.
- [ ] Check USB detection.
- [ ] Check desktop extension.
- [ ] Other monitors still OK?
- [ ] Move a window onto the AINOTE 2.
- [ ] Check for a full picture in all four orientations.
- [ ] Unplug and reconnect the USB cable.
- [ ] Quit and reopen the PC app.
- [ ] Try Stop streaming.

Check the picture on the tablet itself as the counter only counts frames sent by the PC.

For a problem report please include the Windows version, Check setup results and where you got stuck. No device serial numbers please.

## Before you start

Pilot build. Unsigned Windows EXE, APK signed with a development key. No full Android SDK or Windows test mode needed. Keep security policies in place. USB driver needs and compatibility vary by PC and tablet firmware.
