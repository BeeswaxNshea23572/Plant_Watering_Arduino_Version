# Plant Watering: Arduino GIGA R1 version

Learn the Arduino GIGA R1 WiFi from scratch, then build an automatic houseplant waterer with it: a capacitive soil sensor, a DHT22 temperature and humidity sensor, an L298N motor driver and a 12 V peristaltic pump.

> **Building the cheaper ESP32 version instead?** It has its own repository, build deck and laptop app: [Automated_Houseplant_Watering](https://github.com/BeeswaxNshea23572/Automated_Houseplant_Watering).

## Safety first

- **Unplug the 12 V adapter before you touch any wire.**
- **Switch the VIN switch off before you plug in USB-C to reprogram the GIGA** (build deck Step 34). Never power it from both at once.
- Keep the electronics above the water and away from the pot.

## Start here

Open the decks in any web browser: download the repository (**Code → Download ZIP**), unzip it and double-click a file in `dist/`. Use the arrow keys to move between slides.

| Open this | What it is |
| --- | --- |
| [`dist/giga-basics.html`](dist/giga-basics.html) | **Arduino GIGA R1 for Beginners.** Electricity, the breadboard, your first circuits and sketches. Start here if you've never used an Arduino. |
| [`dist/software-guide.html`](dist/software-guide.html) | **Software guide.** Installing the Arduino software on Linux, how the test sketches and the final program work. Also as one page: [`docs/software-guide.html`](docs/software-guide.html). |
| [`dist/plant-watering.html`](dist/plant-watering.html) | **The build, in 39 steps.** Every wire, with a map per step, then testing, calibrating, installing and the box. |
| [`docs/packing-plan.html`](docs/packing-plan.html) | **Packing plan.** Fitting it all in a box, with the pump through the wall and the water kept apart. |
| [`docs/WIRING.md`](docs/WIRING.md) | **Wiring as built,** with a photo of the bench build. |

## Sketches

Open any of these in the Arduino IDE (board: **Arduino GIGA R1 WiFi**).

| Sketch | What it does |
| --- | --- |
| `sketches/blink` | Blinks the built-in LED: checks the board and the upload work. |
| `sketches/button` | A push button turns an LED on. |
| `sketches/knob_dimmer` | A potentiometer dims an LED. |
| `sketches/serial_knob` | Prints the knob's value to the Serial Monitor. |
| `sketches/soil_sensor_test` | Prints the soil sensor's reading (calibrate it in air and in water). |
| `sketches/dht22_test` | Prints temperature and humidity. |
| `sketches/pump_test` | Runs the pump forward and back through the L298N. |
| `sketches/sensor_test` | Both sensors together. |
| `sketches/plant_watering` | **The final program:** waters by itself when the soil is dry. |
| `sketches/plant_watering_wifi` | The final program plus Wi-Fi, for the laptop app (below). |

`plant_watering_wifi` can take your Wi-Fi from `arduino_secrets.h`: copy `arduino_secrets.example.h` to `arduino_secrets.h` and fill it in. That file is in `.gitignore`: **never commit it.**

## The laptop app

The Plant Waterer laptop app supported the GIGA's Wi-Fi sketch up to **version 2026.12.25**. Newer versions are for the ESP32 only. That version is still available: [Automated_Houseplant_Watering at commit d9bbe8e](https://github.com/BeeswaxNshea23572/Automated_Houseplant_Watering/tree/d9bbe8e). Download it with **Code → Download ZIP** on that page, then follow its `app/INSTALL.md`. Don't use its **Update the app** button: updating would install the ESP32-only version.

## Editing the decks

Each deck is a folder of slides in `decks/<name>/` (`deck.json` sets the order). After editing, rebuild the single-file versions in `dist/`:

```bash
python3 tools/build_html.py
```
