# Building a Wearable Sleep Position Tracker with \$25 hardware and Antigravity

If you deal with **positional sleep apnea**, the goal every night is simple: spend as little time as possible sleeping flat on your back. Commercial sleep-position trainers can be bulky, and they don't show you a report about how you did the previous night—so I decided to build my own thumb-sized, ultra-low-power wearable that clips onto a pajama waistband and logs my sleep posture directly to my Pixel phone, completely offline.

The surprising part wasn't just that the whole hardware build cost around **\$25** and runs for **2–3 months on a tiny 100 mAh battery**. It's that I built the embedded C++ firmware, debugged real microcontroller SDK quirks and macOS kernel panics, designed and compiled a native Kotlin + Jetpack Compose Android app, and published it to Google Play Internal Testing—all interactively inside **Google Antigravity**.

Here is the full hardware + software walkthrough, including the exact prompts and real-world snags along the way, so you can replicate the entire project in an afternoon.

![Assembled XIAO nRF52840 Sense and 100 mAh LiPo tucked inside the silicone waistband clip, next to a smart ring for scale](images/clip_with_ring.jpg)
*The finished tracker tucked snugly inside a Fitbit Inspire 3 silicone waistband clip, shown next to a smart ring for scale.*

![Underside of the Seeed Studio XIAO nRF52840 Sense with the 100 mAh LiPo soldered to the BAT+ and BAT- pads](images/xiao_underside_with_ring.jpg)
*The underside of the XIAO nRF52840 Sense with the 100 mAh LiPo soldered directly to the `BAT+` and `BAT-` pads.*

![Live overnight report from the SleepTrack Android app showing 7h 48m tracked with only 2.5% Back time and a full color-coded position timeline](images/sleeptrack_android_report.png)
*A real overnight report in the custom `SleepTrack` Android app: 7h 48m tracked, only 2.5% (11m) on my back, and a complete 9pm–7am position timeline.*

---

## What We're Building

* **The Wearable:** A **Seeed Studio XIAO nRF52840 Sense** paired with a tiny **100 mAh LiPo** battery tucked inside a soft silicone waistband clip. Every 60 seconds, it wakes from deep sleep, averages 8 accelerometer readings, classifies your position (`face_up` / Back, `left`, `right`, `face_down`, or `upright`), broadcasts a 2.5-second Bluetooth Low Energy (**BTHome v2**) advertisement burst, and goes right back to microamp sleep.
* **The Android App (`SleepTrack`):** A 100% offline, Material 3 dark-theme Jetpack Compose app for Android (Pixel) that runs a silent overnight Bluetooth LE scanner, deduplicates and logs readings into local SQLite, calculates your **Back % (Goal < 15%)** over a **9:00 PM – 7:00 AM** overnight window, and plots your roll-over timeline and 7-night trend.

---

## Part 1: The Hardware Shopping List (~\$25–\$30)

You only need four things:

1. **Seeed Studio XIAO nRF52840 Sense** (~\$16) — Make sure you get the **Sense** variant. It packs a Nordic nRF52840 BLE 5.0 SoC, an onboard **LSM6DS3TR-C** 6-axis IMU (accelerometer + gyroscope), and a built-in **BQ25101 LiPo battery charger** onto a board the size of a thumbnail (`21 × 17.5 mm`).
2. **3.7 V 100 mAh protected LiPo pouch battery** (~\$5) — Look for a rectangular pouch cell with the tiny yellow Kapton-taped protection board (PCM) at the top. A 100 mAh cell is roughly the same footprint as the XIAO itself.
3. **A Silicone Waistband Clip Holder** (~\$8–\$12) — *Lesson learned:* I originally tried stuffing the board and battery into an Apple AirTag silicone clip, which led to this prompt:
   > *"I have a silicone clip to put the device in that was originally for an apple airtag. It's a little small, the battery sticks out a bit. find me a bigger silicone clip"*

   Because an AirTag is `31.9 mm` round by `8 mm` thick while a stacked XIAO + 100 mAh LiPo is rectangular (`~25 × 18 × 9.5 mm`), AirTag clips pinch the corners and push the battery out. A **Fitbit Inspire 3 silicone clip holder** (`39.3 × 18.6 × 11.7 mm`)—or a **Fitbit Charge 5/6 clip** (`36.7 × 22.7 × 11.2 mm`) if your battery is slightly wider—is rectangular, deep enough to enclose the battery cleanly, and purpose-built for comfortable overnight pajama clipping.
