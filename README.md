Download Sony_WiFi_Timer_ESP32.bin to the PC and plug in the ESP32.
Open https://esptool.spacehuhn.com/, click Connect and choose your board's port, usually named CP210x, CH340 or USB Serial.
If the site offers Erase, run it once. This clears the old Bluetooth version.
Add the .bin file to one row only and set that row's address to 0 (same as 0x0). Leave the other rows empty or remove them.
Click Program and wait until it says it's done.
Press EN/RST on the board, or unplug it and plug it back in.


The camera is most likely set to a manual IP address. Switch it to Auto so the ESP32 can assign one:

On the camera, go to MENU → Network → Wi-Fi Settings → Access Point Set.
Select Sony-Timer and enter the password timelapse123 (all lowercase).
On the next screen, set IP Address Setting to Auto. You may need to scroll down to see it.
Leave Priority Connection off and press OK.
