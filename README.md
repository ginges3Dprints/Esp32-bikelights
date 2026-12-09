# Bike Light System (ESP32)

Smart bike lights you can print and control from your phone. A **hub** holds the ESP32 and the battery, and a **front light** and **back light** (WS2812B LED strip) plug into it. Control colours, modes and indicators over Bluetooth, with no WiFi to join.

**3D model (customizable, print it here):** [MakerWorld page](PASTE-MAKERWORLD-LINK-HERE)

> Not waterproof as printed, and not a certified bike light. Check your local rules for bike lighting.

## What is in this repo

| File | What it is |
|---|---|
| `index.html` | The phone dashboard (opens from GitHub Pages) |
| `bike_lights_nimble/bike_lights_nimble.ino` | The ESP32 code (recommended: smaller, uses the NimBLE-Arduino library) |
| `bike_lights_ble/bike_lights_ble.ino` | The same ESP32 code using the built-in Bluetooth library (older, bigger) |
| `bike_light_system.scad` | The customizable 3D model (OpenSCAD) |

## What you need

- ESP32 30-pin dev board (DevKit V1 type, USB-C or micro USB)
- WS2812B LED strip, 5V (6 LEDs per light by default)
- Power, either:
  - a USB cable, or
  - a LiPo battery **with a protection board** or an **18650 cell** (the hub model has a built-in holder, you add two metal battery contacts), a TP4056 charger board and a **5V** boost converter (or one IP5306 5V power bank board)
- Two 100 kΩ resistors and a 100 nF capacitor (battery percentage)
- Two 330 Ω resistors (one in each LED data wire, recommended)
- A slide switch, thin wire, zip ties

## Wiring

| From | To |
|---|---|
| Front strip data | ESP32 GPIO 18, labelled D18 (through a 330 Ω resistor) |
| Back strip data | ESP32 GPIO 19, labelled D19 (through a 330 Ω resistor) |
| 5V from the boost converter | Both strips' 5V and the ESP32 5V pin |
| Grounds | All joined together |
| Battery + | A resistor, then GPIO 34, then a second resistor of the **same value** to GND. Use two 10 kΩ, or two 100 kΩ with a 100 nF capacitor from GPIO 34 to GND. GPIO 34 is the middle point of the two resistors, so it only sees **half** the battery voltage. The battery **−** and the ESP32 **GND** must be joined. Never connect the battery + straight to a pin. |

Check the boost converter's output with a multimeter (about 5V) **before** connecting the ESP32 or the lights.

The wires for both lights leave the hub through **one hole** at the top (the model can also make two holes, one per light).

**18650 holder:** in the model, set *Hub - battery* to *18650 cell*. Drop a flat contact plate into the pocket at one end and a plate with a spring into the other (they slide in from the top and the solder tab sticks up). Each pocket has a wider mouth so the plate drops in easily and an opening at the back, so you can also solder a wire straight onto the back of the plate and feed it out behind the wall. Solder wires to the plates: the plate at the **+** end of the cell goes to the charger board's B+ and the other to B−. The + end of the hub is marked with a **+** cut into the top of its end wall. Check the polarity with a multimeter before connecting anything.

Optional: an MPU6050 sensor (SDA to GPIO 21, SCL to GPIO 22, 3.3V, GND) can detect turns. You do not need it, because the phone can do this job.

## Putting the hub together

The model makes these parts: hub base, hub lid, **ESP32 tray**, front light base and lid, back light base and lid. Choose each one in the *Part to show / export* dropdown.

1. Slide the ESP32 into the tray from the end **away from the USB port** (the antenna end). Its long edges go under the two small hooks, its pins go through the slots, and a springy tongue clicks in behind it. To remove it, press down on the little bump behind the board and slide it back out.
2. Glue the tray onto the supports inside the hub (the walls at the two ends of the battery space) with hot glue or super glue. The USB port should line up with the hole in the bottom of the hub.
3. Fit the battery (or the 18650 cell and contacts), connect the wires, then put the lid on.

