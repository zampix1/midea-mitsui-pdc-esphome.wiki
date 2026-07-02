# HMI KJR-120K RS485 Wiring

This project was validated by connecting the ESPHome RS485 interface to the wired HMI/controller terminals of the heat pump, not by replacing the controller.

## Italiano

### HMI validata

La macchina usata per sviluppare il progetto monta un controller/HMI cablato:

```text
KJR.120K.D.1.1.1-1
```

Il bus Modbus RTU e' stato letto collegandosi ai morsetti RS485 dello stesso HMI. I morsetti possono essere indicati come:

| Funzione | Marcatura HMI vista/famiglia | Note |
| --- | --- | --- |
| RS485 A / positivo | `A`, `H2`, `HA`, `X2/HA` | linea A del bus RS485 |
| RS485 B / negativo | `B`, `H1`, `HB`, `X1/HB` | linea B del bus RS485 |
| riferimento/schermo | `E` | opzionale, usare solo se l'impianto lo richiede |

Sulla nostra HMI il dettaglio morsettiera mostra chiaramente i riferimenti `A / H2 / HA` e `B / H1 / HB`.

![KJR.120K HMI PCB overview](images/kjr-120k-hmi-pcb-overview.jpg)

![KJR.120K H1 H2 terminal closeup](images/kjr-120k-h1-h2-terminal-closeup.jpg)

### Schema di collegamento

```mermaid
flowchart LR
    ESP["Waveshare ESP32-S3-RS485-CAN<br/>ESPHome Modbus master"]
    RS485A["RS485 A / +"]
    RS485B["RS485 B / -"]
    HMI["HMI KJR.120K.D.1.1.1-1<br/>wired controller"]
    HP["PDC Mitsui/Midea<br/>hydronic/outdoor unit"]

    ESP --> RS485A
    RS485A --> HMI
    ESP --> RS485B
    RS485B --> HMI
    HMI <--> HP
```

Collegamento pratico:

| Waveshare ESP32 RS485 | HMI KJR.120K |
| --- | --- |
| `A` / `A+` / `485A` | `A`, `H2`, `HA`, `X2/HA` |
| `B` / `B-` / `485B` | `B`, `H1`, `HB`, `X1/HB` |

Se non si ottengono letture ma il LED RS485 indica traffico, invertire A/B e riprovare. La serigrafia A/B non e' sempre coerente tra adattatori RS485 diversi.

### Regole pratiche

- Lasciare collegato l'HMI originale.
- Collegare l'ESP32 in parallelo ai morsetti RS485 dell'HMI.
- Non lasciare attivi due master Modbus contemporaneamente sullo stesso bus.
- Spegnere la macchina prima di aprire il controller o modificare i morsetti.
- Non pubblicare foto con seriali, QR code, MAC address o dati di impianto.

## English

### Validated HMI

The development unit uses this wired HMI/controller:

```text
KJR.120K.D.1.1.1-1
```

The ESPHome RS485 interface was connected to the RS485 terminals on this HMI/controller. Depending on label variant, the terminals may appear as:

| Function | HMI label family | Notes |
| --- | --- | --- |
| RS485 A / positive | `A`, `H2`, `HA`, `X2/HA` | RS485 A line |
| RS485 B / negative | `B`, `H1`, `HB`, `X1/HB` | RS485 B line |
| reference/shield | `E` | optional, only if required by the installation |

### Wiring

| Waveshare ESP32 RS485 | KJR.120K HMI |
| --- | --- |
| `A` / `A+` / `485A` | `A`, `H2`, `HA`, `X2/HA` |
| `B` / `B-` / `485B` | `B`, `H1`, `HB`, `X1/HB` |

If polling produces no valid reads but the RS485 LED shows traffic, swap A/B and test again. A/B naming is not always consistent across RS485 adapters.

### Practical rules

- Keep the original HMI connected.
- Wire the ESP32 in parallel to the HMI RS485 terminals.
- Do not run two Modbus masters on the same bus at the same time.
- Power off the heat pump before opening the controller or changing terminals.
- Do not publish photos containing serial numbers, QR codes, MAC addresses or private installation details.
