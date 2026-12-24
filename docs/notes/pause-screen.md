# The pause screen's backdrop (`ElimBG_*`, `0x80024524`-`0x80024C48`)

Pausing stops the game's drawing and shows its last picture in sepia under the menu. The state is the halfword at
`gp+0xCA`; `MainFrame_RenderFrame` calls `ElimBG_HandleState` at `0x800361F4` every frame.

| state | set by | what `ElimBG_HandleState` does |
|---|---|---|
| 0 | | nothing |
| 1 | `ElimBG_Activate`, which keeps the render flags (gGT+0x256C) and the HUD flags (+0x1D31) | cuts the flags down to what the menu needs, calls `ElimBG_SaveScreenshot_Full`, hides the instances, goes to 2 and draws |
| 2 | | draws the backdrop |
| 3 | `ElimBG_Deactivate`, which puts the flags back | loads the texture pages back from the ends of the two primitive buffers, puts the instances back, goes to 0 |

`ElimBG_SaveScreenshot_Full` first stores the VRAM it is about to overwrite, then reads back buffer gGT+0xC (rows
`index * 0x128`, 512x216) in rows of 8. `ElimBG_SaveScreenshot_Chunk` packs four pixels into a halfword, each pixel's
green channel halved: a 4-bit index. The rows are loaded at (512, 0), 128 halfwords wide, and a 16-entry sepia CLUT
from `0x80082488` at (512, 255).

The backdrop is 4 by 14 `POLY_FT4` tiles of 128x16 at 4 bits, one texel a pixel. The right edge of every second
column would be texel 256, which a byte cannot hold, so it is written 255. The last row of tiles ends at row 224, past
the 216 rows read and drawn. The capture, the load and the first draw happen in the same frame.
