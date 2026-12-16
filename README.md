# Flying House Datapack Maker

Turn a Minecraft Java Edition Structure Block export (`.nbt`) into a datapack.
The datapack's `/function` builds a command-block machine. Press its button,
and the house flies out of it block by block on falling-block arcs and builds
itself. Press it again, and the house flies back into the button and the ground
is put back the way it was.

Once the machine is placed you can remove the datapack: the machine is plain
command blocks and keeps working.

**Use it:** <https://lucasschappi.github.io/flying-house-maker/>

## How it works

1. Save your building with a Structure Block, with one marker block in it
   (e.g. a gold block in the middle of the floor).
2. In the page, upload the `.nbt`, pick the marker block, and enter three points:
   - **A**: where the command blocks go (the machine grows toward +X, +Y, +Z)
   - **B**: the marker block in your world; the house is placed around it
   - **C**: where the button goes; the blocks fly out of here
3. Download the zip, put it in `world/datapacks/`, run `/reload`, then
   `/function <name>:place`.

Command blocks must be enabled (`enable-command-block=true` in
`server.properties`), and A, B and C must be in loaded chunks.

## Details

- Made for Java Edition 26.4 (datapack format 129). Older versions use
  different structure and falling-block formats.
- Each block's launch speed is solved against the game's own falling-block
  physics (gravity 0.04, drag 0.98f per tick), so it arrives at its spot on
  the exact tick it is placed.
- Blocks are placed with `setblock ... strict`, so doors, torches, chests
  (with their contents) and signs (with their text) come out exactly as saved.
- The machine runs in short segments that redstone blocks switch on only
  while they're needed, so an idle machine costs almost nothing.

Everything runs in the browser. One HTML file, no build step, nothing uploaded.
