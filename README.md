# ESP32 Multi-Flasher (Web Serial)

A browser-based tool for flashing one firmware binary to up to 10 ESP32 devices in parallel.

## Features

- Select a `.bin` firmware file from your computer.
- Connect ESP32 devices through the browser's Web Serial API.
- Flash up to 10 connected devices concurrently with per-device progress.
- Review connection and flashing messages in the activity log.

## Requirements

- Google Chrome or Microsoft Edge with Web Serial support.
- A secure browser context: use `localhost` for local development, or HTTPS when hosted remotely.
- ESP32 boards and a compatible USB-to-serial connection/driver.
- A firmware `.bin` file. The current build writes the image at address `0x0000`; use a merged/full-flash image that matches your board and firmware layout.

The page loads `esptool-js` and the Web Serial polyfill from jsDelivr, so an internet connection is required when opening the app.

## Run locally

From this directory, start Python's built-in web server:

```powershell
py -m http.server 8080
```

Then open <http://localhost:8080> in Chrome or Edge.

To expose the local server with ngrok (requires an authenticated ngrok installation):

```powershell
ngrok http 8080
```

## Use

1. Open the page in a supported browser.
2. Choose a compatible `.bin` firmware image.
3. Select **Add Device** and grant access to the ESP32 serial port.
4. Repeat for each board, up to the 10-device limit.
5. Select **Flash All Devices** and monitor each device's status and progress.

> **Warning:** Flashing writes firmware to connected devices and may erase or replace existing data. Verify the image and flash layout before proceeding.

## Version

Initial release: **v1.0.0**.
