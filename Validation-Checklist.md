# Validation Checklist

Use this checklist before enabling writes on any unit that is not already validated.

## Italiano

### Fase 1: bus e letture base

- [ ] ESP32 alimentato stabilmente.
- [ ] RS485 A/B collegati.
- [ ] Modello HMI/controller sull'etichetta identificato; baseline validata: `KJRH-120F/BMK0-E`, PCB `KJR.120K.D.1.1.1-1`.
- [ ] ESP32 collegato in parallelo ai morsetti HMI `H1/H2` in basso a destra.
- [ ] Eventuale riferimento/GND preso dalla morsettiera `X/Y/E/B/A`; i morsetti `A/B` di quella morsettiera non sono usati come bus Modbus validato.
- [ ] LED traffico RS485 coerente con polling.
- [ ] Baud `9600`, parity `NONE`, stop bits `1`.
- [ ] Slave address `1` confermato.
- [ ] Sensori principali non `unknown`.

### Fase 2: confronto con HMI/controller

Confrontare almeno:

- [ ] temperatura ingresso acqua;
- [ ] temperatura uscita acqua;
- [ ] temperatura esterna;
- [ ] modalita operativa;
- [ ] setpoint acqua;
- [ ] stato allarme;
- [ ] stato pompa;
- [ ] eventuale flow rate.

Annotare differenze tra valore ESPHome e valore HMI.

### Fase 3: registri diagnostici

- [ ] fault corrente coerente con HMI;
- [ ] status bits coerenti con stati noti;
- [ ] output bits coerenti con pompa/valvole/allarme;
- [ ] energia e ore compressore plausibili.

### Fase 4: test write controllato

Non fare write se le fasi precedenti non sono passate.

Procedura:

1. Annotare setpoint corrente.
2. Cambiare di un solo grado entro range sicuro.
3. Verificare HMI.
4. Ripristinare il setpoint iniziale.
5. Osservare la macchina per qualche minuto.

Range applicati dal package:

| Modalita | Range consentito |
| --- | --- |
| cooling | `5..25 C` |
| heating | `25..60 C` |
| altro/unknown | write rifiutato |

### Fase 5: report compatibilita

Se il modello funziona, aprire una discussion con:

```text
Marca:
Modello:
Controller/HMI:
Scheda ESP32:
Read confermati:
Write testati:
Differenze:
Note:
```

Non includere IP, MAC, seriali, screenshot privati o credenziali.

## English

### Phase 1: bus and basic reads

- [ ] ESP32 has stable power.
- [ ] RS485 A/B are wired.
- [ ] Wired HMI/controller product-label model identified; validated baseline: `KJRH-120F/BMK0-E`, PCB `KJR.120K.D.1.1.1-1`.
- [ ] ESP32 wired in parallel to the lower-right HMI `H1/H2` terminals.
- [ ] Optional reference/GND taken from the `X/Y/E/B/A` strip; the `A/B` terminals on that strip are not used as the validated Modbus bus.
- [ ] RS485 traffic LED matches polling activity.
- [ ] Baud `9600`, parity `NONE`, stop bits `1`.
- [ ] Slave address `1` confirmed.
- [ ] Main sensors are not `unknown`.

### Phase 2: HMI/controller comparison

Compare at least:

- [ ] water inlet temperature;
- [ ] water outlet temperature;
- [ ] outdoor temperature;
- [ ] operating mode;
- [ ] water setpoint;
- [ ] alarm state;
- [ ] pump state;
- [ ] flow rate if available.

Record differences between ESPHome and HMI values.

### Phase 3: diagnostic registers

- [ ] current fault matches HMI;
- [ ] status bits match known states;
- [ ] output bits match pump/valve/alarm states;
- [ ] energy and compressor hours look plausible.

### Phase 4: controlled write test

Do not write if previous phases did not pass.

Procedure:

1. Record current setpoint.
2. Change by only one degree within a safe range.
3. Check the HMI.
4. Restore the original setpoint.
5. Watch the machine for a few minutes.

Ranges enforced by the package:

| Mode | Allowed range |
| --- | --- |
| cooling | `5..25 C` |
| heating | `25..60 C` |
| other/unknown | write refused |

### Phase 5: compatibility report

If your model works, open a discussion with:

```text
Brand:
Model:
Controller/HMI:
ESP32 board:
Reads confirmed:
Writes tested:
Differences:
Notes:
```

Do not include IPs, MACs, serials, private screenshots or credentials.
