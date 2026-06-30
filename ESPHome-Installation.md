# ESPHome Installation

## Local YAML

Create a local ESPHome file in your Home Assistant ESPHome folder:

```yaml
substitutions:
  devicename: pdc-mitsui-esp32
  friendly_name: "PDC Mitsui ESP32"
  wifi_domain: .example.lan

packages:
  pdc_mitsui:
    url: https://github.com/zampix1/midea-mitsui-pdc-esphome
    ref: main
    file: esphome/packages/midea_mitsui_waveshare_esp32s3_rs485_can.yaml

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  domain: ${wifi_domain}
  power_save_mode: none
  ap:
    ssid: "${devicename}-setup"
    password: !secret fallback_ap_password
```

Copy `esphome/examples/secrets.yaml.example` to your private ESPHome `secrets.yaml` and edit local values.

## Italiano

Tenere nel file locale tutto cio che e privato: SSID, password, dominio locale, eventuale IP statico e password fallback AP. Il package GitHub deve restare riusabile e privo di dati dell'impianto.

Per il primo flash usare USB-C. Dopo il primo avvio, usare OTA ESPHome.

## English

Keep all private values in the local file: SSID, password, local domain, optional static IP and fallback AP password. The GitHub package should remain reusable and installation-agnostic.

Use USB-C for the initial flash. After the first boot, use ESPHome OTA.

