# Troubleshooting

## Italiano

### Nessuna risposta Modbus

Sintomi tipici:

- log ESPHome con `No response received`;
- sensori `unknown` o `unavailable`;
- nessun cambiamento nei registri runtime;
- LED traffico RS485 sempre spento.

Controlli:

1. Verificare alimentazione ESP32.
2. Verificare che TX/RX/DE siano corretti per la board usata.
3. Verificare A/B RS485.
4. Provare a invertire A/B se non c'e traffico valido.
5. Confermare baud rate `9600`, parity `NONE`, stop bits `1`.
6. Confermare slave address `1`.
7. Verificare che un solo master interroghi il bus.

### LED RS485 spento

Sulla Waveshare ESP32-S3-RS485-CAN il LED RS485 puo aiutare a capire se c'e traffico.

- Spento fisso: il firmware potrebbe non interrogare, pin errati, cablaggio errato o board non alimentata correttamente.
- Lampeggia ma nessuna risposta: possibile A/B invertito, slave address errato, baud errato o bus gia occupato.
- Lampeggia e i sensori si aggiornano: traffico valido.

### A/B invertiti

Se ESPHome invia richieste ma non riceve risposte, invertire A/B e riprovare. Non cambiare piu cose insieme: prima cablaggio, poi baud/slave.

### ESPHome usa ancora `.local`

Se nei log compare `pdc-mitsui-esp32.local`, il YAML locale probabilmente non imposta `wifi.domain`.

Esempio:

```yaml
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  domain: .example.lan
```

Dopo aver cambiato il dominio, fare OTA usando IP diretto se il DNS non risolve ancora:

```bash
esphome upload pdc-mitsui-esp32.yaml --device 192.0.2.44
```

Usare un IP di esempio o il proprio IP reale solo nella configurazione privata, non nel repository.

### OTA via nome fallisce, via IP funziona

Probabile problema DNS/mDNS. Soluzioni:

- usare `--device <IP>` per l'OTA;
- configurare `wifi.domain`;
- verificare il DNS locale;
- evitare di dipendere da `.local` se la rete lo gestisce male.

### Entita Home Assistant duplicate o con `_2`

Succede quando esistevano gia sensori REST/template con gli stessi nomi o unique ID.

Approccio consigliato:

1. Fare backup della entity registry.
2. Disabilitare o rinominare le vecchie entita REST.
3. Riavviare o ricaricare Home Assistant.
4. Rinominare le nuove entita ESPHome solo dopo aver verificato che aggiornino correttamente.

### Valori strani su cloni/rebrand

Non correggere subito con formule casuali. Prima raccogliere:

- registro;
- valore grezzo;
- valore atteso da HMI;
- modalita operativa;
- temperatura esterna;
- stato macchina.

Poi aprire una discussion con dati anonimizzati.

## English

### No Modbus response

Typical symptoms:

- ESPHome logs show `No response received`;
- sensors are `unknown` or `unavailable`;
- runtime registers do not change;
- RS485 traffic LED is always off.

Checks:

1. Check ESP32 power.
2. Check TX/RX/DE pins for your board.
3. Check RS485 A/B wiring.
4. Swap A/B if traffic is present but no valid response is received.
5. Confirm `9600`, parity `NONE`, stop bits `1`.
6. Confirm slave address `1`.
7. Make sure there is only one Modbus master on the bus.

### RS485 LED off

On the Waveshare ESP32-S3-RS485-CAN, the RS485 LED helps diagnose traffic.

- Always off: firmware may not be polling, pins may be wrong, wiring may be wrong or board may not be powered correctly.
- Blinking but no response: possible swapped A/B, wrong slave address, wrong baud rate or occupied bus.
- Blinking and sensors update: valid traffic.

### Swapped A/B

If ESPHome sends requests but receives no replies, swap A/B and retry. Change one variable at a time.

### ESPHome still uses `.local`

If logs show `pdc-mitsui-esp32.local`, the local YAML probably does not set `wifi.domain`.

Example:

```yaml
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  domain: .example.lan
```

After changing the domain, use direct-IP OTA if DNS is not ready yet:

```bash
esphome upload pdc-mitsui-esp32.yaml --device 192.0.2.44
```

Use your real IP only in private local configuration, not in the repository.

### OTA by name fails, OTA by IP works

Likely DNS/mDNS issue. Options:

- use `--device <IP>`;
- configure `wifi.domain`;
- check local DNS;
- avoid relying on `.local` if your network handles it poorly.

### Duplicate Home Assistant entities or `_2`

This can happen when older REST/template sensors already used the same names or unique IDs.

Recommended flow:

1. Back up the entity registry.
2. Disable or rename old REST entities.
3. Restart or reload Home Assistant.
4. Rename new ESPHome entities only after confirming they update correctly.

### Strange values on clones/rebrands

Do not immediately patch with random formulas. First collect:

- register;
- raw value;
- expected HMI value;
- operating mode;
- outdoor temperature;
- machine state.

Then open a discussion with anonymized data.

