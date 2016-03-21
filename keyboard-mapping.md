# Keyboard handling of Xep128

Keyboard - of course - is used to emulate Enterprise keyboard in Xep128, but also for some important functions as "hot keys". The layout of the keyboard (and also of hot keys) can be modified by the user, see later.

## Default hot keys

Default hot keys in Xep128 are to following:

* `F9`: exit
* `F10`: screenshot (in PNG format)
* `F11`: toogle full screen on/off
* `Pause/break`: RESET (if `SHIFT` also pressed, then cold reset, with clearing the memory first)
* `Page Up`: increase CPU speed (available options: 4MHz, 6MHz, 7.12Mhz, 10MHz)
* `Page Down`: decrease CPU speed

## Emulated Enterprise keyboard

Keyboard emulation of the Enterprise is done in a position (rather than symbolic) way. That means, SHIFT is forwarded as a key event, thus, it's only possible to emulate keyboard layout, where the shifted/unshifted key press status is the **same** on your PC keyboard and would be on the real Enterprise as well. The default keyboard layout tries to imitate the layout of the EP, eg next to letter 'L' there is ':'. Also, please note, that your non-US keyboard layout may create an odd situation. Xep128 uses SDL scan codes, which may or may not means the real keys even not on the PC keyboard, if you use a national keyboard layout :(