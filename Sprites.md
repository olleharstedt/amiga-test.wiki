## OCS/ECS

On the 16-bit variants of the chipset all sprites are 16 pixels wide at all times.  They can be as tall as 511 non-interlaced pixels.  They are low resolution in all low and high resolution screens and high resolution in the super high resolution screenmode on ECS.

TODO: Example in C and ASM to show a single sprite. (Possibly also in Blitz and AMOS.)

## AGA

AGA sprites are always set at the same horizontal resolution of the fetch rate of the chipset.  When using the fast-page 32-bit fetch rate, the sprites are all 64 pixels across.  When the fetch rate is 32-bit the sprites are all 32 pixels across.  The 16-bit fetch rate should not be used unless backward compatibility to OCS/ECS is needed.

The resolutions of the sprites on AGA are programmable to one of four modes.  Compatibility mode is the same as ECS, low resolution is always low resolution even when the screenmode is in super high resolution.  High resolution is always high resolution pixels and super high resolution is always super high resolution pixels.

TODO: SAGA

TODO: How to show a sprite in asm

TODO: How to show a sprite in C

## Amiga Sprite Channel vertical re-use

To multiplex sprite images vertically, one merely puts another sprite header after the previous sprite's image data.  The channel is terminated by a dummy header consisting of 2 bitplanes worth of zeroes.
  
TODO: Amiga Sprite Re-usage using Copper. => Spriteplayfield

TODO: Collision detection

## Compatibility issues between AmigaOS 1.3 - 3.9, AmigaOS 4

AmigaOS 4.x enforces system-friendliness with an MMU forbidding access to the chipset registers using any other means.  AmigaOne computers lack an Amiga-compatible chipsets and therefore are bound to their graphics card drivers.  I do not recommend using Amiga chipsets nor sprites in AmigaOS 4 nor MorphOS under PowerPC.

## Common use-cases of sprites in classic Amiga games
### (using for background, hero sprite, bullets, etc etc)

Due to the palette limitations of sprites, they are seldom used for large characters so BOBs are generally preferred for large objects with full palette requirements.

On OCS/ECS, sprites are typically used for bullets, mouse pointers, or small figures that fit into the 16 pixel width requirement.  Sprites can be stacked horizontally at a cost of the additional DMA requirements.

AGA sprites have the similar palette limitations to OCS/ECS but the sprite palette banks can be changed so that 3 color sprites are independently controllable regardless of odd or even sprite numbers.  15 color spirtes still require 2 sprite DMA channels per image but the cost isn't so painful due to the higher sprite widths.

SAGA sprites are upgraded from AGA in that the horizontal edge clipping can be disabled so that the same image is tiled the whole screen width and only the least significant bits of the position matter.  Another advantage of SAGA's sprites is that you can sacrifice half of the sprite width to get 15 color sprites without the need to stack two sprite DMAs and therefore you have a maximum of 8 sprites with 15 colors each with a maximum width of 32 pixels.

The most dramatic sprite effects are manual-mode sprites and horizontally multiplexed images to supplement the need for additional playfields.  Both of these techniques are best accomplished using the Copper coprocessor to change control registers mid-screen.

TODO: Discussion about how many sprites are possible to show at once under different circumstances, like vertical/horizontal overlapping, same or different sprite image, etc.

## Resources

Sprite tricks, collection of articles: https://codetapper.com/amiga/sprite-tricks/

[Amiga hardware manual, sprites](http://amigadev.elowar.com/read/ADCD_2.1/Hardware_Manual_guide/node00AE.html)