**On/off switch:** in the model, the *Hub - on/off switch* group makes a hole for a rocker, round (toggle or push button) or slide switch on the right side, left side, top end or lid of the hub. Wire the switch into the battery's **+** wire, between the charger board's OUT+ and the boost converter's input, so everything turns off. Use a switch rated at least 3 amps. The model can show a see-through box in the preview for the room the switch needs behind the hole.

**Charger port plug (TPU):** the *Charger port plug* part is printed in **TPU** with the wide flange on the bed. Push it into the charger port hole when you are not charging, and pull it out by the little tab. Tie a thin cord through the tab hole to the mount's zip tie so it does not get lost. It keeps rain and splashes out, but it is not a fully waterproof seal. If it is too loose or too tight, change *TPU plug: how much bigger than the hole it is* in the charger port settings.

**Tray supports:** the tray rests on the walls at the ends of the battery space. With an 18650 cell, or with no battery, the hub also has small shelves coming out of the side walls for the tray to rest on. Their underside is a 45 degree slope built up a little at a time, so they print without supports. They are switched on by *Tray: little shelves out of the side walls*, and are only made when there is room beside the battery.

The tray is a separate part so the hub itself has no overhangs inside and prints without supports. You can still build the old built-in shelves by setting *How the ESP32 is held* to *Shelves*.

## Upload the ESP32 code (first time, with a cable)

1. Install the Arduino IDE and add ESP32 board support.
2. Install the **FastLED** and **NimBLE-Arduino** (by h2zero, version 2 or newer) libraries (Library Manager). If you ever installed an old library called "ESP32 BLE Arduino", delete its folder from Documents/Arduino/libraries, because it clashes with the board package.
3. Open `bike_lights_nimble.ino`.
4. You do not need to edit the code. The LED counts, power limit, WiFi, Bluetooth name and update password are all set from the phone dashboard (see **Settings** below). The code only holds first-time defaults (6 LEDs per light, 1500 mA, update password `bike1234`).
5. Board: **ESP32 Dev Module**. Partition Scheme: **Minimal SPIFFS (1.9MB APP with OTA)**.
6. Upload.

## Use it on your phone

Open the dashboard: **https://ginges3dprints.github.io/Esp32-bikelights/**

- **iPhone:** use the free **Bluefy** browser. Safari cannot do Bluetooth.
- **Android:** use **Chrome**.

Tap **Connect to BikeLights** and choose BikeLights. Bookmark the page.

iPhone alternative: the free **Bluefruit Connect** app (Controller screen) gives a colour picker and buttons, with fewer features.

## The dashboard

- **Which light?** Front, Back or Both.
- **Colour, Brightness, Speed.** Colour buttons for quick picks.
- **Mode:** Solid, Breathe, Flash, Rainbow, Colour fade, Chase, Scanner, Twinkle, Fire, Red-Blue.
- **Indicators:** Left, Hazard, Right. They stop after 20 seconds.
- **Indicator layout:** if left and right flash the wrong LEDs, tap the Front or Back button to swap sides. Tap Left or Right to test.
- **Auto indicators** (experimental): your phone's motion sensors turn the indicator on when the bike turns and off when you are straight again.
  - Tap **Detect turns with this phone** and allow motion access.
  - It then **calibrates**: keep the bike upright and still for 3 seconds. Tap **Recalibrate** whenever the phone moves in its holder.
  - Keep the dashboard open **with the screen on**. On iPhone set Settings, then Display & Brightness, then Auto-Lock to **Never** while riding.
  - A live line shows the turn rate, how much you have turned in the look-back window and how much is needed, and the sensor rate. If the sensor rate is 0, the phone has paused the sensors.
  - Use the **Sensitivity** slider if it comes on too easily or not at all. It goes down to 5 degrees. Very high sensitivity can trigger on bumps.
  - If it says left when you turn right, tap **Left/right swapped**.
  - **Show last turns** lists your last 5 turns: peak turn rate, how far you turned, what angle was needed, and whether the indicator came on.
  - **Indicator tuning (advanced)** has sliders for the look-back window, how long it stays on, how straight you must be before it switches off, the calibration time and more. They are saved on your phone and stay when you update the dashboard. **Reset tuning** puts them back to the defaults, and **Use calibration** can be turned off to use live gravity instead.
  - **Copy a report** copies your settings, the last turns, the highest turn rate seen and the sensor status, so you can paste it into a chat or an issue when asking for help.
