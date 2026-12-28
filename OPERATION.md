# Repeater operation, from input to output

The repeater takes sunlight, stores it, and uses that stored energy to hear LoRa packets and send selected packets back out. The wiring is shown in `solar-meshcore-repeater-wiring.jpg`.

## Power in

1. The Harbor Freight solar panel feeds the DFRobot board.
2. The DFRobot board charges its own 3.7 V battery.
3. When that battery has charge, the DFRobot board boosts the battery voltage to 5 V on its USB-A output.
4. A USB-A to USB-C cable carries that 5 V to the USB-C port on the RAK19007.
5. The RAK19007 uses the 5 V to charge the 3.7 V battery on its battery jack, at about 350 mA.

## Power inside the RAK boards

1. The RAK19007 steps the RAK battery voltage down to 3.3 V for the RAK3400.
2. The same battery voltage also goes to the RAK13302.
3. The RAK13302 boosts that battery voltage to 5 V for its amplifier.
4. The label on the RAK13302 reads **001**, so this battery is required for the radio to transmit at power.

## Radio in

1. The 915 MHz antenna on the RAK13302 picks up MeshCore packets.
2. The RAK13302 receives them and passes them to the RAK3400.

## What the repeater does

The RAK3400 runs the MeshCore repeater firmware. It checks each packet and forwards the ones the mesh needs repeated. It does not repeat every packet it hears.

## Radio out

When the RAK3400 decides to repeat a packet, it sends that packet to the RAK13302. The RAK13302 amplifier transmits it through the same 915 MHz antenna. Keep the output near 24 dBm.

## Setup and later access

Programming and the first setup use the RAK19007 USB-C port connected to a PC. After that, a separate companion radio can manage the repeater over LoRa. Fit both the LoRa antenna and the Bluetooth antenna before any power is applied, including USB power from the PC.

The setup steps are in `REPEATER-SETUP.md`.
