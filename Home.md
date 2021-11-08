# Elf Cube Processor Card

This project is part of the Elf Cube. A 1970's retro computer system based on the RCS CDP1802 8 bit microprocessor.

![Processor Card image](images/ProcessorCard.jpg)

The processor card hosts the system CPU and one or two 32K memory chips (28C256 EEPROM or 62256 RAM)
Additionally EF4 and Q can be selected for a software driven bit-banged serial port available via a 6 pin connector on the edge of the board

## Jumpers

| Jumpers | Description |
| --- | --- |
| JP1/2 | Selects either ROM or RAM in the associated IC position. (Essentially connects pin 27 ro ~MWR or VCC |
| JP3 | Connects Serial RX to ~EF4 |
| JP4 | Connects Serial RX to ~Interrupt |

## Connectors

| Connector | Description |
| --- | --- |
| J1 | Serial Interface (TTL Levels) |
| J2 | Backplane connector |