- **Settings:** see below.
- **Update firmware:** see below.
- **Presets:** Commuter, Be seen, Party, Chill.
- **Battery percentage** shows at the top (or "USB power" if there is no battery).

## Settings (saved on the lights)

The **Settings** card changes things that used to be in the code. They are saved on the ESP32 and **stay when you update the code**, with a cable or wirelessly.

- **Front / Back light: number of LEDs** (1 to 60).
- **Power limit** in mA. Keep it below what your 5V boost converter can supply. Lower it if the ESP32 restarts when the lights are bright.
- **Fix the battery reading:** measure the battery with a multimeter, type the voltage in, and tap the button. The percentage then matches.
- **Wired turn sensor direction** (only shows if you fitted the optional sensor).
- **Bluetooth name** (tap **Restart the lights** afterwards, then connect again).
- **Wireless update password.**
- **Restart the lights.**

Also saved: colours, modes, brightness, indicator layout, auto indicator settings and your WiFi.

Your settings are only lost if you choose "Erase all flash" in the Arduino IDE, or change the partition scheme when uploading with the cable. Pin numbers (GPIO 18, 19, 34) can only be changed in the code.

## Update the code without a cable

1. **First time only:** in the dashboard's **Update firmware** card, type your home WiFi name and password and tap **Save WiFi to the lights**. They are saved on the ESP32.
2. Park the bike and tap **Start update mode**. The ESP32 joins your home WiFi for up to 10 minutes.
3. In the Arduino IDE, choose the network port **bikelights** and upload as normal. Or open the web address shown on the dashboard on a computer on the same WiFi and upload a file made with Sketch, then Export Compiled Binary.

The password is the **Wireless update password** from Settings (`bike1234` until you change it).

## Troubleshooting

- **"This pin has been marked as an invalid pin" when compiling:** that was GPIO 16 and 17 on a board setting with PSRAM. The code now uses GPIO 18 and 19. In the Arduino IDE the board should be **ESP32 Dev Module**.
- **"Sketch too big" when uploading:** in the Arduino IDE open the **Tools** menu, then **Partition Scheme**, and choose **Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS)**. The yellow `#pragma message` lines in the output are harmless notes, not errors.
- **BikeLights does not show up:** check the ESP32 has power, Bluetooth is on, and you are using Bluefy (iPhone) or Chrome (Android).
- **The dashboard looks old:** close it completely and open it again.
- **Left and right are on the wrong sides:** use **Indicator layout**.
- **Battery percentage looks wrong:** use **Fix the battery reading** in Settings.
- **Update mode cannot join WiFi:** save the WiFi name and password again in the dashboard. It must be a 2.4 GHz network. **Forget saved WiFi** clears it.
- **ESP32 restarts when the lights are bright:** lower the **Power limit** in Settings.

## Safety and disclaimer

**Please read before you build or ride.**

- This project is shared **as is**, with **no warranty** of any kind. You build, wire, charge and use it **at your own risk**.
- I am **not responsible** for any injury, accident, fire, damage or loss that results from building or using it, including any problem with the 3D model, the code, the wiring or the batteries.
- It is **not a certified bike light** and has not been tested to any lighting standard. Do not rely on it as your only lights, and check the lighting rules where you live.
- The **auto indicators are experimental**. Always check your surroundings and use hand signals as normal.
- **Batteries can be dangerous.** Use a battery with a protection board, charge it with a proper charger, keep it away from heat, and do not puncture or crush it. Stop using it if it swells or gets hot.
- Check your wiring and the boost converter's 5V output with a multimeter before connecting the ESP32 or the lights.
- The parts are **not waterproof** as printed.
