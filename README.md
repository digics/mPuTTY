# mPuTTY

Modified PuTTY 0.85 for Windows: configurable serial input buffer size and event character.

This is an unofficial modification of PuTTY. It is not affiliated with or endorsed by the
PuTTY authors. The original PuTTY is at https://www.chiark.greenend.org.uk/~sgtatham/putty/

This version of mPuTTY is intended for advanced users.

Created by digi_cs (with Sanch0 and Claude), Nov 2026.

## What is added

### m4

**Input buffer size** (Connection > Serial > Input buffer size (KB), default 1024 KB)

Sets the size of the input queue the serial driver keeps for the port (Win32 `SetupComm`).
Under Windows this is critical: a typical default queue of 4 KB holds only about 40 ms of
data at 1 Mbaud, while the Windows scheduler can easily take the CPU away from a process for
20, 60 or 200+ ms. The queue overflows and data is lost. 1 MB covers more than 10 s of data
at 1 Mbaud.

The Event Log shows `SetupComm: input queue N bytes` (or `SetupComm failed: ...`).

**Event character** (Connection > Serial > Event character, default enabled, 7F)

Sets `DCB.EvtChar`. On FTDI adapters reception of this byte makes the chip send its receive
buffer to the PC in the nearest USB transaction, without waiting for the latency timer.
Send a single 7F after each short packet and the PC gets the packet immediately.

The value is entered in hex. With the checkbox cleared the field is greyed out and the event
character is not touched. The Event Log shows `Configuring event character 7F`.

Both settings are saved in sessions (`SerialInputBuffer`, `SerialEventCharSet`,
`SerialEventChar`). The help (F1) contains an mPuTTY section.

## Changed files

Compared to the original PuTTY 0.85 sources:

- `conf.h` - three new settings
- `config.c` - new controls on the Serial panel and their handlers
- `dialog.h`, `windows/controls.c` - `dlg_editbox_enable` (greying out an edit box)
- `windows/serial.c` - `SetupComm` and `EvtChar`
- `windows/dialog.c` - About box
- `doc/blurb.but`, `doc/mputty.but`, `doc/CMakeLists.txt` - help

## Building

Cross-compiled on Linux with mingw-w64 (gcc 13), CMake and Halibut 1.3 (for the help file):

    cmake <src> -DCMAKE_TOOLCHAIN_FILE=<src>/cmake/toolchain-mingw.cmake -DCMAKE_BUILD_TYPE=Release
    make doc
    cmake . -DPUTTY_EMBEDDED_CHM_FILE=<build>/doc/putty.chm
    make putty

Note: mingw `windres` loses the quotes of `-DEMBEDDED_CHM_FILE`, which gives
`help.rc2:4: syntax error`. Compile `windows/putty.rc` by hand with
`'-DEMBEDDED_CHM_FILE=\"<path>/putty.chm\"'` and then run `make putty` again.

## Licence

PuTTY is copyright Simon Tatham and contributors and is distributed under the MIT licence.
See `LICENCE`. The modifications are distributed under the same licence.