## Инструкции для установки Русской раскладки АО клавиатуры на Ubuntu/Pop!_OS.

```bash

git clone https://github.com/azamat-li/AO-keyboard.git && cd AO-keyboard
cp /usr/share/X11/xkb/symbols/ru /usr/share/X11/xkb/symbols/ru.bak # делаем резервную копию раскладки
cp ru /usr/share/X11/xkb/symbols/ru # заменяем раскладку
cp /usr/share/X11/xkb/rules/evdev.xml /usr/share/X11/xkb/rules/evdev.xml # делаем резервную копию правил
cp evdev.xml /usr/share/X11/xkb/rules/evdev.xml # заменяем правила

```

Затем нажимаем <kbd>Alt</kbd><kbd>r</kbd>, вводим букву <kbd>r</kbd> и нажимаем <kbd>Enter</kbd>.

---
Благодарим за пользование AO-клавиатурой.

