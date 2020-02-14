# New state controllers

## Loadfile
```ini
[State Test]
type = LoadFile
trigger1 = time = 10
savedata = var
path = "kfm.gob"
```
Loads the specified data and overrides the data of the execution character.  
Note that all the data before reading will disappear.  

Specify the data to be read by savedata from var, fvar, or map. An error occurs if you make a mistake in the path.  
Specify the path of the file to be read in path (Relative to the character folder)

## MapSet
```ini
[State Test]
type = mapset
trigger1 =! time
map = "birthyear"
value = 1987
```
```ini
map = "Key map name" (string)
value = number to enter into the map (integer)
```
A map can be set in the state controller.  
It can be used to change a number that has already been set via character's DEF file or to set a new map.

## MatchRestart
````ini
[State Test]
type = MatchRestart
trigger1 = time = 10
p1def = "kfm.def"
p2def = "kfm.def"
Stagedef = "stage0.def"
reload = 1, 1
````
Reset the round and resume. (Same effect as F4 of debug key)

If Reload is set to 1, the file is reloaded and the round is restarted from the beginning.  
(Same effect as Shift + F4 debug key)

Reload 1 item specifies whether to reload P1 and 2 item whether P2 is reloaded.  
If all are 0, the round is reset without reloading.

If the path of the def file is specified with P1def, P2def, and Stagedef, the file is read when reloading.  
The path at that time is based on the execution folder character.

## Savefile
```ini
[State Test]
type = SaveFile
trigger1 = time = 10
savedata = var
path = "kfm.gob"
```
Put specified data together and save it as binary.  
It uses gob, which is a serialized format for Go language, as the storage format.

Specify the data saved by savedata as var, fvar, or map.  
All characters specified by the character or helper who executed the function are stored at that time.

Specify the save destination file path by path (execution character standard).  
Can use any extension (.gob is recomneded)

## ScoreAdd
Adds the specified amount of points to P1 current score counter.

>Required parameters:
value = add_count (float)
add_count specifies the number of score points to add to the P1 current score counter.
Optional parameters:
none
Example:
````ini
[State Test]
type = ScoreAdd
trigger1 = AnimElem = 21
value = 100
````

## TargetScoreAdd
Adds the specified amount of points to targets' current score counter.

>Required parameters:
value = add_amt (int)
add_amt is added toe ach target's current score counter.
Optional parameters:
ID = target_id (int)
Specifies the desired target ID to affect. Only targets with this target ID will be affected. Defaults to -1 (affects all targets.)
Example:
none

# Changes to state controllers

## RedirectID *(all sctrls)*

Usable all state controllers. 
RedirectID is an optional parameter that changes the executor of the statedef to a specified PlayerID character.

It makes possible to interfere with the target without taking the target,  
so can easily implement the behaviour of a so-called persistent target.  

Originally created to reproduce poisons that reduce life without touching the opponent.

The following stacons do not operate for the convenience of processing that is effective only in the execution frame.

* Posfreeze
* Trans
* Part of Assertspecial (Screenbound, Playerpush, Angledraw, Offset effect exits when executed after the target ID)

## Assertspecial parameters

### RoundNotSkip

Parameter specified in the Assertspecial flag.  
During execution, you can no longer skip the intro and victory pose by pressing a button.

## Helper parameters

### ExtendsMap

When set to 1, the parent map is inherited by Helper.

## Hitdef parameters

### Score

```ini
score = p1score, p2score (float, float)
```

This optional HitDef parameter determines the score value added to p1 and p2 score count.

### TeamSide

Makes the Hitdef be treated as an attack from the Teamside you specify (similar to the trigger of Teamside).

## Projectile parameters

### ProjAngle

Specifies the angle to rotate the Projectile animation.

## SelfState parameters

### ReadPlayerID

Change to the state of the character with the specified Player ID.  
If successful, it would take the character with the specified PlayerID to the selected state.

