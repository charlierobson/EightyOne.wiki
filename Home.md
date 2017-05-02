EightyOne dev wiki

## WIP V1.3

* The vertical scrollbar shown in the History window is too far over and so only partial visible.
* Memory edits not allowed while the debugger is in free running mode.
* The Memory window now refreshes after an edit is made.
* Bug fix to the ZXpand “read only file” problem where the ROM shadow is disabled after loading.
* Changed how ZXpand ROM overlay works, which fixing a few problems with demos.
* ZXpand banner text changed to "ZXPAND EO x.y" to avoid the user mistaking it for the hardware version.
* T81 format enhanced to tolerate new block types, specifically the <metadata> block introduced by 81-libretro emulator.
* Inclusion of edition 1 ZX81 ROM. The default ZX81 ROM is still the edition 2.
* Bug fix to the Flash Load mechanism that prevented some programs from loading, e.g. Software Farm's Bouncing Bert.
* The Interface1 RS232 baud rate is now calculated based on machine clock rate rather than hard-coded to 3.5MHz.
* Disassembler now correctly handles instructions above $8000 on a ZX80/81 where bit 6 is set.
* The History window is now refreshed when it gets resized by the user.
* Improved the performance of the History capture feature under the Debug window.
* The Memory window now displays offsets numbers as column headings.
* The Memory window now displayed the address in the status bar when hovering the mouse cursor over the Sinclair characters when in 'Traditional' view mode.
* Bug fix to locked the “Previous/Next Change” buttons within the status bar of the Memory window when resizing the window using the grip control.
* Bug fix to the display of the address in Memory Window when in 'Word' view mode.
* Bug fix to the tape block to a wav file conversion routine that could prevent a valid conversion occurring.
* Bug fix to the number of T-states assumed per frame for the ZX81 and ZX80.
* The Memory and Symbol buttons in the Debug window now toggle the visibility of their respective windows.
* Scrolling mechanism of the Memory window enhanced to provide more logical behaviour.
* Default position of all windows set to be within screen area of 500 x 500 pixels such that all will initially appear within the monitor bounds.
* The Tape Manager inserts a description block with text “Created with EightyOneTZX”. This has been changed to “Created using the EightyOne emulator”.
* File default extension was sometimes .P instead of .O when saving in ZX80 mode.
* Bug fix to grey out the I/O area and Display Generation T-States count within the Debug window while free running.
* Added a feature to the Debug window to allow the user to specify the number of T-states that are expected to have elapsed between consecutive hits of a specified address, useful for verifying timing of flicker-free ZX80 programs.
* Included support for the ZX81 edition 1 ROM floating point hardware fix.
* Splash screen can be disabled with INI option ShowSplash=0
* Warn users when file/memory/snap load/save fails.
* Added 'Gather Windows' option to View menu, centres all open non-modal dialogs.

## Outstanding issues

* SuperMicro-FIDE-ZX81 hang-up (after selecting a move, the screen goes black. The program appears to get stuck in a loop.). The issue does not occur on No$zx81. Perhaps caused by a screen update issue or undocumented opcodes not being emulated (which are in use). Beginning to think this is ok but not sure.
* A Reset does not turn off AY sound if it was playing.
  * **CR - possibly already fixed as unable to reproduce. Is there a test case?**
* T-state count is sometimes incorrect, especially trying to time a video frame (expect 64170, get 63725). The frames counter is reset by the Animation Timer but should be reset upon an OUT ($FF),A.
* I increased the debug history window to 2000 entries. But on my old PC this makes the emulator run very slowly. Even at the original 1000 entries it was slow. Attempt to rewrite the code to improve performance.
* Lock ups can occur while debugging. This seems to happen after a lot of stepping through code, maybe if the Skip INT/NMI boxes are ticked. The emulator gets into a state where it does not respond to the Run button and only by closing the debugger window will the emulator carry on.
* When the emulator starts it shows the screen at 200% and then reverts back to 100% (assuming this was the last saved setting). If the emulator straddles the right side of the screen then it can leave artefacts on the screen.
* The implementation of SPECTRA and Chroma force the display mode such that brightness, contrast and colour cannot be adjusted. In theory this should be allowed but I didn’t fully understand the display drawing mechanism and so went for the simple option of ignoring these options.
* Closing while loading sometimes causes an exception.
* Prevent generation of IF1 output file when configured as non-Spectrum computer.
* If 'Protect ROM from writes' is unchecked, auto-loading of a ZX80 program will crash the ZX80.
* If Hardware settings are changed, i.e. machine type, then another tab switched to and changes made then a reset to the new machine does not occur.

## Feature requests

* Set default placement positions of all dialog windows.
* Auto change to ZX80/81 when auto loading .O/.P files
* When running ZX80, force save to default from .O to .P and vice versa
* When displaying the disassembled code would be nice to **see the source line** also. This can be surrogated at least loading the lst file and displaying the string on the right of the address for each address. For complex routines this is really useful! An optional addition would be to highlight in some way when a jump is executed (and flow then go to another address) maybe drawing a little line bettween the previous and actual instruction.
* **Step over recursive routines**. In this moment it works setting a break on the next instruction, but for a recursive routine this means it will stop not at the (top) level you wanted but at the first exit of the innermost call. As you can imagine if the recursive routine explore a big tree as in my case you cannot manage this manually...
