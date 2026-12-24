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
