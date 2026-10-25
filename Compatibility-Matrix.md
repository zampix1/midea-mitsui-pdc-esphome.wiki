# Compatibility Matrix

This page tracks validated and reported devices. Add reports through Discussions first, then confirmed results can be copied here.

## Status Legend

| Status | Meaning |
| --- | --- |
| `validated` | Read and controlled write tested on physical hardware. |
| `candidate` | Strong family/model match, but not tested by this project. Start read-only. |
| `read-ok` | Main read registers match the HMI/controller. |
| `partial` | Some values work but differences are known. |
| `pending` | Claimed compatible but not validated. |
| `unknown` | Not tested. |

## Devices

| Brand | Model | Controller/HMI | Board | Read status | Write status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Mitsui | Split PDC 10 kW, likely `SHPAO10RP24MI` + `SHPAI100RP24MI` | `KJRH-120F/BMK0-E`; PCB `KJR.120K.D.1.1.1-1`; HMI H1/H2 RS485 terminals | Waveshare ESP32-S3-RS485-CAN | validated | register `11` validated | HMI model confirmed from its rear label. Exact heat-pump commercial codes should still be confirmed from physical nameplates. |
| Mitsui | `SHPAO4RP24MI` + `SHPAI60RP24MI` | wired HMI/controller | unknown | candidate | not tested | Same split family candidate. Validate read-only before writes. |
| Mitsui | `SHPAO6RP24MI` + `SHPAI60RP24MI` | wired HMI/controller | unknown | candidate | not tested | Same split family candidate. Validate read-only before writes. |
| Mitsui | `SHPAO8RP24MI` + `SHPAI100RP24MI` | wired HMI/controller | unknown | candidate | not tested | Same split family candidate. Validate read-only before writes. |
| Mitsui | `SHPAO12RP24MI`, `SHPAO14RP24MI`, `SHPAO16RP24MI` + `SHPAI160RP24MI` | wired HMI/controller | unknown | candidate | not tested | Same split family candidate. Validate read-only before writes. |
| Mitsui | `SHPAO12RP24P3MI`, `SHPAO14RP24P3MI`, `SHPAO16RP24P3MI` + `SHPAI160RP24MI` | wired HMI/controller | unknown | candidate | not tested | Three-phase split family candidate. Validate read-only before writes. |
| Mitsui | `MHPP*RP24MI` / `MHPP*RP24P3MI` monobloc | wired HMI/controller | unknown | candidate | not tested | Same brand/family candidate, but not validated by this project. |
| Midea | `MHA-V4W/D2N8-B` .. `MHA-V16W/D2N8-B` with `HB-A*` hydronic box | wired HMI/controller | unknown | candidate | not tested | Expected M-Thermal Arctic / A Series target family. |
| Midea | `MHA-V12W/D2RN8-B`, `MHA-V14W/D2RN8-B`, `MHA-V16W/D2RN8-B` with `HB-A160` hydronic box | wired HMI/controller | unknown | candidate | not tested | Three-phase expected target family. |
| Midea | M-Thermal Nature / R290 / Arctic HT / `D2N7` families | unknown | unknown | unknown | unknown | not tested | Do not assume compatibility. Needs full read-only validation. |
| Italian/local rebrand | unknown | unknown | unknown | pending | not tested | Many may be Midea platform clones; validate before writes. |

See also: [[Supported Models]].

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
