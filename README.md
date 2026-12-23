# GPS/IMU data logger

A small battery-powered box that logs where it is and how it's moving, five times a second. Rows go
to a microSD card, USB and Bluetooth at the same time, and a Python app shows them live. It runs C++
firmware on both cores of an RP2040, on a 2-layer board we had made for it.

![3D view of the carrier board](docs/board-3d.png)

This was a 4-person project for ECEN 4013 (Design of Engineering Systems) at Oklahoma State, October
to December 2026.

## Who did what

I led the architecture, PCB and firmware: system design and picking the parts, the KiCad work,
breadboard and board testing, and the programming, including the Python app.

- Cai ([NebulousVoid911](https://github.com/NebulousVoid911)) researched and ordered parts, helped
  with KiCad and the design, and soldered the board.
- Carlos ([TH07H](https://github.com/TH07H)) was Scrum Master and designed the 3D-printed enclosure,
  which isn't in this repo.
- Weston ([westoncadena-osu](https://github.com/westoncadena-osu)) put together the progress reports,
  final report and project documentation.

Some of this was AI-assisted. I used Claude Code with KiCad to set up the schematic and footprints and
route the board from a written design brief, and AI helped write the bring-up software. I
double-checked its work, and we tested the same connections on a breadboard before ordering the PCB.

The board files in `Footprints/` are mostly Adafruit's own. The firmware uses Adafruit's sensor
libraries and SdFat.

## How it works

Core 1 reads the GPS and IMU over one I2C bus and puts each sample in a ring buffer. Core 0 empties
the buffer and does all the writing. Splitting it that way means a slow SD card doesn't hold up the
sensors.

You can pull the card and put it back while it's running. The other outputs carry on, and it starts a
new log file when the card returns. If the GPS goes quiet for more than a second, a backup timer
keeps rows coming at 5 Hz. When the battery gets critically low, it closes the log file before the
power goes.

It ran for 4 hours 59 minutes on a 500 mAh LiPo. The assignment asked for one hour. That run used our
GPS diagnostic sketch, not the final firmware. It powered all the same parts, but we never repeated
the test with the final version.

## Problems we hit

The first time we powered the PCB, the GPS didn't show up on the I2C bus even though its power light
was on. The board connects the GPS reset pin to the RP2040, and RP2040 pins start out pulled low, so
the chip was holding the GPS in reset. The breadboard never had that wire. Driving the pin high at
startup fixed it.

The other one was harder to see. Once the GPS got a fix, the logger dropped from 5 rows a second to
about 4. Checksums were fine. Whole updates just weren't there. The GPS module limits its output to
its internal serial speed, even when you read it over I2C. The default is 9600 baud, and messages get
longer once there's a fix, so it was skipping updates. We set it to 115200 at startup and got back to
5 a second. In a 114-second log after that, about 97% of the expected rows were there.

## The board

| Top | Bottom |
|---|---|
| ![Top of the board](docs/board-top.png) | ![Bottom of the board](docs/board-bottom.png) |

It's a carrier board, so the Feather, GPS, IMU and Bluetooth module are all off-the-shelf parts that
plug or solder into it. That kept us from having to debug surface-mount circuitry on a short
schedule. It's 2 layers, 56 x 55 mm, made by JLCPCB.

## Hardware

- Adafruit Feather RP2040 Adalogger
- Adafruit PA1010D Mini GPS
- Adafruit LSM6DSOX + LIS3MDL 9-DoF IMU
- ZS-040 Bluetooth module (sold as an HC-05, but it answers like an HC-06)
- 500 mAh LiPo battery

## Folders

- `firmware/logger/` - main device code
- `firmware/tests/` - a test sketch each for GPS, IMU, Bluetooth, SD card and battery
- `gui/` - Python display app
- `kicad/` - schematic, PCB layout, fabrication files, and our symbols and footprints
- `docs/` - images for this README
- `Footprints/`, `data sheets/` - original part files and datasheets
- `logs/sample.csv` - one real test log. I took out latitude, longitude and elevation for privacy.

## Arduino setup
1. Install Arduino IDE 2.
2. In File > Preferences > Additional Boards Manager URLs, add:
   `https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json`
3. In Boards Manager, install "Raspberry Pi Pico/RP2040" by Earle F. Philhower.
4. In Library Manager, install: Adafruit GPS Library, Adafruit LSM6DS,
   Adafruit LIS3MDL, Adafruit Unified Sensor, Adafruit BusIO,
   SdFat - Adafruit Fork, Adafruit NeoPixel.
5. Select the board "Adafruit Feather RP2040 Adalogger" and the COM port.
6. Open a sketch and click Upload.

Upload `firmware/logger` for normal use. After running a test sketch, upload the logger again.

## Python app setup
1. Install Python 3 and check "Add python.exe to PATH".
2. Run `pip install pyserial`.
3. Close the Arduino Serial Monitor (only one program can use the port).
4. From the `gui` folder, run `python gps_gui.py`.
5. Pick the COM port and click **Start Display**.

## Bluetooth (optional)
Pair with `ECEN4013-GPS` (PIN `1234`), then pick its Outgoing COM port in the app.
