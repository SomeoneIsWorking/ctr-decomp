# Level loads: the request, the ten stages and what each one waits on

Names are in `config/symbols/scus_944.26.txt`. Fields are display fields (60 per second); measured on the USA disc with
the port's instant CD (`CdRead` completes at once, its libcd callback is owed until the loader returns).

## The path every state-3 level load takes

1. `MainRaceTrack_RequestLoad(level)` `0x8003CFC0`: HUD off, `RaceFlag_BeginTransition(1)` if the flag is fully off
   screen, `Loading.stage` (`0x8008D45C`) = -4 (`LOAD_REQUESTED`), level into `Loading.Lev_ID_To_Load`.
2. Main-loop state 3, stage -4: waits for `RaceFlag_IsFullyOnScreen` (the flag slides in, `position -= position/8`
   per step, 54 fields from 5000 to 0), then applies the queued mode bits and calls `MainRaceTrack_StartLoad`
   `0x8003CF7C` -> `LOAD_LevelFile` `0x80034874` (stage = 0).
3. `LOAD_TenStages` `0x80033610`, one call per main-loop iteration (one displayed field or two), each preceded by the
   loop top's `LOAD_NextQueuedFile` `0x80032DC0` (one queued file per iteration) and `CDSYS_XAPauseAtEnd`.
4. Stage 9 returns -2; state 3 sets `mainGameState` 1 (menu and scrapbook levels first wait for `MainLoadVLC`'s
   table); state 1 puts the flag on (main menu level) or starts its slide off (`RaceFlag_BeginTransition(2)`, 41
   fields, under the race intro and the traffic lights).

## Waits inside the ten stages

| where | waits on | kind |
|---|---|---|
| stage -4 | the flag covering the screen | presentation only (54 fields) |
| top of `LOAD_TenStages` | `sdata->load_inProgress` (set by queued loads, cleared by their callbacks) | the queue pump: one file per loop iteration, the next only after the previous callback (`queueReady`), and `XA_State == 0` |
| `LOAD_NextQueuedFile`, VRAM file | `frameTimer_VsyncCallback - frameFinishedVRAM >= 3` after `LoadImage` | three VBlank callbacks, written for the PSX GPU's DMA |
| stage 1 | `XA_State != XA_FADING` after `CDSYS_XAPauseRequest` | the music's own fade out (22 fields when leaving level 0x06 for 0x0A, none in the other measured loads) |
| stage 6 | `Music_AsyncParseBanks` 0x8002DE48 returning 1 | per HOWL bank: `Bank_AssignSpuAddrs` stages 0..3 (`LOAD_HowlSectorChainStart` read, `LOAD_HowlSectorChainEnd` poll, SPU transfer), one stage per iteration; 12-13 iterations for a one-player race |
| stage 9 | `XA_State == XA_STARTING` | the level's XA music starting |
| `LOAD_Hub_SwapNow` `0x80033108` | `while (level2 == 0) { LOAD_NextQueuedFile(); VSync(0); }` | hub streaming stall (adventure only), see below |

## Measured loads

| load | retail | stages run inside one field |
|---|---|---|
| main menu from the crate (level 0x27, `CrateLogoSkip`) | 31 fields from request to running | 2 |
| character select to race (level 0x03) | 33 | 2 |
| race to race, `warp 6` / `warp 10` (levels 0x06, 0x0A) | 83 (54 flag in, 29 stages) | 1 |

| race to main menu through the pause menu (level 0x27) | 81 (54 flag in, 27 stages) | 1 |
| adventure: race to hub 0x1A, hub 0x19 to track 0x06, track 0x06 to hub 0x1A | 85, 84, 85 | 1 each |

Evidence for these rows: `psx-crash-team-racing/scratch/load/results.txt`.

## The adventure hub stream

`LOAD_Hub_Main` `0x80033318` runs once per frame (from `MainFrame_ResetDB` `0x80034BBC`) while `Loading.stage`
(`0x8008D0F8`) is -1. Per driver it reads `Driver.stepFlagSet` (`+0xBC`): bits 4-5 name the hub link the driver stands in
(1..3) and call `LOAD_Hub_ReadFile` `0x80032FFC` with the connected hub (table at `0x80011180`, three per hub, rows
`0x19..0x1D`, `3 - activeMempackIndex` as the pack): it clears `gGT.level2` (`+0x164`) and queues the hub's VRAM, LEV and
PTR files. Bits 6-7 or `gGT.bool_AdvHub_NeedToSwapLEV` (`+0x2574`) call `LOAD_Hub_SwapNow`, which stalls on `level2`.
`level2` is 0 in a hub when no stream is queued and the neighbour's level pointer once its files are in.

The queue pump (`LOAD_NextQueuedFile`) only takes a file while the XA task word `0x8008D708` is 0, so an XA clip (the
hub's Aku Aku speech, about 2,300 fields on entry) holds the stream and any swap behind it. That wait is the voice's.
