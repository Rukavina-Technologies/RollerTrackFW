RollerTrack Firmware Update (Windows PC)
========================================

Use this package to install RollerTrack firmware from a Windows PC over USB.
It works on any RollerTrack, whatever firmware it runs now.

On firmware 1.4.0 or newer you can also update in the RollerTrack app:
Settings > Firmware. No PC needed.


What you need
-------------
- A Windows PC
- Your RollerTrack
- A USB cable that carries data (some charge-only cables do not)


Install
-------
1. Unzip this package to a folder on your PC.
2. Connect the RollerTrack to the PC with the USB cable.
3. Open "RT Firmware Updater.exe".
4. Device: pick the RollerTrack's COM port. Click Refresh if it is missing.
   It is usually the only port listed.
5. Firmware: keep "Included firmware" selected. It shows RollerTrack-M-HS.bin.
6. Click "Flash firmware" and confirm.
7. Keep the cable connected until the status line says "Firmware updated".
   The RollerTrack restarts on its own.

A PC install rewrites the whole device memory. Saved settings (roller
diameter, device name) go back to their defaults. Set them again in the app.


Troubleshooting
---------------
- No COM port: try another USB port or cable, then click Refresh.
  If it still does not show, Windows may need the CH340 USB driver
  (search "CH340 driver" on the manufacturer's site).
- Flash failed: unplug the RollerTrack, plug it back in, click Refresh and
  try again.
- Windows SmartScreen warning: click "More info", then "Run anyway".
- Still stuck: contact Rukavina Technologies support.


Files
-----
RT Firmware Updater.exe   The updater
RollerTrack-M-HS.bin      Firmware image
esptool.exe and others    Flashing tools used by the updater (Espressif esptool)
THIRD-PARTY-NOTICES.txt   Licenses for the included third-party software
