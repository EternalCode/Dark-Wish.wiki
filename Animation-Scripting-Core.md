# Animation Scripting Commands
**Updated as of: 2/22/2019**

This page will describe the functionality of each available animation script command in Darkwish's battle engine animation core. Suggestions for names of commands are welcome, please create an issue. 

***

## Table of contents

<details><summary>Click to view</summary>
<p>

* [startscript](#012-startscript)
* [runtask](#049-runtask)
* [waittask](#054-waittask)
* [setvar](#004-setvar)
* [copyvar](#003-copyvar)
* [addvar](#005-addvar)
* [subvar](#006-subvar)
* [mulvar](#007-mulvar)
* [divvar](#008-divvar)
* [addvars](#047-addvars)
* [subvars](#048-subvars)
* [goto](#009-goto)
* [call](#038-call)
* [return](#039-return)
* [compare](#041-compare)
* [comparevars](#042-comparevars)
* [if1](#040-if1)
* [if2](#040-if2)
* [pauseframes](#013-pauseframes)
* [wait](#011-wait)
* [addpalbuffer](#025-addpalbuffer)
* [clearpalbuffer](#024-clearpalbuffer)
* [beginfade](#026-beginfade)
* [loadbg2](#028-loadbg2)
* [showbg](#029-showbg)
* [hidebg](#030-hidebg)
* [quakebg](#037-quakebg)
* [loadspritefull](#000-loadspritefull)
* [loadsprite](#052-loadsprite)
* [deletesprite](#001-deletesprite)
* [rendersprite](#002-rendersprite)
* [showsprite](#015-showsprite)
* [hidesprite](#016-hidesprite)
* [setspritepal](#017-setspritepal)
* [spritetobg](#018-spritetobg)
* [fadespritebg](#053-fadespritebg)
* [spritebgclear](#019-spritebgclear)
* [spriteblend](#020-spriteblend)
* [excludeblend](#021-excludeblend)
* [includeblend](#031-includeblend)
* [darken](#022-darken)
* [lighten](#023-lighten)
* [setframessprite](#051-setframessprite)
* [animatesprite](#014-animatesprite)
* [movesprite](#010-movesprite)
* [movewave](#027-movewave)
* [quakesprite](#050-quakesprite)
* [flashsprite](#032-flashsprite)
* [getattacker](#033-getattacker)
* [getdefender](#034-getdefender)
* [getattackercoords](#035-getattackercoords)
* [getdefendercoords](#036-getdefendercoords)
* [fastsetbattlers](#044-fastsetbattlers)
* [sideof](#043-sideof)
* [shakehpbox](#045-shakehpbox)

</p>
</details>

***
### 012 `startscript`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* script
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*boolean* localVarCopy

Given a pointer to an animation script, set the animation script for an available thread. The script will be executed on the available thread. LocalVarCopy is a boolean which determines if the thread should inherit the local variable values from the parent.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`startscript AnimationScript true`

[Back to table of contents](#table-of-contents)
***

### 049 `runtask`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* TaskPtr
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* Arg1
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* Arg2
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* Arg3
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* Arg4

Starts the given task and sets the private variables for the task with the given args. All args can be variables.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`runtask TaskMoveSinLeftAndRight poisonParticle 2 12 0`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`runtask TaskMoveSinLeftAndRight poisonParticle 0x9006 0x9008 0`

[Back to table of contents](#table-of-contents)
***

### 054 `waittask`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* TaskPtr

Given a task pointer, sets the current script thread in wait state until the task is no longer running.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`waittask TaskMoveSinLeftAndRight`

[Back to table of contents](#table-of-contents)
***

### 004 `setvar`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* value

Given a scripting variable ID and numeric value, set the variable to the value. Variables 0x800X series and lower may be used. These variables are the same as the overworld scripting variables.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`setvar 0x8003 2028`

[Back to table of contents](#table-of-contents)
***

### 003 `copyvar`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* destination variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* source variable

Given source and destination variable IDs, copies the value from the source variable into the destination variable.Variables 0x800X series and lower may be used. These variables are the same as the overworld scripting variables.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`copyvar 0x4000 0x900D`

[Back to table of contents](#table-of-contents)
***

### 005 `addvar`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* value

Given a variable ID and a numeric value, increments the variable's value by the given value. The sum is stored in the given variable. Variables 0x800X series and lower may be used. These variables are the same as the overworld scripting variables.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`addvar 0x8000 0x4`

[Back to table of contents](#table-of-contents)
***

### 006 `subvar`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* value

Given a variable ID and a numeric value, decrements the variable's value by the given value. The difference is stored in the given variable. Variables 0x800X series and lower may be used. These variables are the same as the overworld scripting variables.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`subvar 0x8000 0x12`

[Back to table of contents](#table-of-contents)
***

### 007 `mulvar`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* value

Given a variable ID and a numeric value, multiplies the variable's value by the given value. The product is stored in the given variable. Variables 0x800X series and lower may be used. These variables are the same as the overworld scripting variables.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`mulvar 0x8000 10`

[Back to table of contents](#table-of-contents)
***

### 008 `divvar`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* value

Given a variable ID and a numeric value, divides the variable's value by the given value. The quotient is stored in the given variable. Variables 0x800X series and lower may be used. These variables are the same as the overworld scripting variables.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`subvar 0x8000 0x12`

[Back to table of contents](#table-of-contents)
***

### 009 `goto`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*word* address

The script pointer is set to the given address. The script will continue from that address.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`subvar 0x8000 0x12`

[Back to table of contents](#table-of-contents)
***

### 047 `addvars`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* VarA
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* VarB

Add the value of variable B and variable A together. Put the sum in Variable A. 

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`addvars 0x8000 0x8001`

[Back to table of contents](#table-of-contents)
***

### 048 `subvars`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* VarA
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* VarB

Subtract the value of variable B from variable A. Put the difference in Variable A. 

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`addvars 0x8000 0x8001`

[Back to table of contents](#table-of-contents)
***

### 038 `call`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* address

Given a script pointer address, set the current thread pointer to that pointer. Saves the address of the current script pointer so that it can be returned to via the `return` command. 

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`call script`

[Back to table of contents](#table-of-contents)
***

### 039 `return`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Args*

Returns the the most recent set script pointer in the callstack.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`return`

[Back to table of contents](#table-of-contents)
***

### 041 `compare`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* value

Compares the variable's value to the given value and sets the script thread's comparison buffer to one of the following values:

> 0x00 = Variable is less than Value \
> 0x01 = Variable is equal to Value \
> 0x02 = Variable is greater than Value \
> 0x03 = Variable is less than or equal to Value

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`compare 0x900D 0x30`

[Back to table of contents](#table-of-contents)
***

### 042 `comparevars`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* varA
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* varB

Compares the variableA's value to the value of variableB, and sets the script thread's comparison buffer to one of the following values:

> 0x00 = VariableA is less than VariableB \
> 0x01 = VariableA is equal to VariableB \
> 0x02 = VariableA is greater than VariableB \
> 0x03 = VariableA is less than or equal to VariableB 

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`comparevars 0x900D 0x8000`

[Back to table of contents](#table-of-contents)
***

### 040 `if1`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* condition
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* filler
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*word* script

Checks the script's comparison buffer and compares it to the given condition. If they are equal, runs the [goto](#009-goto) command with a given script argument. Valid condition values include:

> 0x00 = VariableA is less than VariableB \
> 0x01 = VariableA is equal to VariableB \
> 0x02 = VariableA is greater than VariableB \
> 0x03 = VariableA is less than or equal to VariableB 

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`if1 0x1 goto animationOpponent`

[Back to table of contents](#table-of-contents)
***

### 040 `if2`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* condition
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* filler
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*word* script

Checks the script's comparison buffer and compares it to the given condition. If they are equal, runs the [call](#038-call) command with a given script argument. Valid condition values include:

> 0x00 = VariableA is less than VariableB \
> 0x01 = VariableA is equal to VariableB \
> 0x02 = VariableA is greater than VariableB \
> 0x03 = VariableA is less than or equal to VariableB 

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`if2 0x1 call animationOpponent`

[Back to table of contents](#table-of-contents)
***

### 013 `pauseframes`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* frames

Sets the current thread as waiting for a given amount of frames. Threads in wait state will not execute the next command until the wait state is reverted.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pauseframes 60`

[Back to table of contents](#table-of-contents)
***

### 011 `wait`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Arguments*

Sets the current thread as waiting. Threads in wait state will not execute the next command until the wait state is reverted. Another already executed command must be responsible of revoking the wait command.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`wait`

[Back to table of contents](#table-of-contents)
***

### 025 `addpalbuffer`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*boolean* boolBgs*

Inorder to fade screen elements, a buffer is populated which contains all the elements which require fading. Each script thread has it's own buffer. Given a variable containing a sprite Id, adds the palette of the sprite into the buffer. Additionally, takes a boolean argument which determines to fade BGs or not.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`addpalbuffer 0x900D true`

[Back to table of contents](#table-of-contents)
***

### 024 `clearpalbuffer`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Arguments*

Inorder to fade screen elements, a buffer is populated which contains all the elements which require fading. Clears the entire palette buffer for the current thread.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`clearpalbuffer`

[Back to table of contents](#table-of-contents)
***

### 026 `beginfade`
```assembly
.equ FADETO, 0
.equ FADEFROM, 1
```
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* transitions
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* color
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*define* direction
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*boolean* wait
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* amount

Fades all elements included in the palbuffer into a given color in a specified amount of transitions. If the direction given is `FADETO` then fades the palettes into that color. If the direction given is `FADEFROM`, then fades from the given color into the original color. The `wait` boolean determines if the script thread should enter waitstate until the palettes finish fading. You can adjust the magnitude of the fade by changing the amount.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`beginfade 8 0x1CF8 FADETO true 10`

[Back to table of contents](#table-of-contents)
***

### 028 `loadbg2`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* palsize
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* tileset
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* tilemap
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* palette

Load into BG2 the provided data. Palsize is the size of the palette in bytes.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`loadbg 32 bgTiles bgMap bgPal`

[Back to table of contents](#table-of-contents)
***

### 029 `showbg`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* bgid

Mark a given BGid for syncing and display.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`showbg 2`

[Back to table of contents](#table-of-contents)
***

### 030 `hidebg`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* bgid

Hide a given BGid. The BG's assets will still be in VRAM, the BG will just not be rendered.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`hidebg 2`

[Back to table of contents](#table-of-contents)
***

### 037 `quakebg`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* bgid
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* xQuake
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* yQuake
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* quakes
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* delay
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*boolean* wait

Shakes a given BG layer. xQuake is the amount of pixels to shake the BG in the X direction. yQuake is the amount of pixels to shake the BG in the Y direction. Each quake will pause the given delay amount of frames before the next quake. The amount of quakes total is given by the parameter quakes. The animation can be made to clear the wait state once it's complete if the wait boolean is set.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`quakebg 1 2 0 2 2 true`

[Back to table of contents](#table-of-contents)
***

### 000 `loadspritefull`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* graphics
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* palette
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* oam

Loads a sprite and marks it as invisible. The graphics and palette pointer must be to compressed data. Both the graphics and the palette will be full uncompressed and allocated in VRAM. The OAM pointer is to a raw OAM struct. Once the sprite is loaded it's ID is stored in variable `0x900D`, referred to as LASTRESULT.
The graphics pointer must be in this format:
```c
struct CompressedSpriteSheet {
    void* data;// LZ77 compressed pixel data
    u16 size;// Uncompressed size of pixel data
    u16 tag;
};
```
The Palette pointer must be in this format:
```c
struct SpritePalette {
    const void* data;
    u16 tag;
};
```

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`loadspritefull gfx pal oam`

[Back to table of contents](#table-of-contents)
***

### 052 `loadsprite`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* graphics
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* palette
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* oam

Loads a sprite and marks it as invisible. The graphics and palette pointer must be to compressed data. The palette and the graphics pointer will **NOT** be committed to memory. Only used to create a template. The OAM pointer is to a raw OAM struct. Once the sprite is loaded it's ID is stored in variable `0x900D`.
The graphics pointer must be in this format:
```c
struct CompressedSpriteSheet {
    void* data;// LZ77 compressed pixel data
    u16 size;// Uncompressed size of pixel data
    u16 tag;
};
```
The Palette pointer must be in this format:
```c
struct SpritePalette {
    const void* data;
    u16 tag;
};
```

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`loadsprite gfx pal oam`

[Back to table of contents](#table-of-contents)
***

### 001 `deletesprite`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable

The variable argument must contain the sprite ID of a sprite. Deletes a sprite with that ID frees all tiles/palettes/oam matrix data, ect. for the sprite.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`deletesprite 0x900D`

[Back to table of contents](#table-of-contents)
***

### 002 `rendersprite`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable id
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable x
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable y
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* rotscaling animation

The variable parameter contains the ID of the sprite to render. The X and Y parameters are both variables which contain signed values, the sprite will appear at the specified coordinates. The rotscale animation is an affine transformation struct pointer containing rotation and scaling script for the sprite to run. The rotscale animation will be assigned to the sprite and started on render.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`rendersprite 0x900D 50 100 nullrsf`

[Back to table of contents](#table-of-contents)
***

### 015 `showsprite`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable

Given a variable containing a loaded sprite ID, show the sprite.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`showsprite 0x900D`

[Back to table of contents](#table-of-contents)
***

### 016 `hidesprite`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable

Given a variable containing a loaded sprite ID, hide the sprite.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`hidesprite 0x900D`

[Back to table of contents](#table-of-contents)
***

### 017 `setspritepal`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* palette

Given a variable containing a loaded sprite ID, sets that sprite's palette to the given uncompressed palette. Note any sprites sharing the palette will also be changed to the new palette.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`setspritepal 0x900D palnew`

[Back to table of contents](#table-of-contents)
***

### 018 `spritetobg`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* width
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* height

Given a variable containing a loaded sprite ID, mirrors the sprite into BG1 and sets the sprite as invisible. The Width and Height parameters refer to the amount of 8x8 tiles comprise the sprite's width and height. For example, a 64x64 sprite the width and height are both 8.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`spritetobg 0x900D 8 8`

[Back to table of contents](#table-of-contents)
***

### 053 `fadespritebg`
```assembly
.equ FADETO, 0
.equ FADEFROM, 1
```
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* transitions
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* color
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*define* direction
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*boolean* wait

Fades ONLY the spritebg (BG1) into a given color in a specified amount of transitions. If the direction given is `FADETO` then fades the palettes into that color. If the direction given is `FADEFROM`, then fades from the given color into the original color. The `wait` boolean determines if the script thread should enter waitstate until the palettes finish fading. 

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`fadespritebg8 0x1CF8 FADETO true`

[Back to table of contents](#table-of-contents)
***

### 019 `spritebgclear`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable

Given a variable containing a loaded sprite ID, marks the sprite as not invisible. Also clears BG1's tilemap and tileset VRAM. Palram is unchanged.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`spritebgclear 0x900D`

[Back to table of contents](#table-of-contents)
***

### 020 `spriteblend`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* coefficientA
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* coefficientB

Marks all sprites not excluded for blending against BG1. CoefficientA and CoefficientB control how much of BG1 and a blending sprite will blend. A higher coefficientA means the background will appear more than the sprite, and vise versa for coefficientB.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`spriteblend 8 8`

[Back to table of contents](#table-of-contents)
***

### 021 `excludeblend`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable

Given a variable containing a loaded sprite ID, marks that sprite to be excluded from blending.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`excludeblend 0x900D`

[Back to table of contents](#table-of-contents)
***

### 031 `includeblend`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable

Given a variable containing a loaded sprite ID, marks that sprite to be included for blending. This command is meant to be used on a sprite which has been excluded previously, as it undoes the exclusion flag from the sprite.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`excludeblend 0x900D`

[Back to table of contents](#table-of-contents)
***

### 022 `darken`
```assembly
.equ INBG0, (1 << 0)
.equ INBG1, (1 << 1)
.equ INBG2, (1 << 2)
.equ INBG3, (1 << 3)
```

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* factor
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*define* incbgs

Given a factor, darkens every sprite non-blend excluded sprite by that factor. Higher factor means darker. Additionally, takes another argument containing a bitfield of the BGs to include for darkening.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`darken 0xC INBG0|INBG1|INBG3`

[Back to table of contents](#table-of-contents)
***

### 023 `lighten`
```assembly
.equ INBG0, (1 << 0)
.equ INBG1, (1 << 1)
.equ INBG2, (1 << 2)
.equ INBG3, (1 << 3)
```

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* factor
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*define* incbgs

Given a factor, lightens every sprite non-blend excluded sprite by that factor. Higher factor means lighter. Additionally, takes another argument containing a bitfield of the BGs to include for lightening.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`lighten 4 INBG0|INBG1|INBG3`

[Back to table of contents](#table-of-contents)
***

### 014 `animatesprite`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* rotscaling animation
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* index

Given a variable containing a loaded sprite ID, assigns it a rotation scaling animation script pointer. The rotscale animation is an affine transformation struct pointer containing rotation and scaling script for the sprite to run. The rotscale animation will be assigned to the sprite and started on render. Index will run a specific animation from a table of animation scripts.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`animatesprite 0x900D rotscaleanim 0`

[Back to table of contents](#table-of-contents)
***

### 051 `setframessprite`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* starting frame
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* frames animation

Given a variable containing a loaded sprite ID, assigns it a frames animation script pointer. The frame animation will start once this command is executed, starting on the given starting frame.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`setframessprite 0 paralyzeParticle paralyzeLoopPtr`

[Back to table of contents](#table-of-contents)
***

### 010 `movesprite`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* xOffset
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* yOffset
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* frames
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*boolean* boolwait

Given a variable containing a loaded sprite ID, moves the sprite xOffset pixels to the left and yOffset pixels to the right. Continues apply the offset for the given amount of frames. xOffset and yOffset are both signed values, allowing for right and upward movement respectively. If the boolwait is set to true, then the command will unset the waitstate for the thread once it is complete.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`movesprite 0x900D 5 5 20 true`

[Back to table of contents](#table-of-contents)
***

### 027 `movewave`
```assembly
.equ BOUNCE, 0xF
.equ SINWAVE, 0xFF
```

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variableA
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variableB
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* amplitude
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* frequency
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*define* wavetype

Moves a sprite in a wave from it's position to the position of a second sprite. VariableA contains the sprite ID of the sprite to move in the wave, and VariableB contains the sprite ID of the destination sprite. The remaining arguements customize the wave. Amplitude is the height of the wave, the frequency is the amount of "bounces" the wave has. If the wavetype is `BOUNCE`, then the sinwave will only contain positive values. If the wavetype is `SINWAVE` it will be a normal sine wave.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`movewave 0x8000 0x900D 2 32 SINWAVE`


[Back to table of contents](#table-of-contents)
***

### 050 `quakesprite`

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* xQuake
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* yQuake
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* Shakes
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* Delay
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*boolean* wait

The sprite version of [quakebg](#037-quakebg).

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`quakesprite target 6 0 2 5 true`


[Back to table of contents](#table-of-contents)
***

### 032 `flashsprite`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* duration
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* times
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*boolean* wait
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* color

Flash a sprite a certain color some about of times, given a variable containing the sprite's ID. The boolean `wait` determines if the command should unfreeze the thread once it's finished running. The duration is the time between the flashes.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`flashsprite 0x8002 5 20 true x0FFFF`

[Back to table of contents](#table-of-contents)
***

### 033 `getattacker`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Args*

Sets variable 0x900D with the ID of the attacker's sprite. This will only work if the animation is for a move, or manually set in the action event.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`getattacker`

[Back to table of contents](#table-of-contents)
***

### 034 `getdefender`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Args*

Sets variable 0x900D with the ID of the defender's sprite. This will only work if the animation is for a move, or manually set in the action event.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`getdefender`

[Back to table of contents](#table-of-contents)
***

### 035 `getattackercoords`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Args*

Sets variable 0x8000 to the attacker's x position. Sets variable 0x8001 with the attacker's y position. This will only work if the animation is for a move, or manually set in the action event. The attacker is the sprite Id which is making the attack.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`getattackercoords`

[Back to table of contents](#table-of-contents)
***

### 036 `getdefendercoords`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Args*

Sets variable 0x8000 to the defender's x position. Sets variable 0x8001 with the defender's y position. This will only work if the animation is for a move, or manually set in the action event. The defender is the sprite Id which is receiving the attack.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`getattackercoords`

[Back to table of contents](#table-of-contents)
***

### 044 `fastsetbattlers`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Args*

Sets the following variables with the relevant data:
```Assembly
.equ attacker, 0x8004
.equ target, 0x8005
.equ targetx, 0x8006
.equ targety, 0x8007
.equ attackerx, 0x8008
.equ attackery, 0x8009
```

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`fastsetbattlers`

[Back to table of contents](#table-of-contents)
***

### 043 `sideof`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable 

Given a variable with the sprite ID of a battler, sets the animation thread's condition buffer to false (0) if the sprite is on the player's side. If the sprite is on the opponent's side, sets the condition buffer to true (1).

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sideof attacker`

[Back to table of contents](#table-of-contents)
***

### 045 `shakehpbox`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Args*

Given a variable with the sprite ID of a battler, shakes that battler's HP box for pre-damage animation.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`shakehpbox target`

[Back to table of contents](#table-of-contents)
***
