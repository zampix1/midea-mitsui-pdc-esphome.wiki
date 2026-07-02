# Materials and Migration

## Italiano

### Materiali usati

| Materiale | Ruolo |
| --- | --- |
| Waveshare ESP32-S3-RS485-CAN | Nodo ESPHome con RS485 integrata |
| Cavo USB-C | Flash iniziale, alimentazione e debug |
| Linee dati RS485 | Bus Modbus verso HMI/controller KJR.120K, morsetti H1/H2 in basso a destra |
| Home Assistant | Sensori, automazioni e dashboard |
| ESPHome | Firmware, OTA e API nativa Home Assistant |
| Box/supporto DIN opzionale | Installazione ordinata vicino alla PDC |

### Setup precedente su Raspberry Pi 4B

| Componente | Ruolo |
| --- | --- |
| Raspberry Pi 4B | Host Linux sempre acceso |
| USB/FTDI RS485 | Interfaccia seriale verso la PDC |
| Exporter Python HTTP | Lettura Modbus e pubblicazione JSON |
| Logger CSV/JSONL | Storico locale indipendente |
| Home Assistant REST/template | Sensori e comandi basati sull'exporter |

### Cosa cambia con ESPHome

- Il bridge Modbus non richiede piu il Raspberry Pi.
- Le letture diventano entita native ESPHome.
- Il setpoint acqua e esposto come `number` con limiti controllati.
- OTA e diagnostica passano da ESPHome.
- Lo storico lungo periodo va gestito in Home Assistant o con servizi esterni.

## English

### Materials used

| Material | Role |
| --- | --- |
| Waveshare ESP32-S3-RS485-CAN | ESPHome node with integrated RS485 |
| USB-C cable | Initial flashing, power and debugging |
| RS485 data lines | Modbus bus to the KJR.120K HMI/controller lower-right H1/H2 terminals |
| Home Assistant | Sensors, automations and dashboard |
| ESPHome | Firmware, OTA and native Home Assistant API |
| Optional enclosure/DIN support | Cleaner installation near the heat pump |

### Previous Raspberry Pi 4B setup

| Component | Role |
| --- | --- |
| Raspberry Pi 4B | Always-on Linux host |
| USB/FTDI RS485 | Serial interface to the heat pump |
| Python HTTP exporter | Modbus polling and JSON publication |
| CSV/JSONL logger | Independent local history |
| Home Assistant REST/template | Exporter-based sensors and commands |

### What changes with ESPHome

- The Modbus bridge no longer requires the Raspberry Pi.
- Readings become native ESPHome entities.
- Water setpoint is exposed as a guarded `number`.
- OTA and diagnostics are handled by ESPHome.
- Long-term historical logging should be handled by Home Assistant or external services.

