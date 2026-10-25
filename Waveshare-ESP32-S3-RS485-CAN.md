# Waveshare ESP32-S3-RS485-CAN

This is the validated board for the current ESPHome port.

## Pins

| Signal | GPIO |
| --- | --- |
| RS485 TX | GPIO17 |
| RS485 RX | GPIO18 |
| RS485 DE/RE flow control | GPIO21 |

## Serial Settings

| Setting | Value |
| --- | --- |
| Baud rate | 9600 |
| Data bits | 8 |
| Parity | none |
| Stop bits | 1 |

## Heat Pump Wiring

The validated installation connects the Waveshare RS485 port to the wired HMI/controller terminals, not directly to a removed controller.

See the [HMI KJRH-120F/BMK0-E photo and wiring guide](https://github.com/zampix1/midea-mitsui-pdc-esphome/wiki/HMI-KJR-120K-RS485-Wiring) for the complete PCB, product label and H1/H2 close-up. The HMI housing must be opened with power isolated to reach the rear `H1/H2` pair; the `A/B` labels on the `X/Y/E/B/A` strip are not the validated Modbus data pair.

## Italiano

Il progetto usa solo la parte RS485 della board. Il transceiver CAN non e richiesto.

Se si usa un ESP32 diverso con transceiver RS485 esterno, si possono sovrascrivere le substitution:

```yaml
substitutions:
  pdc_uart_tx_pin: GPIO17
  pdc_uart_rx_pin: GPIO18
  pdc_rs485_flow_control_pin: GPIO21
```

## English

The project only uses the RS485 side of the board. The CAN transceiver is not required.

If using another ESP32 with an external RS485 transceiver, override the pin substitutions:

```yaml
substitutions:
  pdc_uart_tx_pin: GPIO17
  pdc_uart_rx_pin: GPIO18
  pdc_rs485_flow_control_pin: GPIO21
```

