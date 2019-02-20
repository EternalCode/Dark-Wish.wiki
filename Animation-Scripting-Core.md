# Animation Scripting Commands
**Updated as of: 2/20/2019**

This page will describe the functionality of each available animation script command in Darkwish's battle engine animation core. Suggestions for names of commands are welcome, please create an issue. 

***

## Table of contents

<details><summary>Click to view</summary>
<p>

* startscript
* setvar
* copyvar
* addvar
* subvar
* mulvar
* divvar
* goto
* pauseframes
* wait
* addpalbuffer
* clearpalbuffer
* beginfade
* loadbg2
* showbg bgid
* hidebg bgid
* loadsprite
* deletesprite
* rendersprite
* movesprite
* animatesprite
* showsprite
* hideprite
* setspritepal
* spritetobg
* spritebgclear
* spriteblend
* excludeblend
* darken
* lighten
* movewave

</p>
</details>

***
### 012 `startscript`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* script

Given a pointer to an animation script, set the animation script for an available thread. The script will be executed on the available thread, and if the thread is in a waitstate, the waitstate is set as running. If all threads are occupied, the script will not be executed.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`startscript AnimationScript`

***

### 004 `setvar`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* value

Given a scripting variable ID and numeric value, set the variable to the value. Variables 0x800X series and lower may be used. These variables are the same as the overworld scripting variables.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`setvar 0x8003 2028`

***

### 003 `copyvar`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* destination variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* source variable

Given source and destination variable IDs, copies the value from the source variable into the destination variable.Variables 0x800X series and lower may be used. These variables are the same as the overworld scripting variables.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`copyvar 0x4000 0x800D`

***

### 005 `addvar`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* value

Given a variable ID and a numeric value, increments the variable's value by the given value. The sum is stored in the given variable. Variables 0x800X series and lower may be used. These variables are the same as the overworld scripting variables.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`addvar 0x8000 0x4`

***

### 006 `subvar`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* value

Given a variable ID and a numeric value, decrements the variable's value by the given value. The difference is stored in the given variable. Variables 0x800X series and lower may be used. These variables are the same as the overworld scripting variables.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`subvar 0x8000 0x12`

***

### 007 `mulvar`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* value

Given a variable ID and a numeric value, multiplies the variable's value by the given value. The product is stored in the given variable. Variables 0x800X series and lower may be used. These variables are the same as the overworld scripting variables.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`mulvar 0x8000 10`

***

### 008 `divvar`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* value

Given a variable ID and a numeric value, divides the variable's value by the given value. The quotient is stored in the given variable. Variables 0x800X series and lower may be used. These variables are the same as the overworld scripting variables.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`subvar 0x8000 0x12`

***

### 009 `goto`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pointer* address

Given a script pointer address, set the current thread pointer to that pointer.  

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`goto script`

***

### 013 `pauseframes`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*byte* frames

Sets the current thread as waiting for a given amount of frames. Threads in wait state will not execute the next command until the wait state is reverted.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pauseframes 60`

***

### 011 `wait`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Arguments*

Sets the current thread as waiting. Threads in wait state will not execute the next command until the wait state is reverted. Another already executed command must be responsible of revoking the wait command.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`wait`

***

### 025 `addpalbuffer`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*halfword* variable
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*boolean* boolBgs*

Inorder to fade screen elements, a buffer is populated which contains all the elements which require fading. Each script thread has it's own buffer. Given a variable containing a sprite Id, adds the palette of the sprite into the buffer. Additionally, takes a boolean argument which determines to fade BGs or not.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`addpalbuffer 0x800D true`

***

### 024 `clearpalbuffer`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*No Arguments*

Inorder to fade screen elements, a buffer is populated which contains all the elements which require fading. Clears the entire palette buffer for the current thread.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`clearpalbuffer`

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

Fades all elements included in the palbuffer into a given color in a specified amount of transitions. If the direction given is `FADETO` then fades the palettes into that color. If the direction given is `FADEFROM`, then fades from the given color into the original color. The `wait` boolean determines if the script thread should enter waitstate until the palettes finish fading. 

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`beginfade 8 0x1CF8 FADETO true`
