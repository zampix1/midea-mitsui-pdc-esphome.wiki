# Supported Models

This page separates validated hardware from likely compatible families. The project is Modbus-first: a model is considered supported only after its register map has been checked on the physical unit.

## Italiano

### Validato da questo progetto

| Stato | Marca | Famiglia/modello | Dettaglio | Note |
| --- | --- | --- | --- | --- |
| `validated` | Mitsui | PDC split 10 kW, piattaforma Midea | unita esterna 10 kW rilevata da HMI/Modbus, `reg123=10` | Letture principali e write controllato setpoint acqua su registro `11` validati. |

Il codice commerciale piu probabile della macchina usata per sviluppare il progetto e:

| Parte | Codice probabile | Stato |
| --- | --- | --- |
| unita esterna | `SHPAO10RP24MI` | probabile, da confermare con targhetta fisica |
| unita interna/idronica | `SHPAI100RP24MI` | probabile, da confermare con targhetta fisica |

Controller/HMI validato:

| Parte | Codice | Collegamento Modbus |
| --- | --- | --- |
| HMI cablato, modello sull'etichetta | `KJRH-120F/BMK0-E` | bus Modbus validato sui morsetti `H1/H2` sul retro dell'HMI |
| PCB dell'HMI, serigrafia | `KJR.120K.D.1.1.1-1` | identificazione della scheda, distinta dal modello commerciale HMI |