4. **Data-capable USB-C cable** and a basic soldering iron.

---

## Part 2: Soldering the Battery Safely

The XIAO nRF52840 Sense has two tiny gold surface-mount pads on the **underside** of the board near the USB-C end, clearly labeled **`BAT+`** and **`BAT-`** in white silkscreen.

Fair warning: **this is easily the trickiest physical step of the whole build.** Because the XIAO board is only `21 × 17.5 mm`, the `BAT+` and `BAT-` pads are tiny and sit barely a millimeter apart right next to the edge pins—meaning it's very easy to accidentally bridge them or knock the wire off while moving the iron. A fine-tipped soldering iron, good lighting, and pre-tinning both the pads and wire tips before joining them help a lot.

![Macro close-up of the soldered BAT+ and BAT- pads on the underside of the XIAO nRF52840 Sense](images/soldering_macro.jpg)
*Close-up of the finished `BAT+` and `BAT-` solder joints—on a `21 × 17.5 mm` board, there's very little room for error.*

Before picking up the iron, I asked Antigravity:
> *"show me how to attach the battery"*

Here is the exact safety and assembly checklist to follow:

1. **Unplug USB-C first** and double-check polarity with a multimeter if your battery came with a pre-wired connector (some JST pigtails reverse red/black). The XIAO has **no reverse-polarity protection**—swapping `+` and `−` will immediately fry the onboard charger chip.
2. **Cut one wire at a time.** Never snip both LiPo wires together with metal cutters; the blade will dead-short the battery.
3. **Pre-tin the pads and wire tips** with just ~2 mm of exposed wire so nothing bridges onto adjacent `NFC` or `SWD` pads. Keep iron contact brief (1–2 seconds) so you don't lift the SMD pads.
4. **Solder `BAT-` (black) first, then `BAT+` (red).** Once the firmware is flashed, the board will immediately give a quick green blink on boot as soon as the second lead connects.
5. **Keep the antenna clear:** Nest the LiPo pouch on the **USB-C half** of the back of the board, leaving the **ceramic BLE antenna** (at the opposite end from the USB-C port) uncovered—and orient that antenna end away from any metal clip leaf on your silicone holder so it doesn't block Bluetooth.

---

## Part 3: Designing & Flashing the Ultra-Low-Power Firmware with Antigravity

I started the conversation in Antigravity with a plain-English goal:

> *"I have a Seeed Studio XIAO nRF52840 Sense. I want to use it to create a wearable sleep position tracker. It should track my position (face up, face down, sideways left, sideways right) and it should report it via a low-power protocol every 5 minutes to a server or a device such as my phone."*

### Why Connectionless BTHome v2 BLE Advertising Beats Everything Else
Holding an active Bluetooth GATT connection overnight drains both the wearable and your phone—and mobile OSes love killing idle BLE connections at 3 AM. Instead, Antigravity recommended **connectionless BLE advertisements using the open BTHome v2 format** (Service UUID `0xFCD2`):

* **Zero pairing, zero connection overhead:** Every cycle, the XIAO wakes up, takes 8 averaged accelerometer samples (~160 ms), reads battery voltage, blasts ~50 self-contained 31-byte BLE advertisement packets across all 3 advertising channels for 2.5 seconds, and immediately shuts everything back down.
* **Three measurements packed into one 31-byte legacy packet:**
  * `0x01` — Battery `%` (mapped through a piecewise LiPo discharge curve, not a naive linear stretch)
  * `0x3F` — Exact roll angle in `0.1°` increments (signed 16-bit little-endian)
  * `0x53` — UTF-8 position string (`face_up`, `face_down`, `left`, `right`, or `upright`)

### Getting True Microamp Sleep on the XIAO nRF52840 Sense
Out of the box, it's surprisingly easy to waste hundreds of microamps on this board. To reach ~20 µA sleep current, Antigravity structured the Arduino firmware (using the **non-mbed Seeed nRF52 Boards** package—never the mbed core, which idles much higher) around five hardware tricks:

