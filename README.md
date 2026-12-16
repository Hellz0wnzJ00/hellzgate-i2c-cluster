<p align="center">
  <img src="https://raw.githubusercontent.com/Hellz0wnzJ00/Hellz0wnzJ00/main/assets/hellz-banner.svg" alt="Hellz · Enter the Gate" width="100%">
</p>

<h1 align="center">HellzGate I²C Cluster</h1>
<p align="center"><strong>HellzGate firmware for the C5 FullGate I²C cluster</strong></p>

<p align="center">
  <img alt="Hardware ESP32-C5" src="https://img.shields.io/badge/ESP32-C5-ff2233?style=flat-square&labelColor=141419">
  <img alt="Wired I2C" src="https://img.shields.io/badge/I2C-WIRED-9c1429?style=flat-square&labelColor=141419">
  <img alt="Closed source" src="https://img.shields.io/badge/Firmware-CLOSED_SOURCE-33333d?style=flat-square&labelColor=141419">
</p>

<p align="center">
  <a href="https://github.com/Hellz0wnzJ00/hellzgate-i2c-cluster/releases"><strong>Releases</strong></a> ·
  <a href="https://hellzgate.com/firmware.html">Firmware guide</a> ·
  <a href="https://hellzgate.com/flash.html">Web flasher</a> ·
  <a href="https://github.com/Hellz0wnzJ00/hellzgate-i2c-cluster/issues">Support</a>
</p>

The wired FullGate uses I²C to connect the M1 master to its nodes on the board. M1 hosts the local dashboard and saves survey logs to microSD. The Wi-Fi hotspot connects your phone or touchscreen to M1, while the nodes communicate over the wired bus.

## Firmware downloads

**No binary releases have been posted to this repository yet.** Visit the [HellzGate firmware guide](https://hellzgate.com/firmware.html) for current options.

When a build is published here, open [Releases](https://github.com/Hellz0wnzJ00/hellzgate-i2c-cluster/releases), read the compatibility notes and look under **Assets** for the compiled package. GitHub’s automatic “Source code” archives contain the public repository files and cannot be flashed.

## Which project do I need?

| Hardware or connection | Project |
| --- | --- |
| Wired C5 FullGate master and nodes | **I²C Cluster** · this repository |
| Wireless ESP-NOW link between boards | [ESP-NOW Cluster](https://github.com/Hellz0wnzJ00/hellzgate-espnow-cluster) · open-source beta |
| Separate ESP32 touchscreen | [HellzGate CYD](https://github.com/Hellz0wnzJ00/HellzGate-CYD) · companion display |

> [!IMPORTANT]
> Check the hardware revision and board role before choosing a package. Master and node images serve different roles. Keep the master and nodes on compatible builds of the same transport.

## Support

[Open an issue](https://github.com/Hellz0wnzJ00/hellzgate-i2c-cluster/issues/new) with the hardware revision, firmware version, affected board and what you expected to happen. Keep passwords, precise locations and raw survey logs out of public reports.

Use HellzGate only for authorized surveys.

---

**HellzGate LLC** publishes documentation and compiled releases here. The HellzGate firmware builds for this cluster are closed source.

[Main project](https://github.com/Hellz0wnzJ00/hellzgate) · [HellzGate.com](https://hellzgate.com/) · [Contact and licensing](https://hellzgate.com/contact.html)
