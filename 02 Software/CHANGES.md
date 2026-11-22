# Changes over factory V1.01

This branch starts at Randomwaves commit `858322d`, the factory V1.01 source, and adds one fix per commit so each can be cherry-picked on its own. Hardware-tested on one Drumboy Pro from 2026-11-07, installed over SWD; see each commit message for details.

| Commit | Change | Tested |
|---|---|---|
| `43ec49c` | Fill-slot leak. `Bank::resetBeat` freed nothing because it deactivated the beat before checking who owned the slot; the fill table filled with orphans and BASIC_2/BASIC_4 stopped being selectable until a reboot. Slot is freed first; a full clear drops the whole table. Host test in `tests/`. | Yes, three Clear / New File rounds |
| `41e1355` | daupuck's "fix buffer overflows and silent SD read/write failures": WAV `chunkSize < 24` clamp, `sd_read` treats a short read as an error, longer instrument file name buffer. Application files only. | Builds; daupuck tested it in their fork |
| `9c38001` | `kVersionMinor = 0x0B` (V1.11) so SD packages from this branch are not labelled 1.01. The app never shows this value. | n/a |
| `16f68f4` | `lcd_drawGlobalMenuData` drew through a pointer to a buffer declared inside a `case`; the paste action compared a bool against -1. Both from daupuck's split commit, without the split. | Builds, compiler warnings gone |
| `bf07c1d` | `CMakeLists.txt` and `cmake/arm-none-eabi.cmake` in `Drumboy-Pro-App-H723/`, CubeIDE Debug flags. | Builds with Arm GNU 14.3.rel1 |
| `2f4c43f` | Randomwaves/Drumboy-Pro#1. After `HAL_I2C_EV_IRQHandler`, an I2C3 or I2C4 event with no owning transfer (`XferISR == NULL`) is cleared and its enables dropped instead of re-entering forever. `i2c3_orphan` / `i2c4_orphan` count the events for an SWD read. | Compiles; not yet triggered on the unit |
| `ca5c2b6` | `keyboard_resetI2C` did a bare RCC reset, leaving I2C3 disabled while the HAL handle said READY; the next blocking codec write would hang the main loop. Now `HAL_I2C_DeInit`, reset pulse, `MX_I2C3_Init`. | Compiles |
| `9ff7444` | Upstream PR #3 by grafster: SD DMA reads into buffers that are not word aligned landed 2 bytes early (SDMMC IDMA ignores the low address bits), corrupting WAVs whose data chunk is not at a multiple of 4. Enables the FatFs scratch-buffer path for unaligned buffers, waits for the card between scratch sectors, aligns the sample load buffer. | Builds; grafster tested it on their unit |
| `9e71acd` | `Firmware/make_sd_package.py` builds and checks SD packages (same format as `Drumboy-Pro-Firmware-Builder.cpp`); CMake post-build writes `Drumboy_Pro_Fw_01_11.bin`. | Repacks the factory payload byte for byte |
| `385e9ec` | This file. | n/a |
| `5f76f21` | Five sprintf buffers one byte too short for their terminator (`fileNum[3]` with `%03d`, `numSample[4]` with `%04d`, the precount `kCountDownData[2]` with `%02d`, `kData[10]` with a 10-character format), and an unassigned encoder no longer reads one past `kEncoderFuncDataLibrary`. Found with cyberyak's simulator on Linux: the precount NUL cleared a saved `this` there and REC from idle stopped working. | Builds; all four simulator tests pass with the fixes |
| `a1a1e91` | From daupuck's v2.09 freeze fixes (`1ee8076`, branch `fix/freeze-hunt`): `I2C3_BusRecover()` clocks a stuck slave off SDA and re-initialises I2C3 without `Error_Handler`, replacing the `ca5c2b6` sequence; codec transfers wait 10 ms instead of forever and a failed read is no longer written back; the keypad scanner times out a read (20 ms) or a busy bus (50 ms), retries failed transfers and reads a keypad whose INT line stayed low after a missed edge. Their watchdog and crash log are not taken. | Builds; daupuck's branch is their own test, not yet run on our unit |
| `307d2ad` | Merge of MiguelMoraleja/Drumboy-Pro `v1.16` (`d38d6e2`): beat editing, EUCLID page, song mode, NOTE page, undo, autosave, MIDI rework, stereo and pan, dub mixer, crash record and watchdog, his Makefile, host tests and docs. Everything above stays; the fill-slot fix moved into his `Fill.h` (his tree still had the leak), the SD scratch buffer stays on without the data cache, and the version is now 1.16. Conflict choices are in the commit message. | Builds both ways, 23 host tests pass, pattern test in the simulator; not run on the unit |
| `fb9f25e` | SD read cache flush from Miguel's `3d41fd7` (after v1.16); CMake option `DRUMBOY_DCACHE`, default off; two casts so the application compiles for a 64-bit host. | Builds |
| `fd04bcc` | Merge of MiguelMoraleja/Drumboy-Pro `v1.19` (`4ed0178b`): sample pool (samples up to 20 s), bounded SD waits, atomic saves, generators, quantize modes and strength. Song files gain `EUC`, `GEN` and `QNT` blocks; a file missing one loads the old defaults. The I2C orphan guard, the daupuck codec timeouts, the SD scratch buffer (on with the cache off) and the alignment mask stay. Version is 1.19. The untagged commits past this tag are not included. | Host tests pass; both builds link. Not run on the unit |

## Build

Two builds since the merge of Miguel's v1.16. The CMake build below is this fork's: data cache off unless `-DDRUMBOY_DCACHE=ON`, package named from `kVersionMinor` in `Global.h`. Miguel's `Makefile` (`make package`, data cache on unless `DCACHE=0`, version from `Version.h`) builds the same sources; give it its own directory, `make BUILD=build-make`, because `build/` is the CMake tree. Keep `Version.h` and `kVersionMinor` equal. Host tests: `make -C "02 Software/tests"`.

Arm GNU Toolchain 14.3.rel1, CMake, Ninja. The toolchain file looks in `$ARM_GNU_HOME/bin`, then a `tools/arm-gnu-toolchain-*-arm-none-eabi/` directory up to four levels above the project, then `/tmp/arm-gnu-14.3`, then `PATH`:

```
cd "02 Software/Drumboy-Pro-App-H723"
cmake -G Ninja -S . -B build -DCMAKE_TOOLCHAIN_FILE=cmake/arm-none-eabi.cmake
ninja -C build
```

The public toolchain does not reproduce the factory bytes (factory source builds to 579144 bytes, the shipped payload is 579224).

## Install

Put exactly one `Drumboy_Pro_Fw*.bin` in the SD card root and power up. The factory bootloader installs the first match it finds, CRC-checks before and after writing, then moves the package to `System/Firmware/` on the card (wiping that folder first) or deletes it on failure. Keep the factory package `Firmware/Drumboy_Pro_Fw_01_01.bin` off the card until you need it.

Over SWD: `probe-rs download --chip STM32H723ZG --protocol swd --binary-format bin --base-address 0x08020000 --verify build/Drumboy-Pro-App-H723.bin`. The bootloader stays untouched either way.