[Foto complete, etichetta modello e cablaggio H1/H2](https://github.com/zampix1/midea-mitsui-pdc-esphome/wiki/HMI-KJR-120K-RS485-Wiring).

Non pubblicare targhette con seriali o dati privati. Per confermare il modello, trascrivere solo marca e codice commerciale.

### Midea: famiglia target

La famiglia Midea piu vicina alla mappa usata dal progetto e la **Midea M-Thermal Arctic / M-Thermal A Series R32 4-16 kW**, con controller cablato e Modbus RTU su RS485.

Modelli Midea split/hydronic box candidati:

| Unita esterna | Hydronic box tipici | Stato |
| --- | --- | --- |
| `MHA-V4W/D2N8-B` | `HB-A60/CGN8-B`, `HB-A60/CD30GN8-B` | candidate |
| `MHA-V6W/D2N8-B` | `HB-A60/CGN8-B`, `HB-A60/CD30GN8-B` | candidate |
| `MHA-V8W/D2N8-B` | `HB-A100/CGN8-B`, `HB-A100/CD30GN8-B`, `HB-A100/CDS90GN8-B` | candidate |
| `MHA-V10W/D2N8-B` | `HB-A100/CGN8-B`, `HB-A100/CD30GN8-B`, `HB-A100/CDS90GN8-B` | candidate |
| `MHA-V12W/D2N8-B` | `HB-A160/CGN8-B`, `HB-A160/CD30GN8-B`, `HB-A160/CDS90GN8-B` | candidate |
| `MHA-V14W/D2N8-B` | `HB-A160/CGN8-B`, `HB-A160/CD30GN8-B`, `HB-A160/CDS90GN8-B` | candidate |
| `MHA-V16W/D2N8-B` | `HB-A160/CGN8-B`, `HB-A160/CD30GN8-B`, `HB-A160/CDS90GN8-B` | candidate |
| `MHA-V12W/D2RN8-B` | `HB-A160/CGN8-B`, `HB-A160/CD30GN8-B`, `HB-A160/CDS90GN8-B` | candidate, three-phase |
| `MHA-V14W/D2RN8-B` | `HB-A160/CGN8-B`, `HB-A160/CD30GN8-B`, `HB-A160/CDS90GN8-B` | candidate, three-phase |
| `MHA-V16W/D2RN8-B` | `HB-A160/CGN8-B`, `HB-A160/CD30GN8-B`, `HB-A160/CDS90GN8-B` | candidate, three-phase |

Varianti `B2`, `HBT-*`, `CD60*` e `CDS90*` possono essere molto vicine, ma devono essere validate con la checklist prima di abilitare scritture.

### Mitsui: famiglie candidate

Dal catalogo tecnico Mitsui risultano queste famiglie candidate.

Split:

| Unita esterna | Unita interna/idronica tipica | Stato |
| --- | --- | --- |
| `SHPAO4RP24MI` | `SHPAI60RP24MI` | candidate |
| `SHPAO6RP24MI` | `SHPAI60RP24MI` | candidate |
| `SHPAO8RP24MI` | `SHPAI100RP24MI` | candidate |
| `SHPAO10RP24MI` | `SHPAI100RP24MI` | validated family, exact label still requested |
| `SHPAO12RP24MI` | `SHPAI160RP24MI` | candidate |
| `SHPAO14RP24MI` | `SHPAI160RP24MI` | candidate |
| `SHPAO16RP24MI` | `SHPAI160RP24MI` | candidate |
| `SHPAO12RP24P3MI` | `SHPAI160RP24MI` | candidate, three-phase |
| `SHPAO14RP24P3MI` | `SHPAI160RP24MI` | candidate, three-phase |
| `SHPAO16RP24P3MI` | `SHPAI160RP24MI` | candidate, three-phase |

Indoor variants ending in `-EH` are possible candidates but not independently validated.

Monobloc candidates:

| Codice | Stato |
| --- | --- |
| `MHPP5RP24MI` | candidate |
| `MHPP7RP24MI` | candidate |
| `MHPP9RP24MI` | candidate |
| `MHPP12RP24MI` | candidate |
| `MHPP14RP24MI` | candidate |
| `MHPP16RP24MI` | candidate |
| `MHPP12RP24P3MI` | candidate, three-phase |
| `MHPP14RP24P3MI` | candidate, three-phase |
| `MHPP16RP24P3MI` | candidate, three-phase |
| `MHPA18RP24P3MI`, `MHPA22RP24P3MI`, `MHPA26RP24P3MI`, `MHPA30RP24P3MI` | unknown/candidate only |

### Not automatically supported

Do not assume compatibility for these newer or different families without a full read-only validation:

- Midea M-Thermal Nature / R290 families;
- Midea M-Thermal Arctic HT families;
- Midea `D2N7` / `D2RN7` families;
- Mitsui Multiflex or ACS-only products;
- VRF, air-conditioner or DHW-only Midea/Mitsui products.

### Validation rule

For any model outside the validated Mitsui 10 kW baseline:

1. Start read-only.
2. Confirm RS485 settings: `9600 8N1`, slave `1`.
3. Compare water inlet, water outlet, outdoor temperature, operating mode and setpoint with the HMI.
4. Confirm status/fault bits in known states.
5. Test register `11` with a reversible one-degree setpoint change.
6. Only then use writes regularly.

## English

### Validated by this project

| Status | Brand | Family/model | Detail | Notes |
| --- | --- | --- | --- | --- |
| `validated` | Mitsui | 10 kW split heat pump, Midea platform | 10 kW outdoor unit reported by HMI/Modbus, `reg123=10` | Main reads and controlled water setpoint write on register `11` validated. |

The most likely commercial pairing for the development unit is:

| Part | Likely code | Status |
| --- | --- | --- |
| outdoor unit | `SHPAO10RP24MI` | likely, confirm from physical nameplate |
| indoor/hydronic unit | `SHPAI100RP24MI` | likely, confirm from physical nameplate |

Validated controller/HMI:

| Part | Code | Modbus wiring |
| --- | --- | --- |
| wired HMI, product-label model | `KJRH-120F/BMK0-E` | validated Modbus bus on `H1/H2` at the back of the HMI |
| HMI PCB, silkscreen marking | `KJR.120K.D.1.1.1-1` | board identification, distinct from the HMI product model |

[Full photos, model label and H1/H2 wiring](https://github.com/zampix1/midea-mitsui-pdc-esphome/wiki/HMI-KJR-120K-RS485-Wiring).

Do not publish nameplate photos with serial numbers or private data. Transcribe only brand and commercial model code.

### Midea target family

The closest Midea family is **Midea M-Thermal Arctic / M-Thermal A Series R32 4-16 kW**, using a wired controller and Modbus RTU over RS485.

Candidate Midea split/hydronic-box models:

| Outdoor unit | Typical hydronic boxes | Status |
| --- | --- | --- |
| `MHA-V4W/D2N8-B` | `HB-A60/CGN8-B`, `HB-A60/CD30GN8-B` | candidate |
| `MHA-V6W/D2N8-B` | `HB-A60/CGN8-B`, `HB-A60/CD30GN8-B` | candidate |
| `MHA-V8W/D2N8-B` | `HB-A100/CGN8-B`, `HB-A100/CD30GN8-B`, `HB-A100/CDS90GN8-B` | candidate |
| `MHA-V10W/D2N8-B` | `HB-A100/CGN8-B`, `HB-A100/CD30GN8-B`, `HB-A100/CDS90GN8-B` | candidate |
| `MHA-V12W/D2N8-B` | `HB-A160/CGN8-B`, `HB-A160/CD30GN8-B`, `HB-A160/CDS90GN8-B` | candidate |
| `MHA-V14W/D2N8-B` | `HB-A160/CGN8-B`, `HB-A160/CD30GN8-B`, `HB-A160/CDS90GN8-B` | candidate |
| `MHA-V16W/D2N8-B` | `HB-A160/CGN8-B`, `HB-A160/CD30GN8-B`, `HB-A160/CDS90GN8-B` | candidate |
| `MHA-V12W/D2RN8-B` | `HB-A160/CGN8-B`, `HB-A160/CD30GN8-B`, `HB-A160/CDS90GN8-B` | candidate, three-phase |
| `MHA-V14W/D2RN8-B` | `HB-A160/CGN8-B`, `HB-A160/CD30GN8-B`, `HB-A160/CDS90GN8-B` | candidate, three-phase |
| `MHA-V16W/D2RN8-B` | `HB-A160/CGN8-B`, `HB-A160/CD30GN8-B`, `HB-A160/CDS90GN8-B` | candidate, three-phase |

`B2`, `HBT-*`, `CD60*` and `CDS90*` variants may be close, but they need validation before writes.

### Mitsui candidate families

Mitsui split candidates:

| Outdoor unit | Typical indoor/hydronic unit | Status |
| --- | --- | --- |
| `SHPAO4RP24MI` | `SHPAI60RP24MI` | candidate |
| `SHPAO6RP24MI` | `SHPAI60RP24MI` | candidate |
| `SHPAO8RP24MI` | `SHPAI100RP24MI` | candidate |
| `SHPAO10RP24MI` | `SHPAI100RP24MI` | validated family, exact label still requested |
| `SHPAO12RP24MI` | `SHPAI160RP24MI` | candidate |
| `SHPAO14RP24MI` | `SHPAI160RP24MI` | candidate |
| `SHPAO16RP24MI` | `SHPAI160RP24MI` | candidate |
| `SHPAO12RP24P3MI` | `SHPAI160RP24MI` | candidate, three-phase |
| `SHPAO14RP24P3MI` | `SHPAI160RP24MI` | candidate, three-phase |
| `SHPAO16RP24P3MI` | `SHPAI160RP24MI` | candidate, three-phase |

Mitsui monobloc candidates:

| Code | Status |
| --- | --- |
| `MHPP5RP24MI` | candidate |
| `MHPP7RP24MI` | candidate |
| `MHPP9RP24MI` | candidate |
| `MHPP12RP24MI` | candidate |
| `MHPP14RP24MI` | candidate |
| `MHPP16RP24MI` | candidate |
| `MHPP12RP24P3MI` | candidate, three-phase |
| `MHPP14RP24P3MI` | candidate, three-phase |
| `MHPP16RP24P3MI` | candidate, three-phase |
| `MHPA18RP24P3MI`, `MHPA22RP24P3MI`, `MHPA26RP24P3MI`, `MHPA30RP24P3MI` | unknown/candidate only |

### Sources

- Midea M-Thermal A Series product page: https://mbt.midea.com/global/hvac-goods/midea-products-category/heat-pumps/4kw-16kw-r32-m-thermal-a-series-mono-split220v
- Midea ERP model list: https://mbt.midea.com/global/support/erp-directive
- Mitsui heat pumps product pages: https://mitsuiairconditioner.com/en/heat-pumps/
- Mitsui heat-pump data sheets: https://mitsuiairconditioner.com/en/data-sheets/
- Community Midea Modbus compatibility notes: https://taphome.com/en/compatibility/midea-heat-pump/
