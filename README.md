# Flying House Datapack Maker

Turn a Minecraft Java Edition Structure Block export (`.nbt`) into a datapack.
The datapack's `/function` builds a small command-block machine. Press its
button, and the house flies out of it block by block on falling-block arcs and
builds itself. Press it again, and the house flies back into the button and the
ground is put back the way it was.

You can change the house in the world: when it flies away it remembers your
changes, and they fly back next time. `/function <name>:save` saves without
sending it away.

**Use it:** <https://lucasschappi.github.io/flying-house-maker/>

## How it works

1. Save your building with a Structure Block, with one marker block in it
   (e.g. a gold block in the middle of the floor).
2. In the page, upload the `.nbt`, pick the marker block, and enter three points:
   - **A**: where the machine goes (it grows toward +X, +Y, +Z)
   - **B**: the marker block in your world; the house is placed around it
   - **C**: where the button goes; the blocks fly out of here
3. Download the zip, put it in your world's `datapacks` folder, run `/reload`,
   then `/function <name>:place`.

The world needs cheats on, and A, B and C must be in loaded chunks (near you).

## Details

- Made for Java Edition 26.4 (datapack format 129). Older versions use
  different structure and falling-block formats.
- Next to the machine is a saved copy of the house. A block is placed by
  cloning its spot from that copy the moment its flying block arrives, so
  doors, chests (with their contents), signs (with their text) and everything
  else come out exactly as saved. When the house flies away, the machine first
  copies the house into the saved copy, which is how your changes are kept.
- Flying blocks are made by mob spawners fed from a list kept in world storage,
  so the machine needs no datapack to run and is only about 45 to 80 command
  blocks however big the house is.
- Each block's launch speed is solved against the game's own falling-block
  physics (gravity 0.04, drag 0.98f per tick), so it arrives at its spot on
  the exact tick it is placed.
- Minecraft has no command that reads a block's type, so the datapack works
  it out: it narrows the block down through a tree of block tags, then tests
  each of its properties. That is how changed blocks fly as the right block.
  Without the datapack the machine still keeps your changes, but changed
  blocks may fly as the old block or just appear at the end.

Everything runs in the browser. One HTML file, no build step, nothing uploaded.
