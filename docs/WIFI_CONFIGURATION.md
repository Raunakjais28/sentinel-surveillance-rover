# Wi-Fi configuration (private credentials)

The public project intentionally **does not** include passwords. Do not copy your original working `.ino` containing credentials into the GitHub repository.

## ESP32 rover

1. Open `firmware/SENTINEL_Rover/`.
2. Duplicate `secrets.example.h` and rename the copy to `secrets.h` (same folder).
3. Enter your **existing** `Hybrid_Robot` AP password in `SENTINEL_AP_PASSWORD`.
4. To join the phone hotspot, set `SENTINEL_HOTSPOT_ENABLED true` and fill the hotspot SSID/password. The hotspot must support 2.4 GHz. AP+STA can cause radio-channel changes affecting the camera.

## ESP32-CAM

1. Open `firmware/SENTINEL_Camera/`.
2. Duplicate `secrets.example.h` to `secrets.h`.
3. Set `SENTINEL_CAMERA_WIFI_SSID` and `SENTINEL_CAMERA_WIFI_PASSWORD` to **the same** AP settings used on the rover.

Both `secrets.h` files are blocked by the root `.gitignore`. Before every commit, verify neither appears in GitHub Desktop's changed files list.

The rover dashboard uses `http://192.168.4.1`; camera uses static IP `192.168.4.200`. Reflashing hardware is not required simply to publish the repository.
