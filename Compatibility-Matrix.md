# Compatibility Matrix

This page tracks validated and reported devices. Add reports through Discussions first, then confirmed results can be copied here.

## Status Legend

| Status | Meaning |
| --- | --- |
| `validated` | Read and controlled write tested on physical hardware. |
| `read-ok` | Main read registers match the HMI/controller. |
| `partial` | Some values work but differences are known. |
| `pending` | Claimed compatible but not validated. |
| `unknown` | Not tested. |

## Devices

| Brand | Model | Controller/HMI | Board | Read status | Write status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Mitsui | Midea-platform PDC | wired HMI/controller | Waveshare ESP32-S3-RS485-CAN | validated | register `11` validated | Baseline used to build this project. |
| Midea | unknown | unknown | unknown | pending | not tested | Expected family target, needs user reports. |
| Italian/local rebrand | unknown | unknown | unknown | pending | not tested | Many may be Midea platform clones; validate before writes. |

## Report Template

Open a discussion here:

https://github.com/zampix1/midea-mitsui-pdc-esphome/discussions/1

Use:

```text
Brand:
Model:
Controller/HMI:
Board used:
RS485 settings:
Read registers confirmed:
Write registers tested:
Differences from this project:
Notes:
```

## Privacy

Do not publish real IP addresses, MAC addresses, serial numbers, Wi-Fi data, Home Assistant tokens or screenshots with private data.

