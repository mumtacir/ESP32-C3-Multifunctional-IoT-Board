# ESP32-C3 Multi-Purpose IoT Development Board

An open-source KiCad design for a compact ESP32-C3 development board with USB-C, LiPo charging, environmental/light/sound sensing, microSD storage and an OLED header — built for learning, prototyping and IoT projects.

![3D render of the board](docs/images/pcb-3d.png)

> **Status:** Rev 1.0 (schematic rev A). ERC and DRC pass with 0 errors (see [`reports/`](reports/)).
> **Prototype status:** Not yet fabricated. The design passes ERC and DRC with 0 errors, but the board has not been built or tested. Review the design carefully before ordering.

## Features

- **MCU:** ESP32-C3-WROOM-02-N4 (Wi-Fi + Bluetooth 5 LE, 4 MB flash, PCB antenna)
- **USB-C** input with 5.1 kΩ CC resistors, ESD protection and a resettable PTC fuse
- **USB-UART bridge:** CP2102N with DTR/RTS auto-program circuit (no manual boot-mode juggling)
- **Power:** MCP73871 LiPo charger / power-path (500 mA input limit) + AP7361C 3.3 V LDO; JST-PH battery connector with reverse-polarity protection
- **Sensors:** BME280 (temperature / humidity / pressure, I²C), TEPT4400 ambient-light sensor, electret microphone with MCP6001 preamplifier
- **Storage:** microSD socket (SPI mode)
- **Display:** 4-pin I²C header for SSD1306-style OLED modules
- **User I/O:** RESET, BOOT and USER buttons; charge/done/status/user LEDs; 15 test points; expansion/JTAG header

## Board

| | |
|---|---|
| Size | 90 × 65 mm |
| Layers | 2 (1.6 mm FR-4) |
| Components | 120 footprints |
| EDA | KiCad 10 |

| Top | Bottom |
|---|---|
| ![Top](docs/images/pcb-top.png) | ![Bottom](docs/images/pcb-bottom.png) |

## Repository layout

```
hardware/   KiCad project (schematic, PCB, project footprint library)
docs/       Schematic PDF and images
reports/    Final ERC / DRC reports
CHANGELOG.md   Design changes and review notes
```

## Open the project

1. Install [KiCad](https://www.kicad.org/) (the project was made with KiCad 10).
2. Open `hardware/ESP32C3_IoT_Board.kicad_pro`.
3. The custom footprints live in `hardware/ESP32C3_IoT_Board-parts.pretty` and load automatically.

## Schematic

Full PDF: [`docs/schematic.pdf`](docs/schematic.pdf)

![Schematic overview](docs/images/schematic-overview.png)

## Notes before you build

- Use a **1S LiPo with a built-in protection circuit (PCM)**, ≥ 500 mAh. JST-PH polarity is not standardised between vendors — check that pin 1 is BAT+ before connecting.
- The CP2102N `VDD` pin is its own regulator output — never connect it to +3V3.
- Analog inputs use ADC1 only (ADC2 is unusable while Wi-Fi is on).
- Part decisions and review fixes are documented in [`CHANGELOG.md`](CHANGELOG.md).

## Contributing

Issues and pull requests are welcome — bug reports about the schematic/layout are especially useful.

## License

Copyright 2026 Fahim Mumtahar Siam.

This hardware design is licensed under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0). You may use, modify, manufacture and sell it, provided you keep the copyright and license notices.

## Author

**Fahim Mumtahar Siam** ([GitHub](https://github.com/mumtacir) · [LinkedIn](https://www.linkedin.com/in/fahim-mumtahar-siam-613301370)) — Electrical Engineering student, NED University of Engineering & Technology. Also creates Bengali-language STEM education videos.