# New triggers

## ComboDamage
Returns the total damage number player's attacks have dealt to one or more opponents in the current combo. 
This value is valid as long as the combo count stays above 0, otherwise it returns 0 too.

## GameMode
Returns current game mode name.  
Supports following arguments:
* arcade
* versus
* teamCoop
* survival
* survivalCoop
* storyMode
* timeAttack
* training
* watch
* freeBattle
* timeChallenge
* scoreChallenge
* vs100Kumite
* bossRush
* trials
* randomTest
* tournament
* netplayVersus
* netplayTeamCoop
* netplaySurvivalCoop
* demo
* (And any other game mode added by external modules)

## MajorVersion
Returns 1 if mugenversion in the def file is 1.0 or higher.

## Map
```ini
trigger1 = map (birthyear)
```
Use the name of the map you want to recognize in parentheses.  
For example, a character with the above map will return map (birthyear) as a value set in character DEF file or via MapSet state controller.  
If nothing is set, 0 is returned.

## P5Name, P6Name, P7Name, P8Name
Same as P1Name-P4Name, except that these return the name of other team members, if present.  
If there is no such opponent, then it returns 0 no matter what name is specified.  
Similarly, P5Name != "name" will return 1 no matter what name is specified.

## RatioLevel
Returns the character's ratio level: from 1 to 4, if the level is set, otherwise it returns 0.

## ScoreCurrent
Returns the score points gained in this round by this character.

## ScoreRound
Returns the score points gained in this round by all team members.

## ScoreTotal
Returns the total score points value.  
Takes into account all team members, previous rounds and previous matches since the start of this game mode.

## SelfStateNoExist
```ini
trigger1 = Selfstatenoexist(3000)
```
Returns 1 if there is a Statedef with the specified number. Otherwise it returns 0.  
Use the Statedef number you want to recognize in parentheses.

## StageBackEdge
Returns the distance to the stage edge behind you.

## StageFrontEdge
Returns the distance to the stage edge in front of you.

## TimeLeft
Returns the amount of clock ticks until time over. (-1 if time is disabled)

## TimeRound
Returns the amount of clock ticks since the battle began. (0 if time is disabled)

## TimeTotal
Returns the total number of clock ticks that have elapsed so far.  
Takes into account previous rounds and matches since the start of this game mode.

# Changes to triggers

## AiLevelF

In Ikemen GO the AI level can be a float value.  
``AiLevel`` still returns an integer (For compatibility reasons)  
``AiLevelF`` returns the full float32 number.

## TeamMode = Tag

Now Teammode can also return "Tag"

```ini
trigger1 = TeamMode = Tag
```

## Win *(more win types support)*

Win sctrl can be now suffixed also with "Normal", "Special", "Hyper", "Cheese", "Throw", "Suicide", or "Teammate" to return true only when the round has been won by a normal / special / hyper attack, while blocking, by normal throw, by committing suicide (e.g. F1/ctrl+F1), or by being defeated by your own team partner, respectively.

# Character DEF features

## [Info]

### LifebarName
Name of character to display on lifebar (DisplayName is used by default, if LifebarName is not specified)

### Portraitscale
Specify the display magnification of the portrait to be written to Info (Localcoord-compliant display magnification is overwritten)

## [Map]

So-called associative array.  
A character string and an integer value can be linked and set for each character.  
In addition to being used as a variable, you can refer to the opponent, so you can set an attribute name and use it as a tag, or use it as a flag for a specific technique.

Note that spaces cannot be used in map names.

As an example, a map can be set by adding the following description to the character def file.

```ini
[Map]
Ryu = 1
Streetfighter = 1
man = 1
birthyear = 1964
Japan = 1
Ansatsuken = 1
```

Set an integer value with = to the name of the key map (string). If you have this map, from top to bottom

