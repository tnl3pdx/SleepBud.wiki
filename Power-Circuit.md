For input voltage, the SB uses:
- 5V USB input (only for powering ESP32 and components)
- 12V Barrel Jack

11/1/2024

Datasheet

-[Datasheet](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/5011/AMS1117.pdf)

For power circuit protection, need a way to switch between power supplies.
- Will use P-channel MOSFET for switching the 12V power off if 5V USB is present.