## Declaring Palette and Sprite assets

### Macro `ASSETS`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*string* filename
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* size
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* tag
<br>
<br>
**Example (paralyze.png):**

![Alt text](https://i.imgur.com/ceub9dG.png "paralyze.png")

`ASSETS(paralyze, s32x32 * 3, 403);`
<br>
<br>
**Example parameter explanation:**
* Filename: paralyze \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; No remarks, this is simply the name of the file without it's extension.

* Size: s32x32 * 3 \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Notice, that paralyze.png is 32x32 pixels, and 3 frames.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; We use a lowercase `s` prefix followed by the size of a single frame in pixels.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Then since there are 3 frames, you simply multiply it by 3, getting `s32x32 * 3`.

* Tag: 403\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This is a unique number. For each sprite to have it's own unique palette and tiles, the system requires you to\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; assign the sprite's assets a tag. You can think of it as assigning the sprite a unique ID.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; If no other sprite uses that tag ID, then the system will not overlap the palettes and tiles with other sprites.
<br>
<br>

## Creating an OAM

All OAMs start with the macro: `MAKE_OAM(filename)` and end with `END_OAM()`.
All macros inbetween these two are configuration specific for that OAM. The possible configuration macros are:

<details><summary>OAM_PRIORITY</summary>
<p>

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* priority

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`OAM_PRIORITY(2)`

The passed priority is a number between 0 to 3. Ordered in reverse so 0 being the highest, and 3 being the lowest priority. Lower priority sprites will appear below higher priority sprites. 

</p>
</details>
<details><summary>OAM_AFFINE</summary>
<p>

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Args*

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`OAM_AFFINE()`

Use this macro if the OAM is an affine OAM. Affine OAMs are OAMs which are applied tranformations such as rotation, scaling and sheering.

</p>
</details>
<details><summary>OAM_HFLIP</summary>
<p>

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Args*

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`OAM_HFLIP()`

Use this macro if your sprite needs to be flipped horizontally.

</p>
</details>
<details><summary>OAM_VFLIP</summary>
<p>

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Args*

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`OAM_VFLIP()`

Use this macro if your sprite needs to be flipped vertically.

</p>
</details>
<details><summary>OAM_SHAPE</summary>
<p>

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*define* shape 

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`OAM_SHAPE(SQUARE)`

Possible shapes are:
1.  `SQUARE` if the OAM is a square (i.e 32x32 pixels is a `SQUARE`).
2.  `WIDE` if the OAM is wider than it is tall (i.e 32x16 pixels is `WIDE`).
3. `TALL` if the OAM is taller than it is wide (i.e 16x32 pixels is `TALL`)

</p>
</details>
<details><summary>OAM_SIZE</summary>
<p>

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*define* size

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`OAM_SIZE(s32x32)`

For the size define, any valid size works, simple do `oLengthxWidth` where Length and Width are in pixels. Remember the lowercase `o` prefix.

</p>
</details>
<br>

**Complete Example:**
```c
MAKE_OAM(burn)
    OAM_AFFINE()
    OAM_SHAPE(TALL)
    OAM_SIZE(o16x32)
    OAM_PRIORITY(1)
END_OAM()
```
<br>
<br>

## Frame animation

Frame animations are when an image has multiple frames, and you change between these frames to create an animation. Frame animations should be used when you're sprite needs to change, and the change is not a simple rotation or scaling effect.
All Frame Animations start with the macro: `BEGIN_FRAME_ANIM(filename)` and end with `END_ANIM()`.
All macros inbetween these two are for showing a specific frame or for jumping to a specific index in the animation.
The possible macros are:
<details><summary>SHOW_FRAME</summary>
<p>

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* frame number
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*define* size
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*define* flips
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* duration

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`SHOW_FRAME(1, s32x32, 20)`

The Frame number refers to which frame to show. The first LxW pixels defined in the size is the first frame, and consequent frames are below it.
For the size define, any valid size works, simple do `sLengthxWidth` where Length and Width are in pixels.
Flips are whether or not to flip the sprite's frame horizontally, vertically or both. Use `HFLIP`, `VFLIP` for one of the two, and use `HVFLIP` for both horizontal and vertical flip. Using `NOFLIP` if there is no flipping to take place.
The duration is the amount of frames for the current frame to play, 63 max. If the animation ends after this `SHOW_FRAME` command, then it will stop at the given frame.
</p>
</details>
<details><summary>JUMP_FRAME</summary>
<p>

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* script index

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`JUMP_FRAME(1)`

The script index refers which `SHOW_FRAME` command to jump to, the first `SHOW_FRAME` would be 0, and the next would be 1. Ect. You must ensure that a valid index is chosen. 
</p>
</details>
<details><summary>LOOP_FRAME</summary>
<p>

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* times to loop animation

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`LOOP_FRAME(1)`

Loops the commands that come before it the given number of times. 
</p>
</details>
<details><summary>END_ANIM</summary>
<p>

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*no args*

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`END_ANIM()`

Ends the current Frame Animation
</p>
</details>
<br>

**Complete Example:**
```c
BEGIN_FRAME_ANIM(confusedFrames)
    SHOW_FRAME(0, s16x16, NOFLIP, 20)
    SHOW_FRAME(1, s16x16, NOFLIP, 20)
    SHOW_FRAME(2, s16x16, NOFLIP, 20)
    JUMP_FRAME(0)
END_ANIM()
```
<br>
<br>

## Affine Animations

Affine Sprites are sprite which can undergo an affine transformation. Non-technically, an affine transformation can be categorized as Rotation, Scaling and Sheering. We mostly do rotation and scaling, sheering requiring understanding of a transformation matrix to handle.
As with the Frame and OAM commands, all Affine animations start with `BEGIN_AFFINE_ANIM(filename)` and end with `END_AFFINE()`. All macros inbetween these two are for applying a transformation to the sprite or for jumping to a specific index in the animation.
The possible macros are:
<details><summary>PLAY_AFFINE</summary>
<p>

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* X scale
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* Y scale
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* rotation angle
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* duration(*)

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`PLAY_AFFINE(-20, 40, -30, 5)`

Most of these are self explanitory. X scale and Y scale are how much to stretch or shrink a sprite on the X and Y axis respectively (negative means shrink, positive means stretch).
The duration is the time it takes in frames. There is an important implication however, being that the Affine command will still happen throughout the duration. So this command will apply each of the scaling and rotation effects 5 times, once per frame.
</p>
</details>
<details><summary>LOOP_AFFINE</summary>
<p>

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* times to loop animation

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`LOOP_AFFINE(1)`

Loops the commands that come before it the given number of times. 
</p>
</details>
<details><summary>JUMP_AFFINE</summary>
<p>

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* script index

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`JUMP_AFFINE(1)`

The script index refers which `PLAY_AFFINE` command to jump to, the first `PLAY_AFFINE` would be 0, and the next would be 1. Ect. You must ensure that a valid index is chosen. 
</p>
</details>
<br>

**Complete Example:**
```c
BEGIN_AFFINE_ANIM(bigfistShrinkSlowly)
    PLAY_AFFINE(0, 0, 0, 8)
    PLAY_AFFINE(-10, -10, 0, 10)
    PLAY_AFFINE(0, 0, 0, 28) // this acts like "wait 28 frames" 
END_AFFINE()
```
<br>
<br>
