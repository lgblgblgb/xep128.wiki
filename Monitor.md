# Xep128 monitor program

Xep128 has a somewhat lame monitor functionality. It's used as a "classic monitor program" (disassembly, memory dump, ...) but also for setting/querying emulation specific features. It can be accessed two different ways:

* From the emulated Enterprise directly with `:XEP` commands (or only `XEP` in case of eg an EXDOS window)
 * Note, most commands has long output lines. It's highly recommended to use 80 column display mode, eg in IS-BASIC command `text 80` does the trick.
* From the Xep128 console (press - in case of default keyboard mapping used - numeric key pad minus button in the emulator to access it). In this case the `XEP` or `:XEP` part of the command **cannot** be used.
 * In case of Windows a new console window should appear (do not try to close it by yourself ... use `CLOSE` command if you don't need it)
 * In case of Linux/UNIX the `stdin` will present a prompt (but you still use the "console window" hot-key first, in the emulator!), so you need start Xep128 from eg a terminal window for this.

