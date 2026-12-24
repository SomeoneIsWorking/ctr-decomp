# Saves

Names in parentheses are ctr-native's. The card file `BASCUS-94426-SLOTS` holds one save file; each ghost is a file of
its own, two blocks (`BASCUS-94426G...`).

## The save file (`MemcardProfile`, `0x1600` bytes, in memory at `[g_MemcardBuffer]`)

| offset | field |
|---|---|
| `0x0` | version word `0x1600FFEE` |
| `0x4` | four adventures, `0x50` bytes each |
| `0x144` | the game's progress and options (`GameSave`, `0x14BC` bytes; live at `g_GameSave`) |

An adventure (`AdvProgress`; the one being played is `g_AdvProgress`):

| offset | field |
|---|---|
| `0x0` | six words of rewards: words 0 to 2 and word 3 below bit 22 are trophies, relics, tokens, keys, gems and Oxide; the rest are hints heard |
| `0x18` | the player's name, 17 bytes |
| `0x2A` | character, -1 for an empty place |
| `0x2E` | the hub it was saved in, a level id |
| `0x30` | races lost per track, cup and boss |
| `0x4D` | three bytes no code reads; they are copied with the rest |

`GameSave`: unlock words at `+4`, 18 tracks of `0x124` bytes from `+0xC` (12 score entries, then the ghosts beaten at
`+0x120`), options at `+0x1494`
(`docs/options.md`).

## The lists (`SelectProfile`)

`SelectProfile_ToggleMode(mode)` opens a list: the low nibble is the action (0 load, 1 save, 2 delete, `g_MemcardAction`),
the high one the screen (`0x00` new adventure, `0x10` load from the main menu, `0x20` the hub's screen, `0x30` ghosts,
`0x40` a save with no list). `SelectProfile_AllProfiles_MenuProc` runs and draws it, `RefreshCard_Entry` moves the card in
between; `g_McScreenText` is the message between them and indexes `g_MessageScreens` (string id in the low half, `0xFFFF`
none; high half set for a block of nine lines).

`g_SelectProfileState`, halfwords: `+0` screen, `+2` busy, `+4` leaving, `+6` loaded, `+8` the overwrite question, `+0xC`
the frames SAVE COMPLETED still shows.

## The main menu (overlay 230)

`MM_MenuProc_Main` picks what a row does by its string id. A row is 6 bytes: string id, then the rows up, down, left and
right lead to. `MM_Title_MenuUpdate` moves the title out and then opens `g_DesiredMenuIndex` (0 new adventure, 1 load,
2 characters, 3 high scores, 4 demo, 5 scrapbook).
