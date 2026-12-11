# Art direction

_Being defined (2026-12-08). Rules marked "proposed" are waiting for visual references to be validated._

## Decided
- **No texture pack**: a style close to vanilla, which fits in everywhere, next to the base game as well as other mods.
- **Positive reference: Create**, which "fits perfectly" next to vanilla.
- **Negative reference: mods with flashy colours and shapes that don't respect the game's cubic look** (many RLCraft mods, for instance).
- Lyphmeno's partner helps with design: reference board, signature motif.

## Technical rules (proposed)
- **16×16**, like vanilla. Create is 16×16 too: resolution is not what makes an item look "cheap", the use of the pixels is.
- **Uniform pixel density**: 1 pixel = 1/16 of a block, 3D models included. No stretched cubes, no small parts at a finer resolution. That is what respects the "cubic" look.
- **Materials taken from vanilla**: start from the hues of the game's materials (copper, deepslate, amethyst…) so an item fits in effortlessly. Slightly desaturated colours; a single colour accent per item.
- **Shading**: 4 to 5 shades per material, from very dark to very light. Cooler shadows, warmer highlights (hue shifting), rather than the same hue darkened. Light coming from the top left.
- **Outlines** in a dark shade of the material, not black. Grouped flat areas rather than noisy pixels.
- **Validation in context**: every texture shown at real size, in the inventory and placed, next to vanilla items and other Lyph mods. An item that looks good alone can clash in an inventory.

## Sounds (decided, 2026-12-11)
Lyphmeno's decision: a Lyph mod is **as immersive as the base game**. What you do can be heard, and others hear it as in vanilla.
- **Heard by everyone**: an action that makes a sound in vanilla makes one with us, and the players around hear it. The server plays the sound for the others; the acting player hears it immediately on their side, without waiting for the server (`Level#playSound` with that player as the excluded entity). A client-only sound is reserved for the interface (a button click, for example).
- **Game sounds first**: reuse a close vanilla sound (spyglass, bundle, chest, armour…). It already fits the style, is subtitled in every language, and resource packs change it everywhere.
- **A new sound only if nothing fits**: declared in `sounds.json`, with a subtitle (en_us and fr_fr) and the right volume category (`SoundSource`: players, blocks, ambient…). Ogg Vorbis format, mono for a sound placed in the world.
- **Licence**: free sounds only, preferably **CC0** (no obligations); CC-BY accepted if the author is credited. Every sound added is recorded in the repository's `docs/CREDITS.md`: file, source, author, licence. Never a sound taken from another game or another mod. Safe sources: Freesound ("Creative Commons 0" filter), Kenney (CC0 audio packs), OpenGameArt (CC0 filter).
- **Choose by ear**: the agent proposes vanilla sounds or candidates with their link, Lyphmeno listens and chooses.

## What the agent can and cannot do
- An agent draws through code and checks the result with screenshots: it is reliable for palette, silhouette, consistency and declining a style. It is average at fine hand shading.
- Realistic workflow: the agent produces a consistent base; Lyphmeno (or a human) touches up the details in Blockbench or Aseprite, or describes precisely what is wrong.
- Example of what we want to avoid: the Rift Binder item (LyphPortals), judged "cheap" for lack of shading, texture and contrast.

## Coming
- `refs/`: a board of 5 to 10 references, **one sentence per image** on what we like.
- Mood words, and counter-words (what we don't want).
- A signature motif shared by Lyph mods.
- The brand palette (`.gpl` or `.hex` file).
