# HMI KJR-120K RS485 Wiring

This project was validated by connecting the ESPHome RS485 interface to the wired HMI/controller terminals of the heat pump, not by replacing the controller.

## Italiano

### HMI validata

La macchina usata per sviluppare il progetto monta un controller/HMI cablato:

```text
KJR.120K.D.1.1.1-1
```

Il bus Modbus RTU e' stato letto collegandosi ai due morsetti in basso a destra dello stesso HMI:

| Funzione | Morsetto HMI validato | Note |
| --- | --- | --- |
| linea Modbus RS485 | `H1` | morsetto in basso a destra |
| linea Modbus RS485 | `H2` | morsetto in basso a destra |
| riferimento/GND | `E` / GND sulla morsettiera `X/Y/E/B/A` | solo riferimento, non linea dati |

Correzione importante: la morsettiera verticale `X/Y/E/B/A` non e' la coppia dati Modbus usata da questo progetto. Nel cablaggio validato da quella morsettiera e' stato preso solo il riferimento/GND. I morsetti `A` e `B` della stessa morsettiera non vanno trattati come equivalenti a `H1/H2`; su questa HMI possono mostrare tensioni inattese rispetto a GND.

![KJR.120K HMI PCB overview](images/kjr-120k-hmi-pcb-overview.jpg)

![KJR.120K H1 H2 bottom terminals](images/kjr-120k-h1-h2-bottom-terminals.jpg)

### Schema di collegamento

```mermaid
flowchart LR
    ESP["Waveshare ESP32-S3-RS485-CAN<br/>ESPHome Modbus master"]
    RS485A["RS485 data line"]
    RS485B["RS485 data line"]
    REF["Optional reference/GND<br/>from X/Y/E/B/A terminal E"]
    HMI["HMI KJR.120K.D.1.1.1-1<br/>wired controller"]
    H1["H1 lower-right terminal"]
    H2["H2 lower-right terminal"]
    HP["PDC Mitsui/Midea<br/>hydronic/outdoor unit"]

    ESP --> RS485A
    RS485A --> H1 --> HMI
    ESP --> RS485B
    RS485B --> H2 --> HMI
    ESP -. optional .-> REF -.-> HMI
    HMI <--> HP
```

Collegamento pratico:

| Waveshare ESP32 RS485 | HMI KJR.120K |
| --- | --- |
| linea dati RS485 | `H1` |
| linea dati RS485 | `H2` |
| GND/riferimento, se usato | `E` / GND sulla morsettiera `X/Y/E/B/A` |

Se non si ottengono letture ma il LED RS485 indica traffico, invertire le due linee dati su `H1/H2` e riprovare. La serigrafia `A/B` non e' sempre coerente tra adattatori RS485 diversi e, su questa HMI, non va confusa con i morsetti `A/B` della morsettiera `X/Y/E/B/A`.

### Regole pratiche

- Lasciare collegato l'HMI originale.
- Collegare l'ESP32 in parallelo ai morsetti `H1/H2` dell'HMI.
- Usare la morsettiera `X/Y/E/B/A` solo per il riferimento/GND, se serve.
- Non usare i morsetti `A/B` della morsettiera `X/Y/E/B/A` come bus Modbus validato.
- Non lasciare attivi due master Modbus contemporaneamente sullo stesso bus.
- Spegnere la macchina prima di aprire il controller o modificare i morsetti.
- Non pubblicare foto con seriali, QR code, MAC address o dati di impianto.

## English

### Validated HMI

The development unit uses this wired HMI/controller:

```text
KJR.120K.D.1.1.1-1
```

The ESPHome RS485 interface was connected to the two lower-right HMI/controller terminals:

| Function | Validated HMI terminal | Notes |
| --- | --- | --- |
| Modbus RS485 line | `H1` | lower-right terminal |
| Modbus RS485 line | `H2` | lower-right terminal |
| reference/GND | `E` / GND on the `X/Y/E/B/A` terminal strip | reference only, not a data line |

Important correction: the vertical `X/Y/E/B/A` terminal strip is not the validated Modbus data pair for this project. In the validated wiring, only reference/GND was taken from that strip. The `A` and `B` terminals on the same strip should not be treated as equivalent to `H1/H2`; on this HMI they may show unexpected voltages relative to GND.

### Wiring

| Waveshare ESP32 RS485 | KJR.120K HMI |
| --- | --- |
| RS485 data line | `H1` |
| RS485 data line | `H2` |
| GND/reference, if used | `E` / GND on the `X/Y/E/B/A` terminal strip |

If polling produces no valid reads but the RS485 LED shows traffic, swap the two data lines on `H1/H2` and test again. `A/B` naming is not always consistent across RS485 adapters and, on this HMI, must not be confused with the `A/B` terminals on the `X/Y/E/B/A` strip.

### Practical rules

- Keep the original HMI connected.
- Wire the ESP32 in parallel to the HMI `H1/H2` terminals.
- Use the `X/Y/E/B/A` strip only for reference/GND if needed.
- Do not use the `A/B` terminals on the `X/Y/E/B/A` strip as the validated Modbus bus.
- Do not run two Modbus masters on the same bus at the same time.
- Power off the heat pump before opening the controller or changing terminals.
- Do not publish photos containing serial numbers, QR codes, MAC addresses or private installation details.