1. **Deep Power-Down the onboard 2 MB QSPI flash (`P25Q16H`):** Sending opcode `0xB9` once at boot drops flash draw from ~20 µA to ~1 µA.
2. **Talk directly to the `LSM6DS3TR-C` over `Wire1` (no external IMU library):** Skip the gyroscope completely, power the IMU rail (`P1.08`) using Nordic's high-drive `H0H1` GPIO mode during sampling, put the IMU into register power-down, release the I2C pins (`P0.27`/`P0.07`), and cut `P1.08` to `0 µA` between wakes.
3. **Disconnect the battery voltage divider (`P0.14`) after sampling:** Pull `P0.14` low for 2 ms to read the `1 MΩ / 510 kΩ` divider on `PIN_VBAT`, then return `P0.14` to high-Z input disconnect so it draws zero bleed current and never back-feeds while USB charging.
4. **Enable the nRF52840 internal DC/DC buck converter** via the SoftDevice-safe API (`sd_power_dcdc_mode_set`), and disable Bluefruit's auto-blinking status LED.
5. **Use FreeRTOS tickless idle (`delay`)** with `DEBUG_SERIAL = 0` so USB CDC stays completely off on battery.

When I asked about trading reporting interval for battery life:
> *"I have a 100mAh battery. how much battery life would it have if we send an update every 1 minute? and how much every 5 minutes?"*

Antigravity ran the actual charge budget (`~1.35 mAs` per wake + `~20 µA` sleep baseline):
* **Every 5 minutes:** ~25 µA average → **~3.5–4.5 months**
* **Every 1 minute:** ~43 µA average → **~2–3 months** (~80 days)

Getting 5× finer sleep-position resolution while still lasting 2–3 months on a 100 mAh cell made **1-minute updates** an easy choice.

### Real-World Debugging Lessons (Where Having an Agent Shines)
After asking:
> *"can you help me flash it?"*

Antigravity installed `arduino-cli`, pulled the non-mbed Seeed nRF52 core, compiled a 5-second debug build, flashed the board, and actually read live Serial telemetry from my Mac to verify the hardware. That live loop caught **three real-world issues** you'll want to watch out for if you build this yourself:

1. **SDK quirks inside Seeed's core:** Inspecting the board package source directly uncovered an nRF52840 TWIM hang on `Wire1.endTransmission(false)`, a SoftDevice requirement for `Bluefruit.begin(1, 0)` (not `(0, 0)`), and a `static` struct bug in `BLEAdvertising` that cached the *first* packet's byte length and truncated longer position names later. Calling SoftDevice's `sd_ble_gap_adv_set_configure` directly with ping-pong double buffers solved it permanently.
2. **Debugging a macOS kernel panic & switching to UF2 flashing:** Halfway through iterating on the firmware, my Mac suddenly froze and rebooted—twice in a row. I asked Antigravity:
   > *"during the firmware flash process, my computer rebooted, twice. Why?"*

   Antigravity immediately inspected `/Library/Logs/DiagnosticReports/panic-full-*.panic`, parsed the kernel backtrace, and pinpointed the exact culprit: a macOS kernel bug causing a NULL pointer dereference inside Apple's `com.apple.driver.usb.cdc` / `IOSerialFamily` driver whenever `arduino-cli` touched the XIAO's USB serial port. Antigravity switched the workflow to the XIAO's built-in **UF2 drag-and-drop bootloader**: compile with the board unplugged (so `arduino-cli` never probes `usb.cdc`), plug it back in, **double-press the tiny Reset button** next to the USB-C port until the `XIAO-SENSE` USB drive mounts, and copy the `.uf2` file straight onto it. It flashes in 2 seconds with zero serial driver involvement and zero panics.
3. **Real-world angle calibration:** Initially, the firmware used standard 90° quadrants (`-45°` to `+45°` = Back) with `10°` hysteresis. Once I actually tried sleeping with it clipped to my pajamas, I realized:
   > *"When I sleep on my side (between -20 and +20 degrees) the device still reports 'back'. Can we change that to report 'left' or 'right' instead?"*
   > *"narrowed to -15° to +15°"*

   Narrowing **Back (`face_up`)** to **`-15°` to `+15°`** with crisp `3°` hysteresis (leaving `-135°..-15°` for **Left**, `+15°..+135°` for **Right**, and beyond `±135°` for **Down**) immediately matched real side-sleeping posture.

---

## Part 4: Building the Custom Android App with Antigravity

