Commmand Line | Configuration file | :XEP command|Meaning, comments
--------------|--------------------|-------------|-----------------
-audio 1      | audio = 1          | :XEP AUDIO 1|Enables sound emulation (0 disables is).
-config PATH  | | | Use the given configuration file, "none" disables even the default "@config". Must be the first option if used!
-debug PATH   | debug = PATH       | | Enables writing "debug" file, slows emulator down a lot ("none" disables it).
-fullscreen 1 | fullscreen = 1     | | Starts Xep128 in full screen mode (0 disables it).
-mousemode 1  | mousemode = 1      | :XEP MOUSE 1| Sets mouse emulation mode, 1-6 (1-3 = J-column 2,4,8 bytes protocol, 4-6 = same for K-column)
-primo PATH   | primo = PATH       |:XEP PRIMO PATH|Starts primo emulation if PATH is not "none". Not so much usable currently, PATH will be the (Primo) program to be loaded, it does not work yet.
-printfile PATH|printfile = PATH   | |Sets the file name/path for printer emulation, bytes sent will be written here.
-ram 512      | ram = 512          |:XEP RAM !512| Sets amount of RAM (minimum: 64K), continuously from downwards.
-ram @E0,E2-E3| ram = @E0,E2-E3    |:XEP RAM !@E0,E2-E3|Sets RAM segments "by hand", even ranges (E0 and E2-E3 here)
_check output_|                    |:XEP RAM     | Displays the memory layout
-rom@0C PATH  | rom@0C = PATH      | |ROM image from "PATH" to segment (hex) 0C. :XEP cannot be used for this
-sdimg PATH   | sdimg = PATH | | Sets SD card cartridge SD card image (VHD) path to be used
-epkey@XY NAME| epkey@XY = NAME | | Configure one key for EP / emulator. More about this later.

Notes:

* all options in configuration file and command line needs a parameter, even "fullscreen" which can be thought that just mentioning it in command line is enough, but the parser expects a parameter
* -rom@XX options can be specified more times with different XX values for different segments, of course
* ROM images can be any size (which fits, course) even concatenated sets of ROMs, but must be at least 16K and size should be multiple of 16K (segment size) 
* -ram option can be specified only **once** thus you must include all segments within one option
* -ram option has the ability to assign SRAM segment with '=' prefix, ie @E0,=E2,E8-EF where E2 is SRAM segment
* SRAM segments are loaded/saved by the emulator automatically, in the preferences directory with names sram-XX.seg for segment XX. Otherwise SRAM behaves like RAM.
* :XEP RAM statements are given with '!' this is a safety task, because _runtime configuration causes rebooting of EP_
* VRAM is always 64K and always defined even without mentioning in the @ syntax of "ram" option