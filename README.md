Brave Blade PC (static recompilation of the arcade game's MIPS code to native x86-64)

ROMS REQUIRED - none are included.
  You need your own MAME ROM sets:
    brvblade.zip   Brave Blade (World)
    coh1002m.zip   Tecmo TPS BIOS
  Put them in the "roms" folder (or beside BraveBladePC.exe, or set rompath= in controls.ini,
  e.g. rompath=C:\MAME\roms). Stored or compressed zips both work; files are found by CRC.
  At startup the program runs the arcade board's own BIOS boot on your ROMs: the BIOS checks the
  board's security chips and decrypts the game program from the flash ROMs, as on the real hardware.
  If something is missing or doesn't match, a message lists exactly which file.

Saves: settings and high scores (the board's EEPROM) are kept in the "save" folder.

Controls (edit controls.ini, created on first run)
  Move: arrows or WASD        Buttons: Z X C  (or J K L)
  Coin: 5 or Tab   Start: 1 or Enter   P2: keypad 8/5/4/6, KP1-3, coin 6, start 2
  Service 9, Test menu F2
  F5 rotate  F11 or Alt+Enter or double-click = fullscreen/windowed (rotation is kept)  F6 smooth  F3 pause  F4 FPS  Esc quit
  Gamepads (XInput/Xbox, 2 players): first pad = P1, second pad = P2. D-pad or left stick move;
  A or X = button 1, B or LT = button 2, RB = button 3, Y or Start = start, Back = coin.
  Remap with the pad_ lines in controls.ini (delete controls.ini to recreate it with new options).
  Opposite directions pressed together are cancelled, as on a real joystick.

Rotation: default 270 (upright tate view). Change with F5 or rotation= in controls.ini.
Speed: locked to the arcade board's refresh, 59.826 Hz.
Sound: music = 68000 + YMF271 sound board; sound effects = the main board's PlayStation SPU. M = mute.

Changes in this build (v4)
  - ROMs are no longer included: the game loads them from your brvblade.zip and coh1002m.zip.
  - Sound effects added: they play on the main board's SPU, which earlier builds did not emulate.
  - One gamepad no longer controls both players.

Known differences: loading screens ("PLEASE WAIT") are shorter than on the real board.
SPU sample interpolation uses a cubic filter rather than the chip's exact one (very slightly different
treble). Some rendering details (e.g. semi-transparency edge cases) may differ from the arcade.
Not run on real Windows by me - built with mingw-w64; tested with the same code built for Linux.
Private build from your own dumps - do not redistribute (see the note on the program code).