Once the hardware was broadcasting reliably every minute, I wanted a standalone app on my Pixel so I could track my sleep anywhere:

> *"let's make a custom android app that can act as a travel / apnea app on my pixel. I don't need a vibration alert, only to log the results and then display them in the app."*

### Setting Up the Android Toolchain
I didn't even have Android Studio, `gradle`, or the Android SDK installed on my laptop. Antigravity recommended the official **Android CLI** plugin from the marketplace, installed the Android SDK + platform tools + Temurin JDK 17, and scaffolded a modern **Kotlin + Jetpack Compose** project (`minSdk = 31`, `targetSdk = 36`).

### Key Architectural Decisions for Reliable Overnight Android BLE
If you build an Android BLE logger yourself, two details make the difference between an app that works for 10 minutes and one that works reliably all night:

1. **Use `setServiceData()`—NOT `setServiceUuid()`—in your `ScanFilter`:** On Android, `setServiceUuid()` only matches AD Type `0x02`/`0x03` (Service UUID lists). BTHome v2 sends its data inside AD Type `0x16` (**Service Data**). Filtering with `ScanFilter.Builder().setServiceData(ParcelUuid("0000FCD2-..."), byteArrayOf())` lets the Pixel's Bluetooth chip hardware-filter your XIAO even while the screen is off during Doze mode.
2. **Run a silent `connectedDevice` Foreground Service (with zero Location permission):** On modern Android (12+), declare `BLUETOOTH_SCAN` with `android:usesPermissionFlags="neverForLocation"` so users never get a scary Location permission prompt, and declare `FOREGROUND_SERVICE_CONNECTED_DEVICE` on a silent `IMPORTANCE_LOW` notification channel (zero vibration, zero sound). Set the app's battery usage to **Unrestricted** in Android settings so Doze never throttles overnight scans.

### Apnea-Focused Dark UI
To keep the dashboard actionable at a glance in the morning, the Compose UI puts one metric front and center:
* **Start Night / Stop** pill in the top bar (so it doesn't scan when you aren't wearing it).
* **Hero `Back (9pm–7am)` Card:** Oversized percentage readout with a left-to-right progress fill that shifts color automatically (**emerald `< 15%`**, **amber `15–30%`**, **coral red `≥ 30%`**), paired with `Time` and `Total` duration chips.
* **Compact Secondary Row:** Three slim pills for **Left %**, **Right %**, and **Down %**, plus a **Live Tracker** pill showing current posture, exact roll angle (`°`), and battery `%`.
* **Overnight Timeline & 7-Night Trend:** A custom Compose `Canvas` color-coded timeline bar (`9 PM → 7 AM`) so you can spot exactly *when* you rolled onto your back, plus a clickable 7-night bar chart with a dashed `15%` goal line.

Antigravity wrote unit tests for both the BTHome v2 byte parser (verifying negative little-endian roll angles, all posture labels, and ignoring unrelated BTHome devices) and the 9pm–7am rollover math, ran them automatically, and built the APK cleanly.

---

## Part 5: Shipping to Google Play (Internal Testing)

I originally tried sideloading a debug APK directly onto my Pixel, but that didn't work because corporate policy on my phone disallows installing binaries from outside the Google Play Store. So I asked:

> *"Can we publish the app on the Play Store?"*
> *"Yes I have an account. Internal testing only"*

Google Play's **Internal Testing** track is a hidden gem for personal apps: it skips the 14-day / 12-tester public production requirement and delivers seamless Play Store installs and updates to your own Google account in minutes.

Antigravity configured the release pipeline in one sweep:
* Enabled **R8 code & resource shrinking** (`isMinifyEnabled = true`, `isShrinkResources = true`), which shrank the app from **`59 MB` down to `2.2 MB`**!
* Generated a custom **dark emerald crescent adaptive launcher icon** (plus a matching `512×512` PNG for Play Console).
* Generated a dedicated **upload keystore** and built the signed Android App Bundle (`.aab`).
* Opened **Google Play Console** in the built-in browser to create the app entry, walk through uploading the `.aab`, roll out to Internal Testing, add my Gmail to the tester list, and grab the opt-in link. *(Tip: if Play Store shows `"Item not found"` right after your very first publish, verify your Play Store app is switched to the exact tester Gmail, clear Play Store's cache, and give Google ~10–15 minutes to propagate the brand-new package name.)*
