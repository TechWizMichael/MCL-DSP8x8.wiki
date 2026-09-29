# Ordering the hardware
KiCAD projects as well as production files are available for each board that has been or will be verified.

JLCPCB is the go-to for ordering, as the production files available are what is used for verifying physical hardware.

# Setup
Needed:
* Programming cable (UART for first time, USB or UART afterward)
* 12V power supply - Recommended 1A minimum.
* Connector boards
* Main board

1. Connect a nominal 12V power supply to the DC input.
2. Connect the programming cable to the main board. Note labels for UART pins. RX on the board is ESP32's RX pin, and likewise for TX.
