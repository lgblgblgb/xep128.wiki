* mode 1
 * about the original BoxSoft mouse
 * 4 nibble (2 byte) protocol
 * nibble counter warp-around
 * no watchdog (?) but Xep128 implements one (as an emergency) with 9000usec of time-out
 * uses J-columns
* mode 2
 * 8 nibble (4 byte) protocol, "extended MSX"
 * nibble counter never warps around
 * watchdog with 3000usec (triggered/stopped by RTS change)
 * uses J-columns
 * wheel is supported, but for whole byte a signed value
 * extended mouse buttons are supported
* mode 3 (**this is not the standard EnterMice, use mode 6 for that on K-columns!**)
 * 16 nibble (8 byte) protocol, "EnterMice"
 * nibble counter never warps around
 * watchdog with 1500usec (triggered/stopped by RTS change)
 * uses J-columns (note: mode 6 is about the same but with K-columns, which should be the normal case!)
 * wheel + extended buttons like with mode 2
 * EnterMice related extra information (+ 4 bytes = + 8 nibbles)
* mode 4
 * like mode 1, but uses K-columns instead of J.
* mode 5
 * like mode 2, but uses K-columns instead of J.
* mode 6
 * like mode 3, but uses K-columns instead of J.
 * as far as I can tell, this should be **the standard EnterMice native mode**
