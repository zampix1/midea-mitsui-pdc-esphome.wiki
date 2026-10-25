# Midea Mitsui PDC ESPHome Wiki

ESPHome Modbus RTU bridge for Midea/Mitsui heat pumps and compatible rebranded PDC units.

## Start Here / Da Dove Si Parte

**English:** the reference controller is **KJRH-120F/BMK0-E**. The adapter connects to **H1/H2 on the back of the HMI**, accessible by opening its housing with the heat pump power isolated. These are not the hydronic board's `A/B` terminals.

**Italiano:** il controller di riferimento e' **KJRH-120F/BMK0-E**. L'adattatore si collega a **H1/H2 sul retro dell'HMI**: occorre aprirne l'involucro a macchina disalimentata. Non si tratta dei morsetti `A/B` della scheda idronica.

**[Photo guide / Guida fotografica: HMI completo, modello e morsetti](https://github.com/zampix1/midea-mitsui-pdc-esphome/wiki/HMI-KJR-120K-RS485-Wiring)**

![H1/H2 Modbus terminals on the back of the wired HMI](https://raw.githubusercontent.com/zampix1/midea-mitsui-pdc-esphome/main/docs/images/wired-controller-hmi-h1-h2-modbus.jpg)

## Italiano

Questo wiki raccoglie la parte pratica del progetto: materiali, installazione ESPHome, collegamento RS485, mappa Modbus, migrazione dal vecchio Raspberry Pi 4B e indicazioni per testare cloni/rebrand Midea venduti con altri marchi.

Il progetto nasce da un sistema precedente basato su Raspberry Pi 4B, adattatore USB/FTDI RS485, exporter HTTP Python e logger locale. La versione attuale usa un Waveshare ESP32-S3-RS485-CAN con ESPHome e pubblica direttamente le entita in Home Assistant.

## English

This wiki contains the practical project notes: materials, ESPHome installation, RS485 wiring, Modbus register map, migration from the previous Raspberry Pi 4B setup and guidance for testing Midea clones/rebrands sold under other brands.

The project started from a Raspberry Pi 4B system using a USB/FTDI RS485 adapter, a Python HTTP exporter and a local logger. The current version runs on a Waveshare ESP32-S3-RS485-CAN with ESPHome and exposes entities directly to Home Assistant.

## Pages

- [[Materials and Migration]]
- [[ESPHome Installation]]
- [[Waveshare ESP32-S3-RS485-CAN]]
- [HMI KJRH-120F/BMK0-E: photos and RS485 wiring](https://github.com/zampix1/midea-mitsui-pdc-esphome/wiki/HMI-KJR-120K-RS485-Wiring)
- [[Modbus Register Map]]
- [[Write Controls and Safety]]
- [[Troubleshooting]]
- [[Validation Checklist]]
- [[Compatibility Matrix]]
- [[Supported Models]]
- [[Compatible Rebrands]]
- [[Home Assistant]]
- [[Safety and Privacy]]
- [[Comments and Feedback]]
