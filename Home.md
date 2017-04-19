EightyOne dev wiki

## WIP V1.3

* files saved using ZXpand emulation are written with read-only flag set
* disallow edits while the debugger is running and refresh edits as they happen
* The scroll bar shown in the history window is too far over and so only partial visible.
* Memory edits not allowed while the debugger is in free running mode.
* Memory dialog refreshes after an edit.
* Fixed the ZXpand / read only file problem.
* Changed how ZXpand ROM overlay works, which fixing a few problems with demos.
* Changed the ZXpand banner text so that people don't assume it's the same as the hardware version.
* Enhanced T81 format to tolerate new block types, specifically the <metadata> block introduced by 81-libretro emulator.
* Inclusion of edition 1 ZX81 ROM.
* Flash Load bug preventing some programs from loading, e.g. Software Farm's Bouncing Bert.


## Outstanding issues

* Set default placement positions of all dialog windows.
* Menu option to force all dialogs to return to their default locations, or maybe make each check and if necessary position itself so that it appears on the available monitors. For example, if using a docked laptop connected to large monitors and dialogs are placed at the extremes, then undocking and reverting to the laptop's built in screen can result in the dialogs be located off-screen. If so then there is no way to drag them back so that they are visible (apart from hacking the configuration .ini file).
* SuperMicro-FIDE-ZX81 hang-up (after selecting a move, the screen goes black. The program appears to get stuck in a loop.). The issue does not occur on No$zx81. Perhaps caused by a screen update issue or undocumented opcodes not being emulated (which are in use). Beginning to think this is ok but not sure.
* A Reset does not turn off AY sound if it was playing.
* T-state count is sometimes incorrect, especially trying to time a video frame (expect 64170, get 63725). The frames counter is reset by the Animation Timer but should be reset upon an OUT ($FF),A.
* I increased the debug history window to 2000 entries. But on my old PC this makes the emulator run very slowly. Even at the original 1000 entries it was slow. Attempt to rewrite the code to improve performance.
* Lock ups can occur while debugging. This seems to happen after a lot of stepping through code, maybe if the Skip INT/NMI boxes are ticked. The emulator gets into a state where it does not respond to the Run button and only by closing the debugger window will the emulator carry on.
* When the emulator starts it shows the screen at 200% and then reverts back to 100% (assuming this was the last saved setting). If the emulator straddles the right side of the screen then it can leave artefacts on the screen.
* The implementation of SPECTRA and Chroma force the display mode such that brightness, contrast and colour cannot be adjusted. In theory this should be allowed but I didn’t fully understand the display drawing mechanism and so went for the simple option of ignoring these options.
* jonesypeter on SinclairZXWorld reported that he could not save to the desktop when running on Windows 8. I try to repeat this and it worked ok for me. It appears to be some kind of permission issue as he could save to other folders. It would be good if the emulator did not hang if it could not save but instead warned the user.
* Allow disabling of the splash screen (the code already supports it so the UI just needs enhancing to expose the feature).
* Closing while loading sometimes causes an exception.
* "Sometimes when you load a ROM the keyboard changes even though I have chosen ZX81 (I consider this a bug)." http://compgroups.net/comp.sys.sinclair/8kb-roms-for-zx81/1228997#sthash.I5aTrNys.dpuf
* Auto change to ZX80/81 when auto loading .O/.P files
* When running ZX80, force save to default from .O to .P and vice versa
* Prevent generation of IF1 output file when configured as non-Spectrum computer.
* If 'Protect ROM from writes' is unchecked, auto-loading of a ZX80 program will crash the ZX80.
* If Hardware settings are changed, i.e. machine type, then another tab switched to and changes made then a reset to the new machine does not occur.
* When displaying the disassembled code would be nice to **see the source line** also. This can be surrogated at least loading the lst file and displaying the string on the right of the address for each address. For complex routines this is really useful! An optional addition would be to highlight in some way when a jump is executed (and flow then go to another address) maybe drawing a little line bettween the previous and actual instruction.
* **Step over recursive routines**. In this moment it works setting a break on the next instruction, but for a recursive routine this means it will stop not at the (top) level you wanted but at the first exit of the innermost call. As you can imagine if the recursive routine explore a big tree as in my case you cannot manage this manually...
