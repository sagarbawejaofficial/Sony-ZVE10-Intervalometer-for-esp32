# Sony Travel Timer

A Wi-Fi intervalometer and star planner for the **Sony ZV-E10**, running on a low-cost **ESP32** board.

The ESP32 creates its own Wi-Fi network. Your camera and phone both join it, and you control everything from a page in your phone's browser. There is no app to install, no cable to the camera and no internet needed, so it works in remote places.

![Photo, Stars and red night screens](screenshot.png)

> **Status: experimental.** The code has been tested against a simulated ZV-E10. Please do a trial run with your own camera before relying on it for a shoot.

## Features

**Shooting**

- Timelapse with interval, number of photos, start delay or clock start time
- Shutter, aperture and ISO set from the phone
- Bulb exposures longer than 30 seconds
- Exposure ramping for sunrise and sunset
- HDR bracketing with 3 or 5 photos at each interval
- Timed video clips
- 12 ready-made shoot types, plus 8 slots for your own presets

**Star planner (India)**

- 312 places across all 36 states and union territories
- Milky Way core times, direction and height for any night
- Moon phase, moonrise, moonset and hours of full darkness
- Sky map with a time slider
- Next good Milky Way nights for the chosen place
- Longest shutter speed before stars trail, based on your lens
- One tap to set up a Milky Way or star trail shoot

**In the field**

- The shoot runs on the ESP32, so you can lock your phone or close the browser
- Reconnects by itself if the camera connection drops
- Can continue an interrupted shoot after a power cut
- Red night screen
- Activity log for finding problems

## What you need

- Sony ZV-E10 with a memory card
- An original ESP32 board (ESP32-WROOM-32 type) with 4 MB flash
- USB data cable
- Power bank or USB charger
- Phone with a web browser

The ready-made `.bin` is only for the original ESP32. The source may also build for the S2, S3 and C3, but this has not been tested.

## Install

### Option 1: flash the ready-made file

**From a browser (Chrome or Edge on a computer)**

1. Open <https://esptool.spacehuhn.com/> or <https://espressif.github.io/esptool-js/>.
2. Connect the ESP32 by USB, click **Connect** and choose its port.
3. Choose `Sony_Travel_Timer_ESP32.bin` and set the address to `0x0`.
4. Click **Program**, then press **EN/RST** on the board when it finishes.

**From the command line**

```sh
pip install esptool
python -m esptool --chip esp32 --port PORT write_flash 0x0 Sony_Travel_Timer_ESP32.bin
```

Replace `PORT` with your board's port, such as `COM5` on Windows or `/dev/ttyUSB0` on Linux.

If it will not connect, hold the **BOOT** button while connecting.

### Option 2: build from source

1. Install the **esp32** boards package in Arduino IDE. The project was built with version 2.0.17.
2. Put `Sony_Travel_Timer.ino` in a folder named `Sony_Travel_Timer` and open it.
3. Choose **ESP32 Dev Module** and upload.

No extra libraries are needed.

## Wi-Fi details

| Setting | Default |
| --- | --- |
| Network | `Sony-Timer` |
| Password | `timelapse123` |
| Page address | `http://192.168.4.1` |

This password is public, so change `WIFI_NAME` and `WIFI_PASS` at the top of the `.ino` file and build from source. Anyone who joins the network can control the camera.

## Set up the camera (once)

Everything is under **MENU → Network**.

1. Turn off **Bluetooth Rmt Ctrl**, and set **Smartphone Connect → Smartphone Connection** to Off.
2. In **Wi-Fi Settings → Access Point Set.**, choose `Sony-Timer` and enter the password. Keep **IP Address Setting** on **Auto**.
3. In **PC Remote Function**, set:
   - **PC Remote:** On
   - **PC Remote Cnct Method:** Wi-Fi Access Point
   - **Still Img. Save Dest.:** Camera Only
4. Open **Pairing** in the same menu and press **OK** when "ESP32 Timer" appears.

## Use it

1. Power the ESP32 and turn on the camera.
2. Join `Sony-Timer` on your phone and open `http://192.168.4.1`.
3. Wait for the green **Camera connected** bar.
4. Pick a shoot type, adjust the settings and take a **Test shot**.
5. Press **Start**. You can now lock your phone.

The **BOOT** button on the board also starts and stops the last shoot.

**Camera modes**

- Use **M mode** when the timer controls shutter, aperture or ISO.
- Use **manual focus** for timelapse and astro.
- Use **Movie mode** for video clips.
- Turn **Long Exposure NR** off for astro and star trails.

## Shoot types

These are starting points. Adjust them to the light.

| Type | Shutter | Aperture | ISO | Interval |
| --- | --- | --- | --- | --- |
| Astro | 20s | Widest | 3200 | 23s |
| Star trails | 30s | f/2.8 | 800 | 32s |
| Sunset | 1/250 to 4s | f/8 | 100 | 8s |
| Sunrise | 4s to 1/250 | f/8 | 100 | 8s |
| Clouds | 1/125 | f/8 | 100 | 5s |
| Traffic trails | 2s | f/11 | 100 | 4s |
| Waterfall | 0.5s | f/16 | 100 | 5s |
| Crowd | 1/50 | f/5.6 | Auto | 2s |
| Wedding venue | 1/80 | Widest | Auto | 3s |
| Group photo | 1/125 | f/5.6 | Auto | 3s |
| Indoor | 1/60 | Widest | Auto | 5s |
| Room HDR | 1/15, 3 photos | f/8 | 200 | One set |

## Troubleshooting

| Problem | Try this |
| --- | --- |
| Camera says "please verify the IP address" | Set **IP Address Setting** to **Auto** in Access Point Set. |
| Page says "Not paired" | Open **PC Remote Function → Pairing** on the camera and press OK. |
| Stuck on "Waiting for camera to join Wi-Fi" | Check that the camera is on `Sony-Timer` and PC Remote is on. |
| Page stops after the phone locks | The phone has probably left the Wi-Fi. Rejoin it. The shoot keeps running. |
| Shoot stops part way | Open **Activity log**. Some power banks switch off with small loads, so try a wall charger. |
| Settings do not change on the camera | Use M mode. Set the aperture by hand on fully manual lenses. |
| Shutter does not fire | Check the memory card and switch to manual focus. |

## Limits

- Made for the ZV-E10. Other Sony cameras with PC Remote over Wi-Fi may work, but have not been tested.
- The page cannot read your phone's GPS, so you choose a place from the list.
- Place coordinates are approximate. They are for planning the sky, not for navigation.
- The photo count shows shots the ESP32 triggered. It does not check that each file was saved.
- Wi-Fi drains the camera battery faster, so use external power for long shoots.

## How it works

The ESP32 talks to the camera using PTP/IP, the protocol behind Sony's PC Remote feature, on TCP port 15740. A separate task handles the camera and shot timing, so the phone page does not affect the schedule. Sun, moon and star positions are calculated in the phone's browser.

## Credits

These projects were used as references for how Sony cameras communicate:

- [easymcucourse/esp32_camera_remote](https://github.com/easymcucourse/esp32_camera_remote)
- [gphoto/libgphoto2](https://github.com/gphoto/libgphoto2)

The code was written with help from Claude by Anthropic.

## Disclaimer

This is an unofficial project and is not connected to or endorsed by Sony. Use it at your own risk.