* Is Ryu
* Is from Street fighter
* Is a man
* Was born in 1964
* Is from Japan
* Uses Ansatsuken
* It can be recognized from the other party that it is a character

The map can be recognized by a `map` trigger and its value can be modified or set by `mapset` state controller.

# Stage features

## Background definition

### AutoResizeParallax
BG layer parameter. Specifies whether to automatically correct the parallax size by IKEMEN when zooming out. 1 if omitted.  
By specifying Zoomdelta after setting this to 0, you can reproduce the same behavior as when parallax zoomed out with MUGEN 1.1.

### ZoomScaleDelta
BG layer parameter. Zoomdelta can be reverse-corrected. The main use is to reverse the correction of the image ratio when zooming out.  
It is also possible to read two values, x and y, and omit each and apply reverse correction to only one of them.

### XBottomZoomDelta
BG layer parameter. Specifies the X scale reduction ratio of the bottom of the image when zooming out.  1 if omitted.  
Does not work unless Autoresizeparallax is 1. Measures against the phenomenon where the X scale on the bottom becomes abnormally small and freezes when it is severely zoomed out on a stage using 3D parallax.  
Since this phenomenon is a correct operation in the specification, a new parameter has been added to enable countermeasures by description.

## [Info]

### AttachedChar
The character with the specified path appears as the character on the stage side.  
Teamside hits 3 and the attack hits both the 1P side and the 2P side.  
The main use is to allow stages to realize functions that cannot be implemented with stage def  file alone.

## [Music]

### bgmusic.alt
Like bgmusic but refers to track that should trigger after first round.  
This feature can be expanded via select.def musicalt character and stage parameters.

Optional adjustments:
* `bgmtrigger.alt`: 0 = music triggers in any round other then the first one, 1 = music limited to final round
* `bgmloopstart.alt`
* `bgmloopend.alt`
* `bgmvalume.alt`

### bgmusic.life
Like bgmusic but refers to track that should trigger when the character's life reaches certain percentage value.  
This feature can be expanded via select.def musiclife character and stage parameters.

Optional adjustments:
* `bgmratio.life`: percentage of life that should trigger bgmusic.life track (30% by default)
* `bgmtrigger.life`: 0 = music triggers only when character is at risk of being eliminated (there won't be next round when he/she lose), 1 = music triggers in all rounds
* `bgmloopstart.life`
* `bgmloopend.life`
* `bgmvalume.life`

### bgmusic.victory
Like bgmusic but refers to track that should trigger right after the final round K.O. and continue throughout the victory screen.  
This feature can be expanded via select.def musicvictory character and stage parameters.

Optional adjustments:
* `bgmloopstart.victory`
* `bgmloopend.victory`
* `bgmvalume.victory`

# Lifebar features

## Changes to existing sections

### [Round]

#### Default sound for round start
In Mugen `round.default.snd` assignment didn't work at all.  
In Ikemen GO it will trigger once there are no more valid 'roundX.snd' sound assignments that match the current round number.

#### Final round element
If exists, `round.final.` assignment will trigger in the final round instead of 'roundX.' assignment.

####  Powerbar sound assignment for each player
`levelX.snd` parameter from [Powerbar] section now supports `pX.` prefix in order to optionally differentiate sounds among players (or to disable them for particular player) by assigning dummy sound entry).

####  Win type events
Following win type events are supported:
- `n`: win by normal attack
- `s`: win by special attack
- `h`: win by hyper attack
- `c`: win by cheese (defeated when blocking)
- `t`: win by time over
- `throw`: win by normal throw
- `suicide`: win by suicide
- `teammate`: being defeated by your own teammate
- `perfect`: perfect round

