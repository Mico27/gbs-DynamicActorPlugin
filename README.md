# gbs-DynamicActorPlugin

**Version 4.3.0. Requires GB Studio 4.3.0 or newer.**

Gives actors physics that run by themselves: gravity, velocity, tile collision, ledge
detection, bouncing, and being carried by another actor for moving platforms and
followers. It all happens in the engine every frame, so it costs no scripting time.

That is how you get a Goomba that walks off ledges, a bouncing ball, a falling crate, a
moving platform the player can ride, a bat that swoops, a homing missile and an enemy
that chases you, without writing per-frame scripts for any of them.

You build a behaviour in the editor by combining components in one event. It goes into a
numbered slot, and any number of actors can share it.

Works in **Platformer**, **Top Down**, **Adventure**, **Shoot 'Em Up** and **Point and
Click** scenes. Logo scenes have no actors and are left alone.


https://github.com/user-attachments/assets/cb91889a-e531-4a79-b456-66c876b27699


https://github.com/user-attachments/assets/e32d2233-d1c8-464a-ba14-fb5e5caad736

---

## Table of Contents

1. [Concepts](#concepts)
2. [Project Setup](#project-setup)
3. [Engine Settings](#engine-settings)
4. [Size Limits and Restrictions](#size-limits-and-restrictions)
5. [Events Reference](#events-reference)
6. [FAQ](#faq)
7. [Memory Footprint](#memory-footprint)
8. [Bank 0 (HOME) Usage](#bank-0-home-usage)
9. [Changelog](#changelog)

---

## Concepts

### Behavior slots

Behaviour definitions live in memory and are cleared on every scene load, so define them
in each scene's init script. Putting the Define events in a custom script shares them
between scenes.

Positions and velocities are in **subpixels**, where 32 subpixels is one pixel. A velocity
of 32 moves the actor one pixel per frame. **Bounciness** runs from 0 to 255, where 128
keeps the full velocity and 255 doubles it.

### Presets

| Preset | Scene types | Components |
|---|---|---|
| Walker | Platformer | Gravity, moves, turns at walls, walk/idle/jump animations |
| Walker (turns at ledges) | Platformer | Same, plus turns around at ledges instead of falling |
| Bouncing ball | Platformer | Gravity, bounces off walls, floor and ceiling with damping |
| Falling object | Platformer | Gravity, vertical movement only |
| Moving platform | Any | Moves by velocity and carries every actor, or the player, that touches it. It picks them up on contact and lets them go when they step off |
| Wanderer | Top down / Adventure | Bounces around the room, facing its movement in 4 directions (set Bounciness 255) |
| Slider | Any | No gravity, moves and turns at walls |
| Reflector | Any | No gravity, bounces off everything (set Bounciness 255) |
| Projectile | Shmup / any | Moves by velocity straight through walls (no tile collision) |

Chasing, fleeing and homing are not presets. Chase and flee are the **Actor Chase Actor**
event, which steers a behaviour's velocity towards or away from a target and waits.
Followers and attachments are done with **parent actors**, described below.

### Custom components

Choosing the **Custom** preset shows the component tickboxes below. There is no per-slot
move on X or Y switch, because an actor always moves by its velocity on both axes, subject
to the **Move horizontally** and **Move vertically** engine settings. Use **Lock position
axes** to freeze movement on an axis for one slot.

| Component | Effect |
|---|---|
| Gravity Y | Adds *Gravity* to Y velocity each frame, clamped to *Max fall speed* |
| Gravity Z | Adds **Gravity** to the Z velocity instead, for a top-down jump. Needs **Topdown Z axis** |
| Tile collision | On by default. Untick it for ghosts and flying pickups that pass through walls and floors. Turning, bouncing, ledge stops and landing are skipped too, so a gravity actor falls forever |
| Collide with other actors | Off by default. On contact with another collidable actor, the player aside since the engine already handles that, the frame's movement is blocked and the actor turns or bounces according to its **Turn at walls** and **Bounce** settings. Costs one check per on-screen actor each frame |
| Moving platform | Picks up every actor this one touches, so they move with it, and lets them go when they stop touching. It skips actors that already have another parent, and actors in a different collision group when this actor has one set. Give it movement of its own so the platform actually moves |
| Turn at ledges | While grounded, ledges act like walls (smart ledge detection) |
| Turn at walls | Wall hit reverses X velocity (unticked: stops instead) |
| Bounce on floor/ceiling | Floor/ceiling hit reflects Y velocity scaled by *Bounciness* (unticked: stops) |
| Bounce on z ground | Z hit against ground level reflects Z velocity scaled by *Bounciness* (topdown) |
| Jump animation in air (y / z axis) | Play the jump animation while airborne on the Y axis (platformer) or Z axis (topdown) |

These options are shown for **every** behavior (preset or custom):

| Option | Effect |
|---|---|
| Lock position axes | Freeze movement on X, Y or Z, or a combination, for instance a rail that only slides sideways |
| Lock direction axes | Stop the automatic animation from changing the horizontal and/or vertical facing |
| Tile collision type | Collision model for this slot: *Origin point (fastest)*, *Triangle*, or *Bounding box* |
| Tile Collision Override | Advanced. Changes what counts as solid for this slot. See [Tile collision override](#tile-collision-override) |
| Gravity | Acceleration in subpixels/frame added while airborne (default 8) |
| Max fall speed | Terminal velocity in subpixels/frame (default 64) |
| Bounciness | Energy kept per bounce, 0-255 (used with the Bounce components) |
| Trigger event flags | Turn on the scripts that run when something happens to the actor. See [Actor event callbacks](#actor-event-callbacks) |
| Trigger other actors' On Hit, Activate triggers | Let the actor hurt other actors or set off triggers. See [Triggering other actors and triggers](#triggering-other-actors-and-triggers) |

Different slots can use different collision models. Give the fast **Origin point** model to
a swarm and the accurate **Bounding box** to the few actors that need it. Only the models
you enable in the engine settings are built into the ROM.

### Tile collision override

Off by default. Tick **Enable tile collision override** in the engine settings to use it.
While it is off, every tile collision test in this plugin compiles exactly as it did
before the feature existed, costing no ROM and nothing per actor per frame. Setting a
behaviour's override while it is off stops the build with a message naming the setting.

Turning it on costs about **156 bytes** of banked ROM and **1 byte** of memory. The
[settings cost table](#what-each-engine-setting-costs) does not list this row yet.

Every collision test asks the same thing: does this tile block the side the actor is
moving into? **Tile Collision Override** answers it differently when set to anything other
than 0, so one behaviour can react to a fixed set of tile values whichever way it is
moving. **0 is normal collision**, where the side being approached is what gets tested.

The collision values are `1` top, `2` bottom, `4` left and `8` right. Above those, `16` to
`112` is a range of meanings: `16` is a ladder and `32` to `112` are the six slopes, which
only matter with **Enable slope collision** on. `128` is a value nothing in the engine
reads.

**Values of 16 and above** make any tile carrying them solid from every direction at once.
Setting `16` makes ladder tiles solid for that behaviour, so you get a slime that cannot
cross a ladder, or an enemy that treats water as a wall while the player swims through it.

**Values from 1 to 8** replace the direction being tested rather than adding to it.
Setting `1` makes the behaviour react only to a tile's floor marking, from whichever side
it touches, which suits something that should only ever be stopped by ground.

An override can never make an **empty** tile solid. A tile with nothing painted on it
matches nothing, so blank space stays passable.

The **player** has its own version of this, **Player tile collision override**, which lives
in **CollisionExPlugin** along with the collision paint swatches. This plugin's is per
behaviour slot, so each kind of actor can count different tiles as solid, independently of
the player. Because it is a setting, a script can change it mid-scene with **Engine Field
Update**, for a phasing dash, a swim mode or a ghost form, and put it back to 0 afterwards.

Two tests are deliberately left alone, so the override cannot distort geometry it is not
about: working out which slope a tile is once a slope has been hit, and dropping through a
one-way platform.

### Painting the extra collision values

An override is only useful if the values it tests can be painted, and most of the upper
range is unreachable in the stock editor. Only the Platformer swatches offer anything
above 15, and the highest value could not be painted anywhere.

So this plugin adds a swatch for every value each scene type leaves unused:

| Scene type | Spare bits | Extra swatches added |
|---|---|---|
| **Top Down** | 16, 32, 64, 128 | 15: Extra 16 through 240 |
| **Shmup** | 16, 32, 64, 128 | the same 15 |
| **Point and Click** | 16, 32, 64, 128 | the same 15, plus the four directions |
| **Platformer** | 128 | 1: Extra 128. 16 to 112 is the ladder and slope range |
| **Adventure** | 32, 64, 128 | 7: Extra 32, 64, 96, 128, 160, 192, 224 |
| **Logo** | none | nothing. No actors, no projectiles, nothing reads a collision tile |

Ladder and the six slopes stay Platformer only, because they are a range of meanings the
platformer code reads rather than free values. Each Extra swatch paints one exact value
over the whole spare range, so **Extra 48** is 16 and 32 together in one click.

**CollisionExPlugin declares the same swatches**, and so does DynamicProjectilePlugin. That
is deliberate and safe. Whichever loads last decides them, and all three are kept
identical, so the result is the same in any combination. It also means this plugin needs
none of the others installed to have its own values paintable. If you edit one, edit all
three.

For the full reference, including the collision value layout and why a tile carrying both a
direction and an Extra value highlights only the direction, see
[CollisionExPlugin](https://github.com/gb-studio-dev/gb-studio-plugins/tree/main/plugins/Mico27/CollisionExPlugin#painting-the-extra-collision-values).

### Parent actors (followers and moving platforms)

Parenting is not a behavior component on the child: **any actor with a parent set
inherits the parent actor's per-frame movement** (tile-collision checked), then still
runs its own behavior physics (gravity/move/collision) on top. Two ways to set it up:

- **Explicitly**: point the child at its parent with **Set Actor Parent Actor**
  (detach with **Clear Actor Parent Actor**). A follower, a sparkle pinned to a
  character, a rider that should stay attached regardless of distance.
- **Automatically**: give the platform actor the **Moving platform** component or preset.
  It picks up every actor it touches and lets them go when they leave, so actors and the
  player can step onto it, ride it, and still walk, fall and collide normally on top of it.
  Works in every scene type.

#### Parenting mode (engine setting)

The **Parenting mode** engine setting picks *how* a parented actor follows its parent,
globally for the whole game. Pick the cheapest one that does what you need:

| Mode | What it does | Cost |
|---|---|---|
| **Static parenting (Fast)** | The child sits at a fixed offset from the parent every frame and runs no other behaviour code. The offset is the child's own X and Y velocity read as a pixel offset, set with **Set Actor X/Y Velocity**. Use it for a health bar over a boss, a sparkle pinned to a character, or a piece of the display | Cheapest. No physics, no tile collision |
| **Inherit first parent velocity (Slower)** | The child is carried by its direct parent's velocity, checked against tiles, and then runs its own physics. It only follows a parent that has a velocity of its own, with one exception: **the player is followed by how far it moved**, since the engine-controlled player has no velocity. Any other parent without a behaviour is not followed | One velocity read per child, plus a snapshot per frame when the parent is the player |
| **Apply all parents positions delta (Slowest)** | The child is moved by how far its whole chain of parents moved since last frame, checked against tiles, and then runs its own physics. It follows **any** parent, including the player and moving platforms, because the carry happens at the end of the frame and so does not depend on order | Walks the parent chain, plus an end-of-frame carry and a position snapshot per actor |

The default is **Apply all parents positions delta**, the most general, and what the
example project and the notes below assume.

Details (velocity/delta modes):

- **The player works on both sides.** It can ride a moving platform, and it can be a
  parent, so an actor follows the player with no extra scripting. The Point and Click
  sparkle does exactly this. It works in **delta** mode, which tracks how far every parent
  moved, and in **velocity** mode, which makes an exception for the player since it has no
  velocity of its own.
- In **velocity** mode any parent other than the player carries its children through its
  velocity, so a scripted parent must have a behaviour, or a velocity set, for children to
  follow. **Delta** mode has no such requirement, since it tracks position change for every
  parent.
- The inherited movement is **checked against tiles** in the parent's direction, so a
  moving platform cannot shove a rider or the player through a wall. The rider is stopped
  and the platform slides on without it. Untick the child behaviour's **Tile collision**
  option to carry through walls instead.
- A **Moving platform** never steals children. It skips actors that already have another
  parent, and with a collision group set it only picks up actors in the same group. **The
  player is the exception, and is always picked up whatever its group.**
- Turn on **Platforms attach the player only** to make platforms pick up the player and
  nothing else. Other actors can still be parented by hand with **Set Actor Parent Actor**.
  Useful in a platformer where only the player rides platforms, and it skips the check on
  every other actor.
- Claiming/releasing happens once per frame after all actors have moved, using the
  platform's final position, and a newly claimed rider starts inheriting movement the
  next frame. Only paused platforms and explicitly set parents never auto-release.
  At most *Max moving platforms* (engine setting, default 2) platforms can claim
  riders in a scene.

### Topdown Z axis

Enable the **Topdown Z axis** engine setting to give actors a **Z position and Z velocity**
(height above the ground) in top-down / adventure scenes. With it on:

- Gravity can be applied to **Z instead of Y** (use the *Gravity Z* component), so an
  actor can hop straight up and fall back to the floor without moving on the map.
- *Bounce on z ground* and *Jump animation in air on z axis* handle the landing bounce
  and the airborne pose.
- Read and write height with **Get/Set actor z position** and **Get/Set actor z velocity**.

This is how you build a top-down jump: a hopping slime, a thrown pot, a Zelda-style leap.
The height fields cost 3 bytes per actor and are only built when the setting is on.

### Actor event callbacks

A behaviour can run a **script of your own** when something happens to the actor: a state
change, a collision on any side, or stepping onto a new tile. Set it up in two places:

1. In **Define Actor Behavior**, tick the matching *Trigger … event* flag for the slot
   (*Trigger state change event*, *Trigger tile collision (top / right / bottom / left)
   event*, *Trigger tile enter event*).
2. **Attach a Script to a Dynamic Actor Event** to register the script that runs when that
   event fires, and **Remove a Script from a Dynamic Actor Event** to clear it. Slots:
   *State change*, *Tile collision (Top / Right / Bottom / Left / Any)*, *Tile enter*,
   *Actor activated*, *Actor deactivated*.

Before the script runs, the plugin fills in settings describing what happened, so the
script can branch on them: **Event actor index**, **Event behavior index**, **Event
state**, **Event tile collision** and **Event tile x** and **y**. Use them for footstep
sounds on stepping onto a tile, damage or landing reactions on a particular side, or
animation changes on a state change, with nothing checked per frame.

Each group of slots has its own engine setting, and turning one off leaves that group out
of the build entirely, so it disappears from the physics loop and stops costing memory:

| Setting | Slots it compiles |
|---|---|
| *Events: Actor state changed* | State change |
| *Events: Tile collision* | Tile collision (Top / Right / Bottom / Left / Any) |
| *Events: Tile enter* | Tile enter |
| *Events: Actor activated / deactivated* | Actor activated, Actor deactivated |

Attaching a script to a slot whose setting is off stops the build with a message naming
the setting, rather than failing later or doing nothing quietly.

The two tile groups share code, so turning off just one saves its own part but not the
shared one. Turning off **both** saves noticeably more than the two rows added together in
[What each engine setting costs](#what-each-engine-setting-costs).

#### Tile enter grid

**Tile enter** normally fires on every 8 by 8 tile the actor crosses. The **Tile enter
grid** setting switches that to 16 by 16, so it fires once per block instead. That is
usually what a 16 pixel grid game wants, and it is a quarter as many script launches.

Only the detection is coarsened. The script still receives the real 8 by 8 tile the actor
arrived on, so **Event tile x** and **y** and **Event tile collision** mean what they
always did.

### Actor activated / deactivated callbacks

**Actor activated** and **Actor deactivated** are two extra slots of **Attach a Script to a
Dynamic Actor Event**. They need no behaviour flag and fire for **every** actor in the
scene, whether or not it has a behaviour. That covers the automatic deactivation when an
actor scrolls off screen as well as the Activate and Deactivate Actor events.

**Event actor index** tells the script which actor changed. Points worth knowing:

* Attachments are cleared on every scene load, so attach them from the scene's **On Init**.
* The **player is never reported**. It is activated once per scene load, before the table
  has been cleared, and never deactivated afterwards, so skipping it closes that window and
  costs nothing.
* Like every other of these scripts, a slot runs one at a time. An actor activating while
  the previous script is still running is skipped.
* Turn the whole thing off with the **Events: Actor activated / deactivated** setting, and
  the plugin's actor code compiles as if the hooks were not there.

### Triggering other actors and triggers

By default only the **player** can set off an actor's On Hit script or a scene trigger.
Two per-behavior options in **Define Actor Behavior** let a dynamic actor do it too.

In both cases the triggering actor's number is written to the **Event actor index**
setting just before the script runs, so the On Hit or trigger script can read it to find
out which actor set it off. It is reset to 0 at the start of every frame.

- **Trigger other actors' On Hit on collision.** An actor with this behaviour that overlaps
  another collidable actor runs that actor's **On Hit** script, passing its own collision
  group so the script can branch on who hit it, the same way the engine passes an
  attacker's group to the player's hit script. The actor needs a collision group to deal
  hits at all. Only the first overlapping actor is hit per frame, and that target is not
  hit again until its previous On Hit script finishes. The player is skipped, since the
  engine already handles contact with it. Good for enemy against enemy damage, thrown
  objects, or projectiles sharing the actor pool. Needs the **Trigger other actors' On
  Hit** engine setting.
- **Activate triggers on enter and leave.** An actor with this behaviour fires a trigger's
  **On Enter** and **On Leave** scripts as it moves in and out, just as the player does.
  Each actor tracks its own current trigger, at one byte per actor. The player is skipped,
  since the engine drives its own. Needs the **Actors activate triggers** engine setting.

---

## Project Setup

1. **Define behaviors** in your scene's *On Init* script with the **Define Actor Behavior**
   event. Pick a preset or choose *Custom* and tick the components you want.
   Each definition is stored in a numbered slot (1-8 by default, up to 32).
2. **Assign a slot to an actor** with **Set Actor Behavior**. Many actors can share one slot.
3. **Give actors velocity** with **Set Actor Velocity** (or the X/Y variants) and let the
   engine handle the rest.

Compatibility variants ship for any combination of **ContinuousScenePlugin**,
**ScreenScrollPlugin**, **MetaTilePlugin** and **SceneStackExPlugin**, and GB Studio picks
the right one automatically.

---

## Engine Settings

Group **Dynamic actor**:

| Setting | Default | Notes |
|---|---|---|
| Collision model: Origin point | On | Compile the single-point (fastest) collision model |
| Collision model: Triangle | On | Compile the triangle collision model |
| Collision model: Bounding box | On | Compile the bounding-box collision model |
| Enable slope collision | Off | Slope tile support (needs slope collision tiles) |
| Enable tile collision override | Off | Builds the per-behaviour **Tile collision override** of Define Actor Behavior. Off, every collision test compiles as if the feature did not exist. See [Tile collision override](#tile-collision-override). The player's version is in CollisionExPlugin |
| Max actors | 21 | Slider (1-21). Size of the engine's `actors[]` array, player included. See [Max actors](#max-actors) |
| Max behavior slots | 8 | Slider, 1 to 15. Each slot costs 8 bytes of memory. The limit of 15 is explained in [Behavior id and state share a byte](#behavior-id-and-state-share-a-byte) |
| Max moving platforms | 2 | Slider (1-8). How many *Moving platform* actors can claim/release riders per scene; each costs 11 bytes of RAM. Platforms past the limit still move but never pick up riders |
| Topdown Z axis | Off | Enable actor Z position/velocity fields and apply gravity to Z instead of Y (topdown jump/height). See [Topdown Z axis](#topdown-z-axis) |
| Platforms attach the player only | Off | When on, a *Moving platform* only auto-attaches the player on contact; other actors are ignored (they can still be parented explicitly). Also skips the per-frame claim test on every non-player actor. Only shown when *Parent actors* is enabled |
| Parenting mode | Apply all parents positions delta | How a child follows its parent. See [Parenting mode](#parenting-mode-engine-setting). Only shown when **Parent actors** is enabled |

The collision model is picked per behaviour slot in the Define Actor Behavior event. The
three tickboxes above only decide which models go into the ROM. Untick the ones none of
your behaviours use. See [Build error: bank size overflow](#build-error-bank-size-overflow)
if the build runs out of bank space.

### Max actors

GB Studio sets aside room for its actors once, for the whole game, and every slot costs
memory whether a scene uses it or not. The stock number is 21: the player plus the 20
actors the editor allows in one scene. With this plugin's extra per-actor data each slot
is 60 to 71 bytes, so the whole array is 1.2 to 1.5 KB.

**Max actors** lowers that. A game whose busiest scene holds 8 actors can set it to 9 and
get roughly 850 bytes back. A scene holding more actors than the limit still loads, keeping
the first ones and dropping the rest, so pick the number from your most crowded scene
rather than your average one.

Raising it above 21 gains nothing, because the editor caps a scene at 20 actors and the
extra slots stay empty.

### Behavior id and state share a byte

An actor's behaviour slot and its state share one byte, half each. That is why **Max
behavior slots** stops at 15 and why a state has to be between 0 and 15.

The plugin manages four states itself: paused is 0, grounded 1, airborne on Y is 2 and
airborne on Z is 3. **4 through 15 are free** for state machines of your own. Only **Set
Actor State** reaches them, and a value above 15 wraps around. **Wait For Actor State**
wraps the same way, so the two stay consistent.

### Modular components

Every physics and animation part is built separately. **All are on by default**, apart from
**Topdown Z axis**, **Slope collision** and **Tile collision override**. Untick the ones
your game never uses to leave that code out of the ROM. A game that only needs falling
objects can keep **Gravity** and **Move vertically** and turn off the rest.

| Component setting | Removes when unchecked |
|---|---|
| Component: Gravity | Gravity acceleration |
| Component: Move horizontally | Horizontal movement + wall collision routines |
| Component: Move vertically | Vertical movement + floor/ceiling collision routines |
| Component: Turn at ledges | Ledge/pit detection routine |
| Component: Turn at walls | Wall-bounce reversal (actors stop at walls instead) |
| Component: Bounce on floor/ceiling | Bounce physics |
| Component: Parent actors / moving platforms | Being carried by a parent, and the Moving platform component |
| Component: Collide with other actors | Actor-vs-actor collision blocking |
| Component: Trigger other actors' On Hit | Firing a collided actor's On Hit script on contact |
| Component: Actors activate triggers | Actors setting off a trigger's On Enter and On Leave. Also frees 1 byte per actor |
| Component: Animation handling | Automatic face/idle/jump animation |

The events are switchable the same way. Untick the ones no script in
your game uses:

| VM setting | Removes when unchecked |
|---|---|
| VM: Wait for collision | The Wait For Actor Collision events |
| VM: Wait for actor in range | The Wait For Actor In Range events |
| VM: Wait for actor state | The Wait For Actor State events |
| VM motion: Chase actor | The Actor Chase Actor events |
| VM motion: Move to position by velocity | The Actor Move To Position By Velocity events |
| VM motion: Crawl step | The Actor Motion: Wall Crawl events. Also needs **Move horizontally** and **Move vertically** |
| Tools: Get actor at point | The Get Actor Collision event |
| Tools: Iterate actors in area | The Actor Iterate In Area event |
| Tools: Get / Set extended actor properties | The Actor Get / Set Property (Extended) events |
| Tools: Force trigger actor script | The Actor Trigger Script event |

Notes:
- Turning off a component only removes its code. Behaviour flags referring to it are
  ignored while the game runs, so nothing crashes. The actor simply does not do that part.
  Turning off a **VM setting** while a script still uses the matching event does stop the
  build, so remove those events first.
- Gravity is only visible together with *Move vertically*.
- *Turn at ledges* requires *Move horizontally*; *Bounce* requires *Move vertically*.

---

## Size Limits and Restrictions

### Build error: bank size overflow

⚠️ If you enable a lot of components at once, the build can fail with:

```
BankPack: ERROR! Area _CODE_, bank 255, size 17752 is too large for bank size 16384
(file ...\obj\dynamic_actor.o)
?ASlink-Error-<cannot open> : "...lcc61000.lk"
```

This is not a bug. It means the code of the file named in the error no longer fits in a
single 16 KB ROM bank. It usually happens when another plugin replaces one of the engine's
helpers with a larger version, which pushes this plugin's code over the limit. One file
cannot be split across banks, so the fix is to build less of it by **unticking settings you
do not use** under **Settings**, then **Engine**, then **Dynamic actor**. The number in the
error tells you how much to remove. In the example above that is 1,368 bytes.

Check the **filename** in the error first, because different settings feed different
object files:

**If the error names `dynamic_actor.o`**, untick any of these, roughly largest saving
first. Pick the ones your game genuinely never uses:

| Setting | Why it's a good candidate |
|---|---|
| Enable slope collision | Off by default. Adds slope handling to *every* compiled collision model, so it is usually the single biggest win |
| Enable tile collision override | Off by default. Adds an extra step to every collision test in the plugin and in the scene type code |
| Collision model: Triangle / Bounding box / Origin point | Each model is a separate set of code. Most games use only one, so untick the other two |
| Topdown Z axis | Off by default. Adds a Z axis to movement, gravity and bounce throughout |
| Component: Parent actors / moving platforms | Large: parenting chain + platform claim/release |
| Component: Turn at ledges | Ledge/pit detection routines |
| Component: Move horizontally / vertically | Only if your game really moves on one axis |
| Component: Bounce on floor/ceiling | Bounce physics, including its damping arithmetic |
| Events: Tile collision | Removes the callback dispatch from every collision site in the physics loop |
| VM: Wait for collision | Its detection loop is part of the same object file |
| VM motion: Crawl step | Its wall-crawl routine is part of the same object file |

For the exact byte figure of every setting, see
[What each engine setting costs](#what-each-engine-setting-costs).

Remember that unticking a **VM setting** while a script still uses the matching event
stops the build, so delete those events first. Unticking a **component** is always safe,
because behaviour flags referring to it are ignored.

### Performance notes

- One flag-driven update pass over the **active** actor list only (off-screen actors are
  already excluded by the engine's activation system).
- An actor with no behaviour and no parent costs two comparisons and a pointer test per
  frame. Everything else is only reached after that.
- Collision cost scales with the behavior's collision type: origin point does 1-2
  collision tile reads per moving actor per frame.
- Moving platforms don't scan the actor list themselves: each platform caches its box
  once per frame, and a single end-of-frame pass claims/releases riders against those
  cached boxes (parented actors are only tested against their own parent's box).
- A scene that never defines a **Moving platform** behaviour and never sets a parent skips
  the whole end-of-frame pass, so the parent component costs one test per frame.
- Actors cache their own list index, so the runtime never has to compute it. That
  matters most for *Actors activate triggers*, which needs the index for every
  flagged actor on every frame.

---

## Events Reference

| Event | Purpose |
|---|---|
| Define Actor Behavior | Create/overwrite a behavior slot (preset or custom components + physics params + tile collision type + tile collision override + trigger flags) |
| Set Actor Behavior | Assign a slot to an actor and set its initial state (grounded / airborne / paused / keep) |
| Get Actor Behavior | Read an actor's current slot into a variable |
| Set Actor Velocity | Set X and Y velocity together |
| Set Actor X / Y Velocity | Set one axis |
| Get Actor X / Y Velocity | Read one axis into a variable |
| Set Actor Velocity By Angle | Set both velocities from an angle (0 = up, 90 = right) and speed |
| Set / Get Actor State | 0 = paused, 1 = grounded, 2 = airborne (auto-managed by gravity behaviors) |
| Set / Get Actor Z Position, Set / Get Actor Z Velocity | Read/write actor height (needs *Topdown Z axis*) |
| Set Actor Parent Actor | Parent this actor to another (it inherits the parent's movement each frame) |
| Clear Actor Parent Actor | Detach the actor from its parent |
| Get Actor Collision | Find the first collidable actor at a pixel position (index, or -1 for none) |
| Attach a Script to a Dynamic Actor Event | Register a script to run when a behavior's state-change / tile-collision / tile-enter event fires |
| Remove a Script from a Dynamic Actor Event | Clear an attached script slot |
| Actor Iterate In Area | Run a script once per actor inside a rectangle, in tiles or pixels, measured from the scene or the screen, testing the actor's origin or its whole box, optionally skipping inactive actors |
| Actor Get Property (Extended) | Read an actor property no stock event exposes: collision group and its extra flags, the raw flags, active, hidden, pinned, persistent and disabled, animation state, tick and frame range, base and reserved tiles, bounds, and script handles |
| Actor Set Property (Extended) | Write the same properties. The active flag is left alone, so use the stock Activate and Deactivate Actor events for it |
| Actor Trigger Script | Force an actor's On Interact, On Hit (per collision group) or On Update script to run |

All numeric event inputs accept variables and expressions, so behavior parameters and
velocities can be driven by game state at runtime.

Many events also have a **By Index** version that takes the actor as a number rather than
picking it from the scene, for actors worked out while the game runs, such as those spawned
by the [SpawnPoolActorPlugin](https://github.com/Mico27/gbs-SpawnPoolActorPlugin): Set and
Get Behavior, Set Velocity, Set and Get X and Y Velocity, Set and Get State, Set Parent
Actor, Wait For Actor Collision, Actor Get and Set Property (Extended), and Actor Trigger
Script.

### Motion library events

A library of ready-made movement patterns built on the behaviour system. Each one drives an
actor's velocity over time with waits in between, so they belong in a script that is free
to wait: an actor's **update script**, a scene's **On Init**, or any looping script. Except
where noted, one event is one cycle of the pattern. Put it in a **Loop** to repeat it
forever, or chain motion events to build a sequence.

The actor still needs a behaviour. These events only steer velocities, and the behaviour
applies them with collision, gravity and animation. "Move X" and "Move Y" in the table mean
the actor is free to move on that axis, which is the default.

All velocities are in subpixels per frame, where 32 is one pixel per frame, and the range
is 127 either way, about 4 pixels per frame. The wave events scale their pattern down to
the fastest wave that fits.

| Event | Pattern | Behavior needed |
|---|---|---|
| Actor Chase Actor | Chase or flee, waiting until done. Steers towards or away from a target at the actor's own movement speed. With gravity only the horizontal axis is steered, giving a ground pursuer, and without it both axes are, for top down or flying. **Stop range** ends the event near or far from the target, and 0 runs forever. **Target refresh interval** trades accuracy for speed | Move on the steered axes |
| Actor Move To Position By Velocity | Move to a destination using behaviour velocity, waiting until done. It is **Actor Move To** with physics. Choose axis order or diagonal, **Direct to point** for smooth angles other than 45 degrees, **Relative** targets with unit snapping, and **Cancel on collision** to give up when blocked | Move X, Move Y |
| Actor Motion: Sine Wave | Smooth oscillation on one axis, for floaters and wavy flyers. Set the other axis separately for a winding course | Move X, Move Y |
| Actor Motion: Circle / Arc | Full circles or partial arcs, for orbiters, loops and u-turns | Move X and Move Y, usually with tile collision off |
| Actor Motion: Bezier | Follow a curve set by three or four control points, given in pixels relative to the start and baked into the script during the build. **Cycles** and **Stop at end** work as they do on the wave events | Move X and Move Y |
| Actor Motion: Swoop | An eased dive and climb on Y, as a bat does. Add an X velocity to swoop while flying | Move Y, no gravity |
| Actor Motion: Charge At Target | Wait until lined up with a target, dash at it, and stop on impact, optionally at ledges or other actors too | Move on the dash axis |
| Actor Motion: Wall Crawl | Crawl along walls, ceilings and floors and round corners, the way a Zelda spark does, following the wall on the left or the right, forever. Fully solid tiles count as wall, including the map's edges | Move X and Move Y, tile collision off |

### Wait events

| Event | Blocks until |
|---|---|
| Wait For Actor In Range | Another actor comes inside, or goes outside, a pixel range. The general purpose proximity check |
| Wait For Actor State | The actor is grounded, airborne or paused. Waiting for a landing needs a gravity behaviour |
| Wait For Actor Collision | The actor hits a wall, a floor, a ceiling, a pit or another actor. Needs the matching move components |

Notes:

- **Sine, Circle, Swoop and Bezier** bake their movement into the script during the build,
  so their shape fields, such as amplitude, period, radius and control points, are fixed
  numbers rather than variables. A full cycle moves the actor by exactly zero, so they can
  loop forever without drifting. Script size grows with the period divided by the update
  interval, up to 64 steps per cycle.
- **Sine, Circle and Bezier** have a **Cycles** field, where 0 repeats forever inside the
  event, and a **Stop at end** tickbox. Untick it to run straight into the next motion
  event without a stutter.
- **Chase**, **Move To Position**, **Charge** and the **Wait** events check every frame, so
  they cost at most one call per frame per waiting actor.
- **Wall Crawl** moves in 8px cell steps; its speed is snapped to 1/2/4/8/16/32/64 so
  turn decisions always happen exactly on cell boundaries. Place the crawler on an
  8px-aligned tile next to a wall (tile coordinates in the editor are always aligned).
  With no wall in reach it walks in a small circle until it finds one.
- **Chase** and **Move To Position By Velocity** move at the actor's **movement speed**,
  the standard actor setting. Change it with the stock **Actor Set Movement Speed** event.

Recipe examples (update script of the enemy, everything inside a Loop event):

- **Patrolling guard with pauses**: Set X Velocity, Wait For Actor Collision on horizontal
  and pit, Set X Velocity 0, Wait 30, then repeat with the opposite sign. For the version
  without pauses, the walker behaviour with **Turn at walls** is enough.
- **Ground chaser or fleer**: the walker behaviour with gravity, or the slider in top down,
  with **Actor Chase Actor** and stop range 0 in the update script.
- **Bat or crow swoop**: behaviour of Move X and Move Y with tile collision off, looping
  Wait For Actor In Range, Set X Velocity towards the player, Swoop, Set X Velocity 0.
- **Charging enemy**: behaviour of Move X with ledge stop, looping Charge At Target on the
  horizontal, then Wait 60.
- **Weaving shooter enemy**: the projectile preset, Set X Velocity to -24, then Sine Wave
  on Y with cycles 0.
- **Wall hugging spark**: behaviour of Move X and Move Y with tile collision off, and just
  the Wall Crawl event in the update script.
- **Top-down hop**: turn on **Topdown Z axis**, use Gravity Z with Bounce on z ground, and
  loop Set Z Velocity upward, Wait For Actor State grounded, then Wait.

---

## FAQ

**How do I make an enemy that walks back and forth and turns at ledges?**
Define a behaviour with the **Walker (turns at ledges)** preset, assign it with **Set Actor
Behavior**, and give the actor an X velocity. Nothing else is needed.

**How do I make a moving platform the player can ride?**
Use the **Moving platform** preset and give it a velocity. It picks up anything that stands on it,
including the player, and lets go when they step off.

**How do I make an enemy chase the player?**
Assign a walker or slider behaviour, then put **Actor Chase Actor** in the enemy's update script
with the player as the target and a stop range of 0.

**How do I make an actor follow the player around?**
Point it at the player with **Set Actor Parent Actor**. It then moves with the player and still
runs its own physics on top.

**How do I make a top-down jump?**
Turn on **Topdown Z axis**, give the actor Gravity Z and Bounce on z ground, and set its Z velocity
upward to start the hop.

**How do I make a projectile that flies through walls?**
Use the **Projectile** preset, or untick **Tile collision** on a custom behaviour.

**Do I need to write per-frame scripts for any of this?**
No. Behaviours run in the engine every frame. Scripts only set them up and change velocities.

**My actor falls forever.**
Its behaviour has gravity but no tile collision, so nothing stops it. Tick **Tile collision**.

**Can several actors share one behaviour?**
Yes, and that is the point of slots. Define it once and assign it to as many actors as you like.
Eight slots by default, up to 15.

**My behaviours vanish after a scene change.**
Definitions are cleared on every scene load. Define them in each scene's init script, or put the
Define events in a custom script and call it from every scene.

**My build failed with a bank size error.**
The plugin's code no longer fits in one ROM bank. Untick the settings you do not use under
**Settings**, then **Engine**, then **Dynamic actor**. See
[Build error: bank size overflow](#build-error-bank-size-overflow).

**The plugin uses a lot of memory. How do I cut it down?**
Lower **Max actors** to the size of your busiest scene, which is by far the biggest saving. Then
switch off components you do not use, and choose a cheaper parenting mode.

**How do I run a script when an actor lands or hits a wall?**
Tick the matching trigger flag on the behaviour, then use **Attach a Script to a Dynamic Actor
Event** to register the script.

**How do I make one enemy damage another?**
Tick **Trigger other actors' On Hit on collision** on its behaviour and give it a collision group.
It then runs the other actor's On Hit script on contact.

**Can an actor set off a trigger, like the player does?**
Yes. Tick **Activate triggers on enter/leave** on its behaviour.

**Can I use these with actors spawned while the game runs?**
Yes. Most events have a **By Index** version that takes the actor as a number, which pairs with
the SpawnPoolActor plugin.

**Does it work with the MetaTile, ContinuousScene or ScreenScroll plugins?**
Yes, in any combination, including SceneStackEx. GB Studio picks the right variant automatically.

---

<!-- SETTINGCOST:BEGIN -->
### What each engine setting costs

Each setting changes what gets compiled. Figures are what you **get back by turning
the setting off**. Rows marked *off by default* show what turning it **on** costs, and
sliders show the cost per step. "none" means that budget does not move.

| Setting | Bank 0 | WRAM | Banked ROM |
|---|---|---|---|
| Collision model: Origin point | none | none | **1,574 B** |
| Collision model: Triangle | none | none | **1,779 B** |
| Collision model: Bounding box | none | none | **1,976 B** |
| Enable slope collision *(off by default, so this is the cost of turning it on)* | none | +1 B | +1,629 B |
| Enable tile collision override *(off by default, so this is the cost of turning it on)* | none | +1 B | +504 B |
| Max actors *(slider 1–21, default 21)* | none | 67 B/step | 31.45 B/step |
| Max behavior slots *(slider 1–15, default 8)* | none | 8 B/step | none |
| Max moving platforms *(slider 1–8, default 2)* | none | 11 B/step | none |
| Component: Gravity | none | none | **308 B** |
| Topdown Z axis *(off by default, so this is the cost of turning it on)* | +91 B | +107 B | +1,167 B |
| Component: Move horizontally | none | none | **5,735 B** |
| Component: Move vertically | none | none | **4,329 B** |
| Component: Turn at ledges | none | none | **1,947 B** |
| Component: Turn at walls | none | none | **54 B** |
| Component: Bounce on floor/ceiling | none | none | **208 B** |
| Component: Parent actors / moving platforms | none | **150 B** | **2,101 B** |
| Parenting mode → *Static parenting (Fast)* | none | -84 B | -412 B |
| Parenting mode → *Inherit first parent velocity (Slower)* | none | -80 B | -158 B |
| Platforms attach the player only *(off by default, so this is the cost of turning it on)* | none | none | +25 B |
| Component: Collide with other actors | none | none | **1,111 B** |
| Component: Trigger other actors' On Hit | none | none | **706 B** |
| Component: Actors activate triggers | none | **21 B** | **505 B** |
| Component: Animation handling | none | none | **419 B** |
| Events: Actor state changed | none | none | **131 B** |
| Events: Tile collision | none | none | **776 B** |
| Events: Tile enter | none | none | **118 B** |
| Tile enter grid → *16x16 tiles* | none | none | +8 B |
| Events: Actor activated / deactivated | none | **10 B** | **193 B** |
| Tools: Iterate actors in area | none | none | **884 B** |
| Tools: Get / Set extended actor properties | none | none | **1,432 B** |
| Tools: Force trigger actor script | none | none | **395 B** |
| Tools: Get actor at point | none | none | **376 B** |
| VM: Wait for collision | none | none | **1,142 B** |
| VM: Wait for actor in range | none | none | **431 B** |
| VM: Wait for actor state | none | none | **134 B** |
| VM motion: Chase actor | none | none | **855 B** |
| VM motion: Move to position by velocity | none | none | **2,309 B** |
| VM motion: Crawl step | none | none | **2,268 B** |

Turning off every on-by-default switch above frees **181 B** of WRAM, **34,196 B** of banked ROM. That is the
span between the plugin at its fullest and stripped to nothing, so treat it as a
ceiling. You keep whatever your game actually uses.

- **Max actors**: going from 1 to 21 moves WRAM by +1,340 B, banked ROM by +629 B.
- **Max behavior slots**: going from 1 to 15 moves WRAM by +112 B.
- **Max moving platforms**: going from 1 to 8 moves WRAM by +77 B.

- **Parenting mode** only applies when *Component: Parent actors / moving platforms* is enabled.
- **Platforms attach the player only** only applies when *Component: Parent actors / moving platforms* is enabled.
- **Tile enter grid** only applies when *Events: Tile enter* is enabled.

<details><summary>How these were measured</summary>

GB Studio 4.3.0-e1. This plugin's engine code was compiled with the toolchain and
flags GB Studio itself uses, and the size of each part of the result was read back and
sorted into the three budgets: the fixed bank 0, work RAM, and switchable ROM banks.

Two caveats. Only this plugin's own engine sources are measured, so a setting that also
changes a shared data structure can move a few more bytes elsewhere. And each setting is
toggled on its own, so a few measure slightly *negative* when enabling their code lets
the compiler drop a fallback path, and a setting that gates other settings shows only
its own contribution.

</details>
<!-- SETTINGCOST:END -->

## Memory Footprint

Measured against the stock GB Studio **4.3.0-e1** engine at default engine settings, report of 2026-08-13. Figures are the difference against a stock project: a file that replaces a stock engine file counts only the change, which is why a plugin can come out negative. Each event you use also compiles a few bytes of script into your project, on top of the fixed cost below.

| Budget | Cost |
|---|---|
| Bank 0 (HOME) | 0 bytes |
| WRAM | +381 bytes |
| Banked ROM | +22,377 bytes |

- **Bank 0:** nothing. Everything the plugin adds is compiled into a switchable ROM bank.
- **WRAM:** 381 bytes at the default settings. Almost all the plugin's cost is here, and it is the budget worth watching. See the breakdown below.
- **Banked ROM:** 22,377 bytes with the default components on. Nearly all of it is optional, and components you do not use switch off one at a time. The two large default-off ones, Topdown Z axis and slope collision, add 1,167 and 1,629 bytes when switched on. See [What each engine setting costs](#what-each-engine-setting-costs), where turning off every on-by-default switch frees 34,196 bytes of banked ROM and 181 bytes of memory.
- **Engine WRAM headroom:** a stock GB Studio 4.3.0 project leaves about **854 bytes** of WRAM free (the engine has 7,776 bytes to work with and uses 6,922 of them). With this plugin installed roughly **473 bytes** remain. Adding more global variables to your project does not change that figure, because script memory is a fixed 3,584 byte block at stock engine settings.
- **SRAM:** not used. Save slots and cartridge requirements are unaffected.

### Where the WRAM goes

How much the plugin uses depends on which components are on and where the sliders sit.
Per-actor costs are multiplied by **Max actors**, 21 by default, counting both active and
inactive slots. The rows below assume that default. Lowering it scales every per-actor row
down and shrinks the engine's own actor array on top of that, at 60 to 71 bytes per slot.

| What | Size | Present when |
|---|---|---|
| Behaviour table | 8 bytes per slot plus one, so **72 B** at 8 slots and **128 B** at 15 | always |
| Core globals (event fields, callback table, scratch) | **44 B** | always |
| Per actor: behaviour slot and state together, plus X and Y velocity | 3 bytes each, **63 B** | always |
| Per actor: its own index | 1 byte each, **21 B** | always |
| Per actor: parent | 2 bytes each, **42 B** | **Parent actors** |
| Platform cache | 11 bytes per platform, so **22 B** at 2 and **88 B** at 8 | **Parent actors** |
| Parent flag and counter | **2 B** | **Parent actors** |
| Per actor: position snapshot | 4 bytes each, **84 B**, plus 2 each again, **42 B**, with the Z axis | **Parent actors** with parenting mode **Apply all parents positions delta** |
| Player position snapshot | 4 bytes, or 6 with the Z axis | **Parent actors** with parenting mode **Inherit first parent velocity** |
| Per actor: Z position and Z velocity | 3 bytes each, **63 B** | **Topdown Z axis** |
| Z working space | **2 B** | **Topdown Z axis** |
| Slope working space | **1 B** | **Slope collision**, with the triangle or bounding box model |
| Per actor: last trigger | 1 byte each, **21 B** | **Actors activate triggers** |

These rows account for roughly 371 of the measured 381 bytes at the default settings, which
are Parent actors on, delta parenting mode, Z axis off, slope off, triggers on, 8 behaviour
slots, 2 platforms and 21 actors. The rest is alignment and working space the table does
not itemise. Turning everything on, meaning all components, the Z axis, slope, 15 behaviour
slots and 8 platforms, lands near **600 B**, the plugin's maximum. Stripping every optional
component out lands near **200 B**.

Even the maximum fits in a stock project's spare memory, but it leaves very little for
anything else. Choosing the static or velocity parenting mode instead of delta drops the
per-actor position snapshot, 84 bytes, or 126 with the Z axis. The biggest single lever is
**Max actors**: each slot you cut frees a whole actor, 60 to 71 bytes, plus the per-actor
rows above.

---

<!-- BANK0:BEGIN -->
## Bank 0 (HOME) Usage

Bank 0 is the 16 KB fixed ROM bank shared by the GB Studio engine core, the
interrupt handlers and the GBDK runtime. Extra banked ROM is cheap to add,
bank 0 is not, so bank 0 is usually the first thing a project runs out of.

| | Bytes |
|---|---|
| Bank 0 used by this plugin | **0** |

**This plugin costs nothing in bank 0.** Everything it adds is compiled into a
switchable ROM bank.
<!-- BANK0:END -->

## Changelog

Grouped by the date each change was merged into the official
[gb-studio-plugins](https://github.com/gb-studio-dev/gb-studio-plugins) repository.

Only bug fixes, new features and feature changes are listed. Engine version
bumps, patch regeneration, packaging fixes and documentation edits are omitted.

### 2026-08-09

- Added a per-behaviour **Tile Collision Override** to Define Actor Behavior, which replaces
  what every collision test looks for when set, so a behaviour can react to a fixed set of
  tile values whichever way it is moving. Left out of the build unless the new **Enable tile
  collision override** setting is ticked.
- **Moved out to the new CollisionExPlugin**: the player tile collision override and the
  **Get Tile Collision** event. Install CollisionExPlugin to keep using them. Existing
  projects pick them straight back up. The per-scene-type collision swatches stay here as
  well as there, declared identically in both, so this plugin's own per-behaviour override
  has its values paintable with nothing else installed.

- Added the spare collision values to every scene type's swatches as **Extra** entries, one
  per value that scene type leaves free: 15 in Top Down, Shmup and Point and Click, 7 in
  Adventure, the previously unreachable highest value in Platformer, and the four directions
  in Point and Click. Ladder and the six slopes stay Platformer only. See
  [Painting the extra collision values](#painting-the-extra-collision-values).

### 2026-08-07

- Added more engine settings, so unused features can be left out of the build to save ROM.

### 2026-08-06

- Added a maximum actor setting.
- Bit-packed the actor behavior and actor state.
- Normalised the unit field of the Iterate Actor event.

### 2026-08-03

- Added activation events, actor iteration, extra actor property getters and setters, and the ability to force-trigger actor scripts.

### 2026-08-02

- Added getter events for actor velocity.

### 2026-07-29

- Reverted the removal of the triangle collision mode.

### 2026-07-28

- Optimised the "Wait for actor in range" and "Wait for actor state" events.
- Added by-actor-index variants of the events.

### 2026-07-27

- Actors can now trigger another actor's onHit script, and can trigger triggers.
- Added different parenting settings, and engine-setting guards on the events.
- New Z axis physics, and a platform behavior.
- Refactored linked actors for parent actors, and added a batch of actor motion events.
- Collision type is now configurable per actor behavior, and can be unchecked in the settings to remove its ROM usage.
- Fixes for the crawler, the chase-actor event, the top-down platform behavior and a batch of other bugs.

### 2026-07-03

- Initial release.
- Same-day fixes: a state flicker, a narrower velocity value, and a wider calculation for bounce.
