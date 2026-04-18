# ESPHome Configuration

This directory contains ESPHome configurations for various ESP32 development boards.

## Hardware Inventory

### ESP32-C6 Boards (Zigbee/Thread Capable)

- **Module**: ESP32-C6-WROOM-1
- **Flash**: 4MB or 8MB SPI Flash
- **Antenna**: Onboard PCB ceramic antenna
- **Features**: WiFi 6, Bluetooth 5 (LE), IEEE 802.15.4 (Zigbee/Thread)

## Network Configuration

All devices connect to WiFi using credentials stored in `secrets.yaml`:
- SSID: `wifi_ssid`
- Password: `wifi_password`
- Domain: `.iot.local`

## Setting up Bluetooth proxy and Zigbee router on the same board 

### Problem statement

I am using home assistant, and am finding that distant bluetooth and zigbee devices become unavailable, since the bluetooth adapter and zigbee radio are both connected to the raspberry pi running home assistant. 

### Solution

The solution is to add both ble proxies and more zigbee routers. ESP32 can do both on the C6 board, but it seems like there are mixed opinions on the internet say that it works out of the box and that it doesn't work at all. 

**This whole scenario is based on my testing, your mileage might vary.** 

My setup has now been stable for over 48 hours with this exact design.

### Zigbee

Key points:
- Uses external component from [luar123/zigbee_esphome](https://github.com/luar123/zigbee_esphome) 
- Cannot use WiFi AP mode (conflicts with Zigbee radio)
- Device acts as Zigbee router to extend mesh network

### Bluetooth

Key points:
- Uses esphome official ble support
- For these to coexist, I set the interval: 1100ms and window: 200ms to allow for some air time for zigbee
- Device acts as Bluetooth proxy

#### Setup step 1:

Key points:
- Custom [partition table](./config/partitions_zb.csv) requires the device to be **flashed via USB**
- Start with **Bluetooth disabled** - Zigbee + BLE causes radio interference during ZigBee network joining**
- Apply [esp32-c6-4mb-zigbee-only.yaml](./config/esp32-c6-4mb-zigbee-only.yaml) and join the Zigbee network

#### Setup step 2:

- **Bluetooth enabled** - Once Zigbee has joined, reflash with BLE enabled
- Apply [esp32-c6-4mb.yaml](./config/esp32-c6-4mb.yaml) and the device can perform both capabilities

#### Setting up an 8mb board:

If you have an 8mb board you can enable web server on the device - I have provided 8mb exmaples and partition too.

## Files

- `esp32-c6-4mb-zigbee-only.yaml` - ESP32-C6 configuration with Zigbee only (4MB flash)
- `esp32-c6-4mb.yaml` - ESP32-C6 configuration with both Zigbee and Bluetooth enabled (4MB flash)
- `esp32-c6-8mb-zigbee-only.yaml` - ESP32-C6 configuration with Zigbee only (8MB flash)
- `esp32-c6-8mb.yaml` - ESP32-C6 configuration with both Zigbee and Bluetooth enabled (8MB flash)
- `partitions_zb.csv` - Custom partition table for Zigbee (4MB flash)
- `partitions_zb_8mb.csv` - Custom partition table for Zigbee (8MB flash)
- `secrets.yaml` - WiFi credentials and API keys


## Version 

See [VERSION](VERSION) file

## License

Apache2 - see [LICENSE](LICENSE) file