Use p1 or p2 prefix, depending on winning team, followed by win type event name, followed by usual parameters:
- `pos`
- `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
- `text`: followed by usual suffixes to control font, displayed string, and layout settings
- `time`: how many ticks since KO until text/bg should be rendered
- `displaytime`: how long to render text/bg
- `snd`: sound to play
- `sndtime`: how many ticks since KO until snd should play

*Example assignments:*
`p1.n.bg.offset = 160, 70`
`p1.perfect.text.text = Perfect!`

### [Lifebar] *(all variants, including new ones for tag and larger teams)*

#### Lifebar changing colour depending on health
`pX.front.spr` / `pX.front.anim` can store additional value in the name e.g. pX.front90.spr, which is used to swap the current front spr / animation to this one, if player's life matches the percentage value. There can be multiple frontX spr/anim assignments (no hard limits).

### [Simul Face]

#### Up to 8 faces for simul mode
Support for `p5`, `p6`, `p7`, `p8` parameters assignment in existing [Simul Face] section.

### [Simul Name]

#### Up to 8 names for simul mode

Support for `p5`, `p6`, `p7`, `p8` parameters assignment in existing [Simul Name] section.

## New lifebar DEF file sections

### [AILevel]

Controls score counter element rendering (used by default in modes like Arcade, Versus, Score Challenge).  
Supported parameters:

- `pX.pos`
- `pX.bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
- `pX.text`: followed by usual suffixes to control font, displayed string, and layout settings
  `pX.text.text` element that adjusts the displayed string, accepts following variables:
   `%s` = AI level value (from 1 to 8), `%p`= AI level displayed as percentage of the max value

where `pX` is p1 and/or p2, depending on which side should have AI Level value rendered.

### [Challenger]

"Here Comes A New Challenger"

Controls what should happen when the current arcade match is interrupted by player 2 pressing start button.  
Supported parameters:
- `pos`: x, y coordinates
- `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
- `text`: followed by usual suffixes to control font, displayed string, and layout settings
- `time`: how many ticks since Challenger element is active until text/bg should be rendered
- `displaytime`: how long to render text/bg
- `snd`: sound to play
- `sndtime`: how many ticks since Challenger element is active until snd should play
- `over.pause` (ticks to wait before characters and background is paused)
- `over.time` (ticks to wait before round ends)

### [Match]

Controls match number element rendering (used by default in modes like Survival, VS 100 Kumite, Boss Rush).  
Supported parameters:
- `pos`: x, y coordinates
- `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
- `text`: followed by usual suffixes to control font, displayed string, and layout settings
 `text.text` element that adjusts the displayed string, accepts following variables:
 `%s` = match number

### [Mode]

Allows to render lifebar element that should be unique for particular game mode.  
Supported parameters:
- `modeName.pos`: x, y coordinates
- `modeName.bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
- `modeName.text`: followed by usual suffixes to control font, displayed string, and layout settings

where `modeName` is a game mode prefix - currently supported prefixes are listed below.

### [Ratio]

Controls ratio mode icons rendering (visible only when ratio team mode is selected).  
Supported parameters:

- `pX.pos`: x, y coordinates
- `pX.levelY`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)

where: `pX` is p1 or p2 and `levelY` refers to ratio level (level1, level2, level3, level4)

### [Score]

Controls score counter element rendering (used by default in modes like Arcade, Versus, Score Challenge).  
Supported parameters:

- `pX.pos`: x, y coordinates
- `pX.bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
- `pX.text`: followed by usual suffixes to control font, displayed string, and layout settings
  `pX.text.text` element that adjusts the displayed string, accepts following variables:
   `%s` = score value

where `pX` is p1 and/or p2, depending on which side should have their score value rendered.

- `format.integer.pad`: integer left padding (leading zeros)
- `format.integer.separator`: what symbol should be used as thousands separator (none by default)
- `format.decimal.places`: to how many decimal places should the score be rounded to (0 means no decimal point will be shown at all, even if score is added with floating point)
- `format.decimal.separator`: what symbol should be used to separate decimal points of the value

### [Simul_3P Lifebar]

Lifebar layout for simul team mode consisting of 3 players, replacing [Simul Lifebar], if present.

