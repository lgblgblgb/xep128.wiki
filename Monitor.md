# Xep128 monitor program

Xep128 has a somewhat lame monitor functionality. It's used as a "classic monitor program" (disassembly, memory dump, ...) but also for setting/querying emulation specific features. It can be accessed two different ways:

* From the emulated Enterprise directly with `:XEP` commands (or only `XEP` in case of eg an EXDOS window)
 * Note, most commands has long output lines. It's highly recommended to use 80 column display mode, eg in IS-BASIC command `text 80` does the trick.
* From the Xep128 console (press - in case of default keyboard mapping used - numeric key pad minus button in the emulator to access it). In this case the `XEP` or `:XEP` part of the command **cannot** be used.
 * In case of Windows a new console window should appear (do not try to close it by yourself ... use `CLOSE` command if you don't need it)
 * In case of Linux/UNIX the `stdin` will present a prompt (but you still use the "console window" hot-key first, in the emulator!), so you need start Xep128 from eg a terminal window for this.

## "Classic" monitor features

Please see later on the available commands.

Currently, Xep128 supports memory dump, disassembly. These commands need to specify address of the operation. Basically monitor continues the disassembly/memory dumping from the previous command entered if no address specification is given. If so, a single hex number is interpreted as the address from view point of the CPU. If two hex numbers are given separated by ':', the second number should be the segment number. In this case, the address is nothing to do with the CPU address. Also, though a segment is only 16K long, you can see things like C000 within a segment. For real, the lower 14 bit counts for the system, but for eg disassembly it **is** important in case of absolute addresses with jumps, or for being clear at the addresses printed at the beginning of lines, etc. Here you can see the difference of the two method:

For example command `memdump 3ff0` will do something like this:

    ; CPU paging relative from 3FF0
    3FF0:*F8 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ................
    4000:*00 F3 ED 56 3E 02 C3 2E C0 80 57 82 C6 81 C6 E5 C7 ..V>.....W......

While command `memdump 3ff0:f8` will do this:

    ; Absolute addresses from 3FF0:F8
    3FF0:=F8 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ................
    4000:=F9 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ................

The '*' before the segment number shows that it's "calculated" segment number from the CPU "page-segment mapping". In that example we had segment F8h on page 0 and segment 00h on page 1. The second example asked for "physical" segment addressing, so it only dumps the given segment and continues linearly, F9h is the next segment after F8h, simple enough. This mode is marked '=' before the segment numbers.