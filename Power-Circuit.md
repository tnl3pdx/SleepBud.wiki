## Datasheets:
-[AMS1117](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/5011/AMS1117.pdf)

-[AZ1084C](https://www.diodes.com/assets/Datasheets/AZ1084C.pdf)

## 11/1/2024
For input voltage, the SB uses:
- 5V USB input (only for powering ESP32 and components)
- 12V Barrel Jack

For power circuit protection, need a way to switch between power supplies.
- Will use P-channel MOSFET for switching the 12V power off if 5V USB is present.

## 11/13/2024
- For LED power, AMS1117 can not supply the required 4 Amps of current for all LEDs.
- Instead, using the AZ1084CD chip which can provide up to 5 Amps