### [Simul_4P Lifebar]

Lifebar layout for simul team mode consisting of 4 players, replacing [Simul Lifebar], if present.

### [Simul Powerbar]

Powerbar layout for simul team mode, replacing [Powerbar], if present.

### [Simul_3P Powerbar]

Powerbar layout for simul team mode consisting of 3 players, replacing [Simul Powerbar], if present.

### [Simul_4P Powerbar]

Powerbar layout for simul team mode consisting of 4 players, replacing [Simul Powerbar], if present.

### [Tag Face]

Face layout for tag team mode, replacing [Face], if present.

### [Tag Lifebar]

Lifebar layout for tag team mode, replacing [Lifebar], if present.

### [Tag_3P Lifebar]

Lifebar layout for tag team mode consisting of 3 players, replacing [Tag Lifebar], if present.

### [Tag_4P Lifebar]

Lifebar layout for tag team mode consisting of 4 players, replacing [Tag Lifebar], if present.

### [Tag Name]

Name layout for tag team mode, replacing [Name], if present.

### [Tag Powerbar]

Powerbar layout for tag team mode, replacing [Powerbar], if present.

### [Turns Powerbar]

Powerbar layout for turns team mode, replacing [Powerbar], if present.

### [Timer]

Controls timer element rendering (used by default in modes like Time Attack and Time Challenge).  
Supported parameters:

- `pos`: x, y coordinates
- `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
- `text`: followed by usual suffixes to control font, displayed string, and layout settings
  `text.text` element that adjusts the displayed string, accepts following variables:
   `%m` = minutes, `%s` = seconds, `%x` = milliseconds

# Motif features

## New parameters

There are MANY new motif parameters, but these won't be documented until the engine stabilize feature-wise.  
Until then everything related to these parameter may change without notice.

## Disabling elements, adjusting order

All `itemname` elements can be disabled by adding thier respective parameter without value assignment in screenpack DEF file.  
Order in which menu items are displayed can be changed by adjusting itemname order in the screenpack.

For backward compatibility sake all new game and team modes added by Ikemen GO use empty itemname by default (which means they awon't be rendered at all, unless motif creator add thier respective itemnames into screenpack DEF file).

## Grouping elements, submenus

Ikemen GO introduced flexible submenu grouping system for main menu items (fully backward compatible with mugen screenpacks).  
General syntax for handling modes looks as follows:
``` ini
menu.itemname.optional_submenus.item = "displayed text"`
```
where:
* `optional_submenus`: combination of 1 or more strings, separated by dots, where each of them refers to additional level of nested menus.

For example *menu.itemname.menuextras = "EXTRAS"* means we're displaying EXTRAS option on the screen (in this case right on the main menu) that opens up additional submenu with items using *menuextras* as a prefix, e.g. *menu.itemname.menuextras.freebattle*
* `item`: strings used to start modes and control menus. Following item names are reserved by the engine:
  * `arcade`: Arcade Mode
  * `versus`: Versus Mode
  * `teamarcade`: Team Arcade
  * `teamversus`: Team Versus
  * `teamcoop`: Team Cooperative
  * `survival`: Survival
  * `survivalcoop`: Survival Cooperative
  * `storymode`: Story Mode (reserved, not implemented yet)
  * `timeattack`: Time Attack
  * `training`: Training Mode
  * `watch`: Watch Mode
  * `options`: Options
  * `exit`: Exit the game
  * `back`: Back to previous menu
  * `freebattle`: Free Battle (Quick Match)
  * `timechallenge`: Time Challenge (reserved, not implemented yet)
  * `scorechallenge`: Score Challenge (reserved, not implemented yet)
  * `vs100kumite`: VS 100 Kumite
  * `bossrush`: Boss Rush
  * `trials`: Trials Mode (reserved, not implemented yet)
  * `records`: Overall score records (reserved, not implemented yet)
  * `ranking`: Rankings/leaderboards data (reserved, not implemented yet)
  * `replay`: Replay
  * `randomtest`: Random AI Battles
  * `tournament32`: Tournament Mode starting from round of 32 (reserved)
  * `tournament16`: Tournament Mode starting from round of 16 (reserved)
  * `tournament8`: Tournament Mode starting from quarterfinals (reserved)
  * `joinadd`: New IP Address
  * `serverhost`: Host Game
  * `serverjoin`: Join Game (reserved submenu)
  * `connect`: start items appended to serverjoin submenu (with 'ip_' prefix)
  * `server`: special submenu, opened automatically by serverhost/serverjoin 
  * `netplayversus`: Online Versus
  * `netplayteamcoop`: Online Cooperative
  * `netplaysurvivalcoop`: Online Survival
  * `bonusgames`: Bonus Games (reserved submenu)
  * `bonus`: start items appended to bonusgames submenu (with 'bonus_' prefix)

