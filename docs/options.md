# Options and the pause menu

Names in parentheses are ctr-native's.

## The option values

| address | value | at boot (`howl_InitGlobals`) |
|---|---|---|
| `g_VolumeFX` | effects volume, 0 to 255 | 215 |
| `g_VolumeMusic` | music volume, 0 to 255 | 175 |
| `g_VolumeVoice` | voice volume, 0 to 255 | 255 |
| `g_Stereo` | 1 stereo, 0 mono | 1 |

`howl_VolumeSet(channel, volume)` (0 effects, 1 music, 2 voice) stores a volume and refreshes the channels that play;
`howl_ModeSet(stereo)` only stores. Vibration is one bit per player in `gameMode1`, `0x100` to `0x800`, set for off.

In `GameSave` the options stand at `+0x1494`: three halfwords of volume in that order, the four wheel calibrations of 6
bytes, the vibration bits at `+0x14B4`, and stereo at `+0x14B8`. `RaceConfig_LoadGameOptions` applies them once a run,
when the first save file has been read (`g_OptionsLoaded`); `RaceConfig_SaveGameOptions` takes the live values with
every save.

## Who else moves the volumes

Each keeps the old values and puts them back:

- a level load fades the effects out: `Cutscene_VolumeBackup` to `Cutscene_VolumeRestore`, `g_StoredVolumeActive` set;
- the mask's hints lower the music and effects while `g_MaskHintState` is not 0;
- a scene script on the podium or before a boss (overlay 233, opcode `0x30`) sets all three and `CS_CONTROLS_AUDIO`,
  which stays set until the next scene begins.

## The pause menu

`MainFreeze_IfPressStart` shows the menu `MainFreeze_GetMenuPtr` picks for the mode; every one of them runs
`MainFreeze_MenuPtrDefault`, which picks by the taken row's string id. `0xE` is OPTIONS: it makes `g_MenuOptions` the
desired menu. A taken row is ignored while the tracker's byte `+0x1D38` counts down after pausing.

`MainFreeze_MenuPtrOptions` runs and draws the options: three sliders, MODE, a vibration row per pad, EXIT. While the
cursor is on a slider, `OptionsMenu_TestSound(row, 1)` plays that channel's sample each frame; `(0, 0)` ends it. A pad
that says it is a NeGcon or a JogCon gets a CONFIGURE ANALOG row, the only way to the wheel calibration. The main menu
has no OPTIONS row.

`MM_MenuProc_Main` counts the tracker's word `+0x1EDC` down from 900 frames to the demo while no button is held.

## Where a menu's rows are

Most menus are a `RectMenu` (the pause menus, the main menu and its boxes), run by `RECTMENU_ProcessInput(menu)` and drawn
by `RECTMENU_DrawSelf(menu, x, y, width)` in the game's 512 x 216 screen. The one that is up is `g_ActiveMenu` `0x8008D908`.

| offset | halfwords unless said |
|---|---|
| `+0x0` | title's string id, -1 for none |
| `+0x2`, `+0x4` | x, y; the draw copies them to `+0x16`, `+0x18` |
| `+0x8` | word of flags: 1 centred on x, 2 centred on y, 4 no input and title and bar hidden (a box behind its child), 0x10 has a child menu, 0x40 only the chosen row is drawn, 0x80 small font |
| `+0xC` | word: the rows, 6 bytes each: string id (0x8000 set: locked), then the rows up, down, left and right lead to |
| `+0x10` | word: the procedure a taken row calls |
| `+0x1A` | the chosen row: the cursor |
| `+0x20`, `+0x22` | width, height, written by each draw |
| `+0x24` | word: the child menu |

The chosen row's bar is `x + (centred ? -width / 2 : 0)` wide `width`. Row `n` starts at
`y + (centred ? -height / 2 : 0) + n * step`, after the title's line and 6 more when there is a title. `step` is the big font's
line `0x8008236A` + 3, or the small font's `0x8008236C`. A child is drawn relative to its parent.

Track, character and save selection, name entry and the options screen draw themselves and keep a cursor of their own.
