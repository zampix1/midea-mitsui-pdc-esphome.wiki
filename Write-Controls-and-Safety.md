# Write Controls and Safety

This page separates three different control layers that are easy to confuse.

## Italiano

### Sintesi

Il progetto non espone tutti i registri Modbus scrivibili della PDC.

In produzione sono validati questi controlli:

| Controllo | Dove vive | Tipo | Stato |
| --- | --- | --- | --- |
| Scrivi T mandata | ESPHome Modbus | write holding register `11` | validato |
| HEAT PDC | Home Assistant / impianto locale | comanda `switch.pdc_caldo` e legge conferma via Modbus | validato localmente |
| COOL PDC | Home Assistant / impianto locale | comanda `switch.pdc_freddo` e legge conferma via Modbus | validato localmente |
| OFF PDC / stop richiesta | Home Assistant / impianto locale | spegne `switch.pdc_caldo` e `switch.pdc_freddo` | comando locale, da confermare su ogni impianto |

Quindi:

- `Scrivi T mandata` e' un vero write Modbus ESPHome.
- `HEAT PDC`, `COOL PDC` e `OFF PDC` non sono write Modbus ESPHome diretti: sono comandi Home Assistant sugli switch locali dell'impianto.
- Il cambio stagione e' comunque confermato dal readback Modbus sui registri modo.

### Write Modbus ESPHome

Il solo write Modbus esposto dal package ESPHome e':

| Registro | Entity | Funzione | Guardie |
| --- | --- | --- | --- |
| `11` | `number.pdc_mitsui_esp32_pdc_mitsui_setpoint_water_target` | setpoint acqua/mandata | range legato al modo corrente |

Guardie applicate dal firmware:

| Modo letto da registro `101` | Range consentito |
| --- | --- |
| `2` cooling | `5..25 C` |
| `3` heating | `25..60 C` |
| altro modo | write rifiutato |
| modo non disponibile | write rifiutato |

### HEAT / COOL / OFF PDC

Nel sistema Home Assistant locale erano presenti i tasti:

- `HEAT PDC`
- `COOL PDC`
- `OFF PDC`
- `Scrivi T mandata`

La logica HA e':

| Tasto | Azione HA |
| --- | --- |
| `HEAT PDC` | spegne `switch.pdc_freddo`, attende 1 secondo, accende `switch.pdc_caldo` |
| `COOL PDC` | spegne `switch.pdc_caldo`, attende 1 secondo, accende `switch.pdc_freddo` |
| `OFF PDC` | spegne `switch.pdc_caldo` e `switch.pdc_freddo` |

Questi switch appartengono all'impianto Home Assistant locale. Non fanno parte del firmware ESPHome pubblico e non devono essere assunti disponibili su altri impianti.

### Test controllato HEAT/COOL

Test eseguito il 2026-07-02 tramite Home Assistant:

| Step | Switch HA | Readback Modbus | Setpoint | Esito |
| --- | --- | --- | --- | --- |
| stato iniziale | `pdc_freddo=on`, `pdc_caldo=off` | `mode_set_raw=2`, `operating_mode_raw=2`, `cooling` | `17 C` | ok |
| `HEAT PDC` | `pdc_caldo=on`, `pdc_freddo=off` | `mode_set_raw=3`, `operating_mode_raw=3`, `heating` | `29 C` | ok |
| ritorno `COOL PDC` | `pdc_freddo=on`, `pdc_caldo=off` | `mode_set_raw=2`, `operating_mode_raw=2`, `cooling` | `17 C` | ok |

Durante il test:

- `binary_sensor.pdc_mitsui_modbus_read_errors = off`
- `binary_sensor.pdc_mitsui_esp32_pdc_mitsui_alarm = off`

### Mappa Modbus di test

La vecchia fase di sviluppo conteneva anche una mappa sperimentale con molti write candidati: cambio modo diretto, parametri ACS, curve climatiche, bitfield e registri packed.

Quella mappa di test non e' pubblicata come configurazione attiva e non e' caricata nel package ESPHome pubblico come controlli write.

La wiki contiene invece:

- la mappa lettura normalizzata del package ESPHome;
- il write validato del registro `11`;
- i comandi HA locali `HEAT/COOL/OFF` documentati come logica di impianto, non come write Modbus ESPHome generici.

Motivo: diversi registri sono packed, alcuni hanno effetti immediati su compressore, resistenze, ACS o curve climatiche, e i cloni Midea possono divergere. Pubblicarli come write pronti all'uso sarebbe rischioso.

### Regola per nuovi write

Per promuovere un registro da test a produzione:

1. leggere il registro e confrontarlo con HMI;
2. documentare valore prima/dopo;
3. fare una sola modifica reversibile;
4. verificare readback Modbus e HMI;
5. ripristinare il valore iniziale;
6. osservare allarmi e comportamento macchina;
7. solo dopo aggiungerlo come entity ESPHome protetta.

## English

### Summary

The project does not expose every writable Modbus register of the heat pump.

Validated production controls are:

| Control | Layer | Type | Status |
| --- | --- | --- | --- |
| Write supply-water target | ESPHome Modbus | holding register `11` write | validated |
| HEAT PDC | Home Assistant / local installation | drives `switch.pdc_caldo`, confirmed by Modbus readback | locally validated |
| COOL PDC | Home Assistant / local installation | drives `switch.pdc_freddo`, confirmed by Modbus readback | locally validated |
| OFF PDC / stop request | Home Assistant / local installation | turns both local request switches off | local command, validate per installation |

`HEAT PDC`, `COOL PDC` and `OFF PDC` are not generic ESPHome Modbus writes. They are Home Assistant commands for local request switches, with the heat pump mode confirmed afterwards via Modbus registers.

### ESPHome Modbus Write

The only ESPHome Modbus write exposed by the public package is register `11`, the water/supply target setpoint.

| Mode from register `101` | Allowed range |
| --- | --- |
| `2` cooling | `5..25 C` |
| `3` heating | `25..60 C` |
| any other mode | write refused |
| mode unavailable | write refused |

### Development/Test Modbus Map

The early development phase also had an experimental map with many candidate writes: direct mode changes, DHW parameters, weather curves, packed bitfields and advanced settings.

That test map is not published as active configuration and is not loaded into the public ESPHome package as writable controls.

The wiki contains the normalized read map from the ESPHome package, the validated register `11` write, and the local Home Assistant `HEAT/COOL/OFF` command model.

New writes should be promoted one register at a time, with HMI comparison, reversible tests, readback checks and observation before being exposed as ESPHome controls.
