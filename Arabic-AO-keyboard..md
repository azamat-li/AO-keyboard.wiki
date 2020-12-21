## Instruction for installing Arabic AO-keyboard on Ubuntu/Pop!_OS.

```bash

git clone https://github.com/azamat-li/AO-keyboard.git && cd AO-keyboard
cp /usr/share/X11/xkb/symbols/id /usr/share/X11/xkb/symbols/id.bak # backup existing layout
cp id /usr/share/X11/xkb/symbols/id # replace layout
cp /usr/share/X11/xkb/rules/evdev.xml /usr/share/X11/xkb/rules/evdev.xml # backup existing rules
cp evdev.xml /usr/share/X11/xkb/rules/evdev.xml # replace rules

```

Then  <kbd>Alt</kbd><kbd>r</kbd>, enter letter <kbd>r</kbd>& press <kbd>Enter</kbd>.

---
Thank you for using AO-keyboard!

