## Specs
The animation core is launched simply as a node which prepends itself before the next action in the events linked list. This means you can run an animation as the next action to take place anytime during a battle.

The core contains:
4 Script threads
20 local variables for each thread
20 depth call stack for each thread
1 Palette slot buffer for each thread
1 comparison result buffer for each thread

Animation threads are artificially created, since the GBA is single threaded. These threads run 1 command each from the 4 script pointers per frame. 

## Local variables
20 variables are allotted for each script thread, in the range 0x9000 - 0x9014. Note that unlike vanilla variables, these ones will not be the same everywhere. They will only maintain thread significant values when `VarGet` is called on them with a script thread executing. Else they will error.

CMD 044, `fastgetbattlers` utilizes these local variable in almost every animation script. `fastsetbattlers` will set the variables to the following:
```ARM
0x9000 attacker
0x9001 target 
0x9002 attackerx
0x9003 targetx
0x9004 attackery
0x9005 targety
```

This command in conjunction with these defines are used to spawn objects at the correct locations. For example:
```ARM
fastsetbattlers
loadspritefull gfx pal oam
rendersprite LASTRESULT targetx targety nullrsf
```
`targetx` and `targety` are defined as variable 0x9003 and 0x9005 respectively, and when the command executes it will access these variables and retrieve the values they've been set to inside the current thread. To make clear, accessing `targetx` or any of the `fastsetbattler` variables will not yield desirable results outside of the thread `fastsetbattler` is called in.

The last reserved variable is `0x900D` defined as `LASTRESULT`. Many script commands buffer their outputs to LASTRESULT and it's typically a good idea to quickly copy or use the variable's value.

On the topic of variables and threads, when a new script thread is being created, it is possible to have that script thread inherit variables from the spawning thread. For example:
```ARM
startscript Animscript2 true
```
will allow Animscript2 to start with it's local variables preset with values from the current thread. This is often desirable, as most scripts being called do small utility tasks and will overwrite variables they don't need. It's important to note, that though the variable values are inherited, the variables are still distinct. That is, 0x900D in thread A will not be the same location as 0x900D in thread B, regardless of inheriting values.


## Blocking and Opening

A mechanic present in the animation core is thread Blocking and Opening. These are done with the commands `BLOCKCMD` and `OPENCMD`. `BLOCKCMD` will execute all commands after it, until the next `OPENCMD` in a single frame before moving on to other threads. Because of this, it's important to use it sparingly in utility scripts, and scripts which heavily rely on other threads running jobs. In single threaded animation scripts, the `OPENCMD` and `BLOCKCMD` commands are very useful for making certain effects happen at the same time, without having to utilize tasks.

Consider this snippet from Watergun:
```ARM
WatergunLoop:
    BLOCKCMD
    compare counter 8
    if1 0x1 goto WatergunFinish
    loadsprite circularSprite circularPalette circularOam
    spriteblend2 LASTRESULT 10 0x7354
    animatesprite LASTRESULT circularAffinePtr 0
    rendersprite LASTRESULT attackerx attackery circularAffinePtr
    spritecallback LASTRESULT SCB_SpriteDeleteWhenAffineEnds
    horizontalArcTranslate 0 130 LASTRESULT target 35 PLAYERSIDE
    runtask TaskTranslateSpriteHorizontalArc LASTRESULT 0 0 0
    addvar counter 1
    OPENCMD
    goto WatergunLoop
```

The above loops this procedure 8 times:
- creates 1 white circle particle
- blends it to the color of water `0x7354`
- animates the particle to grow in size overtime
- renders the sprite
- assigns a callback to delete itself once it's growth animation is complete
- applies horizontal arc movement to the circle particle

It's important to realize, if the animation was running 1 cmd per frame, it would take exactly 11 frames from seeing the first particle to seeing the next. This delay is simply too much for watergun's smooth animation. The `BLOCKCMD` and `OPENCMD` commands are used to shrink that 11 frame command time into 1 frame, and then purposefully leaving the `goto` cmd out of the syncing so that all particles don't start on top of eachother.

Here is another example application:
```ARM
    BLOCKCMD
    fastsetbattlers
    loadspritefull lightningboltSprite lightningboltPalette lightningboltOam
    copyvar lightningParticle LASTRESULT
    loadspritefull yellowfistSprite yellowfistPalette yellowfistOam
    copyvar fistParticle LASTRESULT
    loadspritefull paralyzeSprite paralyzePalette paralyzeOam
    copyvar paralyzeParticle LASTRESULT
    setvar counter 0
    setvar angle 0
    addfadeplatformbg
    OPENCMD
```
These commands are responsible for the setup process of the move Thunderpunch. However, leaving them to take 1 frame each would make the delay before the move executes undesirably long. As you can tell, there are a lot of beneficial reasons to use `BLOCKCMD` and `OPENCMD`.


## Typical move structure

The typical move will always look like this:
```ARM
.thumb
.align 2
.include "src/animation_cmds.s"

// variable ID aliasing, and other local constants
.equ lightningParticle, 0x9006
.equ PARTICLES_MAX, 10

.global MoveNameAnimation
MoveNameAnimation:
    // Load all assets and compute everything that can be computed ahead of time

playAnimation:
    // Use loaded assets to play the animation

cleanUpAnimation:
    // Once the animation is complete, clean up all resources allocated using cmds like deletesprite
    end
.pool
```

It's important that you load as much of an animation as you can during the start of the script. This is so you don't spend computation time during the animation loading data, thus resulting in a smoother animation. Once the animation is complete, free all sprites you've committed to the animation and use the `end` command to terminate the script thread. 



