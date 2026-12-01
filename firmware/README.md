# Factory Firmware

[English](README.md) | [简体中文](README_ZH.md)

Firmware tested on the ESP32-S3-CAN-2CH development board and ready for direct flashing. Each file is a merged image to be flashed starting from address 0x0; the date in the filename indicates the version.

| File | Purpose |
| --- | --- |
| [ESP32-S3-CAN-2CH_FactoryOnly_20261201.bin](ESP32-S3-CAN-2CH_FactoryOnly_20261201.bin) | Functional test firmware for verifying Bluetooth, WiFi, and CAN capabilities |

Flash using `esptool`:

```bash
python -m pip install esptool
esptool.py --chip esp32s3 --port <PORT> erase_flash
esptool.py --chip esp32s3 --port <PORT> write_flash 0x0 ESP32-S3-CAN-2CH_FactoryOnly_20261201.bin
```
