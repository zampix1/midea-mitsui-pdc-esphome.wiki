# Home Assistant

The ESPHome package is the primary deliverable. Home Assistant package and dashboard YAML files are provided as optional examples.

```text
home-assistant/packages/pdc_mitsui.yaml
home-assistant/dashboards/pdc_mitsui_dashboard.yaml
```

## Italiano

Questi file sono utili se si migra da un vecchio exporter HTTP su Raspberry Pi. Prima di copiarli in produzione, controllare entity ID, dashboard e automazioni locali.

I comandi locali `HEAT PDC`, `COOL PDC` e `OFF PDC` non sono write Modbus ESPHome generici. Nel sistema validato comandano gli switch locali `switch.pdc_caldo` e `switch.pdc_freddo`, poi il cambio viene verificato via readback Modbus. Vedere [[Write Controls and Safety]].

## English

These files are useful when migrating from an older Raspberry Pi HTTP exporter. Before copying them into production, review entity IDs, dashboard references and local automations.

Local commands such as `HEAT PDC`, `COOL PDC` and `OFF PDC` are not generic ESPHome Modbus writes. In the validated installation they drive local `switch.pdc_caldo` and `switch.pdc_freddo` entities, then the mode change is verified through Modbus readback. See [[Write Controls and Safety]].