Order in which menu items will show up on the screen depends on their order in screenpack DEF file.  
Submenus should be declared before parameters referring to items nested inside those menus.  
Itemnames added via external modules also work with this system.

## Select.def parameters and options

Refer to default select.def file distributed with engine for details and guides regarding new character and stage parameters, as well as new modes options that can be set via select.def.

# Misc. Info

## About ZoomDelta on stage
Two items of Zoomdelta are not read by MUGEN1.1, but here they are processed as Zoomdelta in the Y direction.  
If omitted, the same value as 1 item is entered and the same processing as MUGEN1.1 is performed.

## About BGctrl SinY and SinX
MUGEN1.1 has a bug that BGctrl's SinY and SinX ignore the looptime of BGCtrlDef.  
Therefore, in IKEMEN GO, the movement of SinY and SinX on the stage assuming MUGEN 1.1 may be strange.  
This can be dealt with by combining the BGCtrlDef looptime and the SinY or SinX Value 2 items (cycle).

## About Explod XAngle and YAngle
In MUGEN1.1, if this is used, the viewing angle works slightly, so the image is arbitrarily distorted depending on the position,
but IKEMEN GO does not have this distortion because it is drawn in orthographic projection.  
At the moment, we can't confirm the character that makes the effect strange by eliminating this distortion,
and I think that it is better to use this specification because I think it is easier for the producer to make it without distortion.

## Reasons for not handling BoundHigh fluctuation processing by ZoomOut
In MUGEN 1.1, boundright and boundleft fluctuate depending on the value of Zoomout, so IkemenGO also has a corresponding process.

Similarly, the boundhigh also changes depending on the zoomout value.  
However, in the case of the boundhigh, the correction process is not performed because the value to be corrected is not constant depending on the stage.
The reason why this value to be corrected is not constant is because the zoomdelta of the background layer that determines
the boundbound high of the stage differs depending on the stage.

In boundright and boundleft, there is almost always a background layer with a reference zoomdelta of 1,
so the value that shifts due to the zoomout is constant regardless of the stage.

On the other hand, boundhigh has a zoomdelta of the layer corresponding to the upper limit of the background that determines it 0.2 if it does not scroll so much, or 1 in the case of a single picture stage.
In this case, the correction value is smaller in the stage where the zoomdelta is 0.2 than in the stage where the zoomdelta is 1.

And just read def to determine which layer determines the boundhigh (zoomdelta is not necessarily the smallest layer).
Therefore, the boundhigh gap cannot be corrected automatically.

This is not a problem in MUGEN 1.1 because there is a bug that will not reach the stage display limit unless zoomed out maximum.  
And since boundhigh may be set according to this, the value to be corrected by the stage is not constant.
There are also a number of producers who ignore the 1.1 zoom-out bug and set boundhigh.  
In this case, no correction is performed as intended by the autor.

## Save files

Configuration, game stats and replays are stored in save directory.