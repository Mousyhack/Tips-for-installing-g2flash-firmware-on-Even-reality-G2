# Install g2flash on Even reality g2 for 90 Hz display and higher fps

**G2 C 1.18.1: a direct-connection app for Even Realities G2 glasses**

> [!WARNING]
> **Flashing custom firmware (g2flash) voids your Even Realities warranty.**
> - Reinstalling the official firmware does not bring the warranty back.
> - If the connection drops mid-flash or the glasses fail to boot, they can be **bricked**. A broken bootloader cannot be recovered with an official update.
> - g2flash itself will only write after you pass `--my-warranty-is-void`, accepting this risk.
> - This document records what one user actually did. It does not guarantee the same result. You are responsible for anything that results from flashing or using this app.

G2 C is an Android app that connects to Even Realities G2 glasses straight over BLE, without the Even app. The glasses used here run the [g2flash](https://github.com/jimrandomh/g2flash) custom firmware (`Faceclaw/45`, based on the official 2.3.0.24).

> Package `com.kthbs.g2direct`. The app's interface is in Korean or English: you pick one on first start and can change it later in Settings.

To install it with an AI assistant (Claude, ChatGPT, etc.), paste the prompt in [prompt.md](prompt.md) as the first message of the chat.

## Contents

1. [About G2 C](#1-about-g2-c)
2. [Files](#2-files)
3. [Firmware: downgrade → g2flash, step by step](#3-firmware-downgrade--g2flash-step-by-step)
4. [The Even app after flashing](#4-the-even-app-after-flashing)
5. [Turning on direct connection (users)](#5-turning-on-direct-connection-users)
6. [Building a direct-connection app (developers)](#6-building-a-direct-connection-app-developers)
7. [DOOM fps measurements](#7-doom-fps-measurements)
8. [Licences and credits](#8-licences-and-credits)

---

## 1. About G2 C

G2 C is a launcher in which the phone draws the glasses' screen itself. It does not go through the Even app or Even Hub.

- **Home screen:** clock, notifications, AI chat bar
- **App list:** chat, widgets (timetable, weather, battery), DOOM, a flight game and more
- **Controls:** touches on the glasses' temple (tap, double tap, swipe up / down, long press)
- **Custom firmware features used:** display lists the chip draws itself, 90 Hz chip animations (page transitions, turn interpolation), compressed transfers

Good to know:
- The AI chat and some apps (Instagram, etc.) need a separate server. No server is included in this release.
- The timetable widget holds sample data. The Instagram server address is left as a placeholder, `ws://127.0.0.1:8791`.
- The APK is debug-signed.
- Language: on first start the app asks for 한국어 or English (Settings → Language changes it). Voice input follows the choice (ko-KR / en-US). The debug log stays in Korean.

## 2. Files

| File | Contents |
|---|---|
| [`G2C-1.18.1.apk`](G2C-1.18.1.apk) | The app (versionName 1.18.1, versionCode 59, Android 13 or later) |
| `G2C-1.18.1-source.zip` | The source this APK was built from. Build with `./gradlew :app:assembleDebug`. On the [Releases](../../releases/latest) page |
| [`prompt.md`](prompt.md) | AI installation helper prompt |

The APK is also attached to the [Releases](../../releases/latest) page. The APK and the source both include the DOOM shareware data (`doom1.wad`).

## 3. Firmware: downgrade → g2flash, step by step

> ⚠️ Flashing custom firmware **voids the warranty** and **can brick the glasses**. Below is what was actually done on 2026-12-02; the same result is not guaranteed. Read the [g2flash README](https://github.com/jimrandomh/g2flash) first.

### Why two steps

The glasses were on the latest official firmware (2.4.x), while the g2flash patches are based on **2.3.0.24**. The Even app cannot downgrade, so the work was split in two to separate the risks.

1. **Step 1:** use g2flash to write the **unmodified official 2.3.0.24 image**, i.e. a downgrade. The bootloader changes in this step.
2. **Step 2:** write the custom firmware on top of that same 2.3.0.24. Comparing the two images, the only part that differs is the main firmware (`s200_firmware_ota`). The other five components are the official files.

### Preparation

- A Mac with g2flash (Python, `bleak`). `./build_cfw.sh` downloads the official image, checks it against a pinned hash, and applies 50 patches to produce `g2_2.3.0.24_cfw.bin`.
- Both images checked offline: all six components valid, nothing over the memory limits.
- **While the glasses are connected to the phone, the Mac cannot see them.** Force stop the Even app and turn off the phone's Bluetooth.
- On macOS, give your terminal (or VS Code) Bluetooth permission. Without it you get a `Bluetooth device is turned off` error.
- Battery at 50% or more, glasses switched on and **out of the case**. Keep the Mac awake with `caffeinate`.

### Results

| Step | Command | Result |
|---|---|---|
| 0. Connect and authenticate test | `--stop-before file_check` | Both lenses connected and authenticated, nothing written |
| 1. Downgrade to official 2.3.0.24 | `-f g2_2.3.0.24.bin` | All six components verified on both lenses (left 280 s, right 266 s, 0 resends). Booted normally; the Even app offered a firmware update (not installed) |
| 2. g2flash custom firmware | `-f g2_2.3.0.24_cfw.bin` | Right lens passed first time (307 s). **Left lens failed to connect** (below) |
| 2-1. Left lens only, retry | `--lens left` | Failed again (lens not found) |
| 2-2. Left lens, 60 s scan | `SCAN_TIMEOUT = 60` | Passed (310 s, 0 resends) |
| Check | Read the settings reply | Shows `Faceclaw/45`: custom firmware running |

```sh
# Lens addresses come from the last 6 hex digits of the Bluetooth name (e.g. "Even G2_32_L_AABBCC" -> 00:00:00:AA:BB:CC)
caffeinate -dimsu ./venv/bin/python -u g2flash.py \
  -c 'g2://local?left=00:00:00:LL:LL:LL&right=00:00:00:RR:RR:RR' \
  -f g2_2.3.0.24_cfw.bin --my-warranty-is-void
```

### The left lens connection failure

- In step 2 g2flash writes the left lens, then the right. The Mac **could not find the left lens's advertisement within 20 seconds**, so it skipped the left lens before connecting (`FAILED lenses: ['left']`). The right lens was written normally.
- Because it failed before connecting, **nothing was written to the left lens**: it stayed on official 2.3.0.24. For a while the two lenses ran different firmware.
- After a Bluetooth scan showed both lenses again, the left lens alone was retried with `--lens left`. It failed again for the same reason.
- The left lens advertised only now and then. Raising the scan time (`SCAN_TIMEOUT`) to 60 seconds made the third attempt succeed.

```sh
caffeinate -dimsu ./venv/bin/python -u -c "
import g2flash as g
g.SCAN_TIMEOUT = 60   # the left lens advertises only now and then
g.main(['-c', 'g2://local?left=00:00:00:LL:LL:LL&right=00:00:00:RR:RR:RR',
        '-f', 'g2_2.3.0.24_cfw.bin', '--lens', 'left', '--my-warranty-is-void'])"
```

No write needed a resend or failed verification.

### Going back

Installing the official firmware update the Even app offers erases the custom firmware and returns the glasses to official 2.4.x. To keep the custom firmware, do not install that update.

## 4. The Even app after flashing

- **The Even app (Even Realities G2) and its basic features kept working.** You can still connect and use the Even app on the custom firmware.
- The Even app still had its existing data (notes, apps, etc.), but **it did not appear on the G2 glasses' display**.
- The installed apps could still be seen in the Even app.

## 5. Turning on direct connection (users)

A direct-connection app such as G2 C cannot share the glasses with the Even app. While the Even app is connected, the glasses refuse other apps.

1. **In the Even app, tap "Disconnect".**
2. Phone Settings → Apps → Even app → Battery → **restrict background usage**.
3. On the same screen, tap **Force stop**.
4. Open G2 C, allow Bluetooth, microphone and notifications, and connect. Direct connection now works.

- The glasses must be **paired** with the phone's Bluetooth. Pairing once through the Even app is enough.
- If the Even app takes the connection back (the system can restart it on its own), repeat steps 2–3.
- To go back to the Even app, disconnect in G2 C, lift the Even app's background restriction and open it again.

## 6. Building a direct-connection app (developers)

This is how G2 C connects. The protocol is a Kotlin port of [ithinkthisiscool/even-g2-protocol](https://github.com/ithinkthisiscool/even-g2-protocol) (MIT). See `G2Link.kt` (connection) and `Proto.kt` (frames) in the source.

### Requirements

| Item | Details |
|---|---|
| Phone | Android 13 or later (`minSdk 33`: the BLE write / notify APIs that take bytes directly) |
| Permissions | `BLUETOOTH_SCAN` (neverForLocation), `BLUETOOTH_CONNECT`, `RECORD_AUDIO` (glasses mic), `FOREGROUND_SERVICE` + `FOREGROUND_SERVICE_CONNECTED_DEVICE`, `POST_NOTIFICATIONS`, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` |
| Glasses | Both lenses paired with the phone (`Even G2_<id>_L_<6 hex>`, `Even G2_<id>_R_<6 hex>`) |
| Even app | Disconnect + background restriction + force stop (section 5) |
| Background | A foreground service (connectedDevice) keeps the link up |

### GATT

| Characteristic | UUID | Use |
|---|---|---|
| Write | `00002760-08c2-11e1-9073-0e8ac72e5401` | Commands (write without response) |
| Notify | `00002760-08c2-11e1-9073-0e8ac72e5402` | Replies, touch events |
| Mic | `00002760-08c2-11e1-9073-0e8ac72e6402` | LC3 audio |

### Connection sequence

1. Among paired devices, find an L/R pair with the same id by name: `G2_(\w+?)_([LR])_([0-9A-F]{6})`.
2. For each lens: `connectGatt(TRANSPORT_LE)` → request MTU 512 → `CONNECTION_PRIORITY_HIGH` → request 2M PHY → discover services → enable the CCCD of the notify and mic characteristics.
3. Send the auth frame to **both lenses**. The right lens replies.
4. Send the prelude, then drain replies for about 1.5 s.
5. Send a **heartbeat every 4 seconds**. Without it the link drops.
6. Send display commands to the right lens. The mic streams from both.

### Frame

```
AA 21 seq len total num sid flag | payload chunk ... | CRC-16/CCITT-FALSE (LE)
```

- The payload is protobuf. The CRC of the whole payload is appended, then the result is cut into 232-byte chunks.
- Service ids: `0x01` app, `0x80` auth, `0xE0` Even Hub

### Custom firmware features

Implemented from the `app/g2` protocol and `display-list.md` in the [Faceclaw](https://github.com/jimrandomh/faceclaw) source.
- Display lists: the chip draws lines, boxes, text and images and copies buffers itself
- 90 Hz chip animations: the chip plays page transitions and turn interpolation with nothing sent
- Compressed transfers, wear events, the ambient light sensor

### Pitfalls

- Two threads reconnecting at once break the session. Connect one at a time.
- When the write queue is full, `writeCharacteristic` fails. Wait briefly and retry, with a time limit (waiting forever hangs on "connecting").
- The measured link speed is about 22–32 KB/s. Apps that resend the whole screen often are capped by it (section 7).

## 7. DOOM fps measurements

DOOM (doomgeneric, shareware episode 1) runs on the phone and its picture is sent to the glasses. The engine runs at 35 tics a second; pictures go only as fast as the link allows. A slow link costs pictures, not game speed.

### Optimizations used

| Optimization | How | Effect |
|---|---|---|
| Lower resolution | Average 320×200 in 2×2 cells to 160×100 (Normal, Fast) | Less information to send |
| Fewer grey levels | 16 / 12 / 6 levels | Better compression |
| Send it enlarged | Cells scaled up to 640×400 before sending | Repeated pixels cost almost nothing after compression |
| Send only changes | Compare with the previous picture and send only the changed area | 0–9 B per picture when nothing moves |
| Brightness curve (view distance) | Cut dark distant greys to black (Near / Normal / Far) | Black is see-through, and less data |
| Cleaner status bar | Remove the grey background, keep only numbers, keys and face | Less data |
| Turn copy | When the view turns, the chip shifts the picture it has and only the newly visible part is sent | Less data while turning |
| Chip interpolation | Until the next picture arrives, the chip keeps sliding the screen in the turn direction at 90 Hz | Turning looks smooth even with few pictures |
| Chip scaling (experimental) | Send only the small grid (160×100 or 320×200); the chip enlarges it to 640×400 with display-list column / row copies | Sharp during play: median 17.5 → 28.6 fps |
| BLE settings | MTU 512, 2M PHY, high connection priority | Link speed |

### fps by resolution (quality)

These numbers come from `g2c.log` on the real phone with the glasses connected, December 2026. Every 5 seconds the app logs the glasses' fps and the bytes sent per picture.

The app's fps counter also counts engine frames in which nothing changed (0 bytes sent). Menus and standing still therefore show 60–70 "fps" that you never see. The table below keeps only the 5-second windows where the picture was really changing during play (250 B or more per picture, plus one Fast window at 242 B that included turning). It leaves out 88 idle windows.

| Quality | Grid sent | Grey levels | Method | Play windows | fps (median) | fps (range) | Per picture (median) | Turning fps |
|---|---|---|---|---|---|---|---|---|
| Sharp | 320×200 | 16 | Pixel sending | 15 | **17.5** | 2.8–34.0 | 1,487 B | not logged |
| Normal | 160×100 | 12 | Pixel sending | 62 | **18.5** | 5.9–49.4 | 1,156 B | not logged |
| Fast | 160×100 | 6 | Pixel sending | 2 | **17.6** | 17.5–17.7 | 1,073 B | not logged |
| Sharp | 320×200 | 16 | Chip scaling | 7 | **28.6** | 21.1–39.5 | 868 B | 4.1–15.6 (median 6.6) |
| Normal | 160×100 | 12 | Chip scaling | 12 | **20.9** | 16.7–31.6 | 1,482 B | 12.0–21.5 (median 15.8) |
| Fast | 160×100 | 6 | Chip scaling | 1 | 48.2 | – | 242 B | 25.1 |

- **Play stays under 30 fps** in every mode with enough samples. Moving and turning change most of the screen, and the link is the limit: fps × bytes per picture gives about **22–29 KB/s**. The worst window was Sharp with pixel sending: 9,539 B per picture at 2.8 fps.
- **Chip scaling** (only the small grid is sent and the chip enlarges it to 640×400) raised Sharp from a median of 17.5 to 28.6 fps. Turning is still slow, though: a turn changes the whole grid, and Sharp's 320×200 grid turned at 4–16 fps.
- For Normal, chip scaling made little difference (18.5 → 20.9 fps).
- The Fast row with chip scaling is a single window, so it is not a reliable figure.
- Between pictures the chip keeps sliding the screen in the turn direction at 90 Hz (pixel sending). This makes turning look smoother than the fps above.
- Chip scaling is switched on and off in the app's Lab → Games → "DOOM chip scaling".

## 8. Licences and credits

- [jimrandomh/g2flash](https://github.com/jimrandomh/g2flash): G2 custom firmware build and flash tool
- [jimrandomh/faceclaw](https://github.com/jimrandomh/faceclaw): phone app for the custom firmware, display-list documentation
- [ithinkthisiscool/even-g2-protocol](https://github.com/ithinkthisiscool/even-g2-protocol) (MIT): G2 frame, CRC and auth formats
- [doomgeneric](https://github.com/ozkl/doomgeneric) (GPL-2.0): the DOOM engine. Because it is included, the APK's full source is published as `G2C-1.18.1-source.zip`.
- `doom1.wad`: id Software's DOOM shareware data (free distribution, unmodified)
- Test clips (`reels.mp4`, `youtube.mp4`): NASA footage, public domain in the US (`assets/VIDEOS.txt`)

A personal project, not affiliated with Even Realities. You are responsible for any problems from flashing firmware or using this app.
