# What it does
Changes the right ctrl key to the context menü / right click / compose / KEY_MENU button for quick navigation and actions with they keyboard
# Install
Create rule:
```sh
sudo nano /etc/udev/hwdb.d/95-all-keyboards.hwdb
```
for PS/2 and USB/Bluetooth keyboards, which have different key codes:
```
# Rule for laptop keyboard  (PS/2)
evdev:atkbd:dmi:bvn*:bvr*:bd*:svn*:pn*:pvr*
 KEYBOARD_KEY_9d=compose

# Rule for all USB/Bletooth keyboards
evdev:input:b*v*p*e*
 KEYBOARD_KEY_700e4=composeevdev:input:b*v*p*e*
 KEYBOARD_KEY_700e4=compose
```

Update database:
```
sudo systemd-hwdb update
sudo udevadm trigger
```

# Notes
Alternative way is to use keyd.
