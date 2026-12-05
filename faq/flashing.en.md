# Flashing FAQ

[中文](flashing.zh-CN.md) · **English** · [日本語](flashing.ja.md)

For the web installer at [matteday.com/flash](https://matteday.com/en/flash). Steps are for M5Stack PaperS3 unless noted. Didn't find your answer? [Report a flashing failure](https://github.com/matteday/feedback/issues/new?template=1-flash-failure.yml).

> **A failed web install almost never damages the device.** As long as it can enter download mode (hold the power button until the back LED flashes red), installing again will bring it back.

## Contents

1. [The page says my browser isn't supported, or there's no "Connect device" button](#1)
2. [I clicked "Connect device" but my device isn't in the list · NOT_IN_BOOTLOADER](#2)
3. [The port is busy or can't be opened · PORT_BUSY](#3)
4. [The connection dropped halfway · USB_DISCONNECTED](#4)
5. ["Install complete", but the screen still shows the old picture](#5)
6. [The screen is blank and the device won't start](#6)
7. [Standard update vs. Quick update vs. Clean install](#7)
8. [After a clean install my Wi-Fi and settings are gone](#8)
9. [Text looks small after installing](#9)
10. [The web installer never works for me. Is there another way?](#10)
11. [Device model mismatch · CHIP_MISMATCH](#11)
12. [Firmware download failed · DOWNLOAD_ERROR](#12)
13. [The error code is UNKNOWN](#13)

---

<a id="1"></a>
## 1. The page says my browser isn't supported, or there's no "Connect device" button

The web installer needs Web Serial, which only **desktop Chrome or Edge** (version 89+) support.

- Safari and Firefox don't support it; no browser on phones or tablets does.
- Work computers may block serial access by policy. Try another computer.

<a id="2"></a>
## 2. I clicked "Connect device" but my device isn't in the list · `NOT_IN_BOOTLOADER`

Check in this order:

1. **Try another cable.** Many USB-C cables are charge-only. This is the most common cause.
2. **Plug directly into the computer**, not through a dock, monitor or USB hub.
3. **Enter download mode**: with the cable connected, hold the power button (lower right side) for 2–3 seconds until the LED on the back flashes red (it's normally green), then click "Connect device". (Read Pico: unplug USB, quick-press Power twice and hold on the third press until the rear red/white LED alternates and goes off, then plug USB back in.)
4. **Mac**: if macOS asks "Allow accessory to connect?", click Allow.
5. **Linux**: your user needs serial access. Run `sudo usermod -aG dialout $USER` and log in again.
6. **Windows**: PaperS3 normally needs no driver. If Device Manager shows a yellow warning icon, replug or try another port.

If the device appears but you're told it isn't in download mode, repeat step 3 and connect again.

The device may be listed as "USB JTAG/serial debug unit" or "USB Serial Device".

<a id="3"></a>
## 3. The port is busy or can't be opened · `PORT_BUSY`

Only one program can talk to the device at a time. Close:

- any other tab or window with matteday.com/flash open;
- M5Burner, Arduino IDE, PlatformIO or any serial monitor.

Then replug the cable and click "Reconnect".

<a id="4"></a>
## 4. The connection dropped halfway · `USB_DISCONNECTED`

- The error card tells you whether the device was changed. Even after a partial write, **installing again restores it**.
- Click "Retry in safe mode" (it switches to the slower transfer speed). This fixes most dropouts.
- Don't unplug, close the page, or let the computer sleep or lock. Keep laptops on power.
- Still failing? Try another cable, port or computer.

<a id="5"></a>
## 5. "Install complete", but the screen still shows the old picture

That's normal: e-ink keeps its picture without power. **Unplug the cable and press the power button once.** The device restarts into MatteDay.

<a id="6"></a>
## 6. The screen is blank and the device won't start

1. Charge for 10 minutes, then press the power button.
2. Still nothing: connect the cable, hold the power button to enter download mode (back LED flashes red), and install again.
3. If the back LED never lights up and the computer can't see the device, [report a flashing failure](https://github.com/matteday/feedback/issues/new?template=1-flash-failure.yml) with a photo.

<a id="7"></a>
## 7. Standard update vs. Quick update vs. Clean install

| Method | What changes | Wi-Fi & settings | When to use |
|---|---|---|---|
| Standard update (recommended) | App and fonts | Kept | Normal updates |
| Quick update | App only, about 30 s | Kept | Small update, fonts unchanged |
| Install MatteDay | App and fonts | — | Device runs factory or other firmware |
| Clean install (erase device) | Erases everything, then installs | **Erased**; becomes a new device | Only when nothing else works |

Your microSD card is never touched.

<a id="8"></a>
## 8. After a clean install my Wi-Fi and settings are gone

A clean install erases the device and creates a new device ID, so you'll need to set up Wi-Fi and phone setup again. If you generated a **Transfer Code** in phone setup beforehand, use it to bring back your calendars, tasks and feeds.

<a id="9"></a>
## 9. Text looks small after installing

After an update, the device downloads the high-resolution font pack (about 6 MB, 1–2 minutes) once it's online with enough battery. Text is slightly smaller until then.

<a id="10"></a>
## 10. The web installer never works for me. Is there another way?

Under "Can't install from the web?" on the installer page, download the full firmware package and install it with M5Burner (search MatteDay). Read Pico isn't supported by M5Burner; write its full image from offset 0x0 with esptool. Still stuck? [Report a flashing failure](https://github.com/matteday/feedback/issues/new?template=1-flash-failure.yml).

<a id="11"></a>
## 11. Device model mismatch · `CHIP_MISMATCH`

The connected device isn't an ESP32-S3 or isn't a supported model (M5Stack PaperS3, MindReset Read Pico). Check which device is plugged in and unplug any other boards. Nothing on the device was changed.

<a id="12"></a>
## 12. Firmware download failed · `DOWNLOAD_ERROR`

The firmware didn't download completely or failed its integrity check. Writing hadn't started, so **nothing on the device was changed**. Check your network and click "Reconnect". Behind a proxy or a restricted work network, try another network.

<a id="13"></a>
## 13. The error code is `UNKNOWN`

An error we haven't classified yet. Work through sections 2–4 first (cable, port, close other tools, safe mode). If it still fails, click "Send error report" on the error card or [report it on GitHub](https://github.com/matteday/feedback/issues/new?template=1-flash-failure.yml) with the output of "Copy diagnostics".
