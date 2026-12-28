# MeshCore repeater setup

Use this procedure on the bench before the repeater goes into the solar housing. The RAK13302 label reads **001**, so the 3.7 V battery on the RAK19007 must be connected.

## 1. Prepare the hardware

1. Confirm the RAK13302 label reads **001** and that the RAK3400 and RAK13302 are seated and screwed to the RAK19007.
2. Connect the 915 MHz LoRa antenna to the gold connector on the RAK13302.
3. Connect the Bluetooth antenna to the gold connector on the RAK3400.
4. Leave both antennas connected for every later step, including USB programming.
5. Check the 18650 polarity against the **+** mark on the RAK19007 battery jack. The pin nearest the board edge is GND. Plug the battery into that jack only after the polarity matches.
6. Leave the DFRobot board disconnected for this bench setup. A USB cable from the PC will power the board for programming.

## 2. Flash MeshCore repeater firmware

1. Use Chrome or Edge on the PC.
2. Connect a USB-C cable from the PC to the RAK19007.
3. Open [https://flasher.meshcore.io](https://flasher.meshcore.io).
4. Select **RAK WisMesh 1W Booster (3401 + 13302)**.
5. Select the **Repeater** role.
6. If the flasher does not see the board, quickly double-tap the RESET button on the RAK19007. The board should appear as a USB drive.
7. Click **Flash** and wait until it finishes. Use **Erase Flash** only if the flash fails or the board will not start.
8. After the flash, the board reboots. A freshly flashed repeater starts on the European radio default, so it will not hear a U.S. mesh until the next section is done.

## 3. Configure the repeater over USB

1. Keep the USB cable connected.
2. Open [https://config.meshcore.io](https://config.meshcore.io).
3. Click **Connect** and select the repeater’s serial port.
4. Set the repeater name.
5. Set a new admin password. The factory password is `password`. Write the new password down.
6. Leave the guest password blank.
7. Set the radio preset to **USA/Canada**, unless the local MeshCore mesh uses different settings. The U.S. preset is:
   - Frequency **910.525 MHz**
   - Bandwidth **62.5 kHz**
   - Spreading factor **7**
   - Coding rate **5**
8. Set transmit power to **16**. On this board, that radio-chip setting produces about **24 dBm** at the antenna. The U.S. grant for this module is about **24.6 dBm**. Do not set **22**. On this board, **22** drives the amplifier to about **30 dBm**.
9. Leave repeating turned on.
10. Set latitude and longitude if the repeater should appear on the map. This is optional.
11. Click **Save settings**, then reboot the board.

## 4. Check the settings

In the configuration page console, or in the flasher console, run:

```text
get name
get radio
get tx
get repeat
```

Confirm the name, `910.525,62.5,7,5`, transmit power `16`, and repeat `on`. If the radio settings are wrong, set them and reboot:

```text
set radio 910.525,62.5,7,5
set tx 16
reboot
```

## 5. Connect the solar power

1. Disconnect the PC USB cable.
2. Wire the solar panel, DFRobot board, and both batteries as shown in `solar-meshcore-repeater-wiring.jpg`.
3. Measure the panel in full sun. The DFRobot solar input must stay under **6.5 V**.
4. Connect the DFRobot USB-A output to the RAK19007 USB-C port with the USB-A to USB-C cable.
5. If the DFRobot 5 V output stays off after the battery is connected, press the DFRobot **BOOT** button once.
6. Confirm the DFRobot charge light comes on in sunlight and the RAK19007 charge light comes on while the RAK battery is charging.

## 6. Check that the repeater is on the mesh

1. Use a separate MeshCore companion radio connected to the phone app.
2. Make sure that companion uses the same radio settings as the repeater.
3. Look for the repeater in the companion’s contact list, or send an advert from the repeater after it is powered.
4. Log in to the repeater from the companion with the admin password if settings need to change later. Repeater firmware does not accept a Bluetooth connection.
