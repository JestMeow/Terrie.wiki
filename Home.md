Skip to bottom if you're lazy to read all these.

# Description
Terrie is a script for Minecraft: Bedrock Edition for generating infinite terrain using 2 dimensional Perlin noise. This addon is only for fun and should not be taken seriously as it has a few major flaws.

# Introduction
Terrie is a script for procedurally generated terrain using 2 dimensional Perlin noise. However, this addon has a few problems to take into account when using. Because of this, I don't recommend copying the code of this script as there are probably better ways to do it.
The problems that this script has is that it's slow, a bit laggy, and requires a decent amount of memory to run.

With that being said, I recommend using a strong device when using this addon.

# Features
## Chunk Size
The chunk size of Terrie is 8x8 blocks. This is because the usual 16x16 requires a lot of work to load and smaller chunks like 4x4 won't have enough time to generate.
Chunk size are multiples of 16 so that it aligns nicely with vanilla chunks so that the chunks will load nicely with minimal defect.

# How to Use
## Applying the Addon to the World
Make sure that Beta's APIs is turned on on the experiments.

## Commands
This addon comes with a few commands to configure the generation.
The command prefix for this addon is "."
Example of a command in chat.
```
.help
```
### help
Gives a list of commands to the player.
### seed
Sets the seed of the generator.
Usage:
```
.seed <number>
```
### gen
Starts the generation. Make sure you have set the seed before running this command.

# Actually Running this Script (for lazy readers)
1. write in chat,
```
.seed <any number>
```
2. write in chat,
```
.gen
```
3. Enjoy~