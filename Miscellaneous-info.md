# <a name="arcs">Arcade Paths / Story Mode</a>

By default mugen and ikemen go offers rather simplistic classic arcade mode. While this system allows one to recreate more traditional fighting game arcade mode paths like SF2's, Mugen's flexibility isn't really reflected in this - arcade mode restricts you to either only single opponent, simul/tag teams or turn-based teams and allows very limited customization via select.def character parameters and maxmatches settings.

This feature offers similar functionality but with much greater flexibility, allowing you to write arcade/story mode logic yourself, using [Lua](Miscellaneous-Info/#lua) programming language. This section explains how to implement:
- Arcade Paths (Arcade/Team Arcade mode customized on per character basis, for e.g. with rival matches, Simul battles mixed alongside Single, more storyboards, hidden bosses, branching paths etc.)
- Story Mode Arcs (selectable from main menu as part of Story Mode, e.g. cinematic stories where author decides exactly who the player fights as in each match, against who, with multiple storyboards displayed along the way) 

Examples below discuss designing custom arcade paths, but the only practical difference between arcade paths and story mode arcs is the fact that the latter doesn't use select screen (so there is no default p1 character, team mode, team size and swapping character after continue - which means you need to assign `launchFight` (which is [pre-made Lua function](Miscellaneous-Info/#arcs_functions) that simplifies mode logic implementation) arguments for p1 side, just like you do for p2, without relying on default values).

In-game functionality wise, this feature makes front ends like [Mugen Story Mode](https://mugen.fandom.com/wiki/Mugen_Story_Mode) obsolete.

## <a name="arcs_basics">Basics</a>

Custom arcade paths can be assigned via character's DEF file [Arcade] section (path file relative to folder of character) and/or as select.def character's parameter (path file relative to game folder), using this format:
```ini
arcadepath = path_to_lua_file
ratiopath = path_to_lua_file
```

`ratiopath` parameter is assigned if p2 team mode has been set to *ratio* (select.def *arcade.ratiomatches* settings, if not set), for other p2 team modes `arcadepath` parameter is used instead (or select.def *arcade.maxmatches* / *team.maxmatches* settings, if parameter is not set).

Story mode arcs can be assigned via select.def, under *[StoryMode]* section. Refer to select.def distributed with engine for more information.

Let's start with a simple arcade path that replicates default mugen arcade *maxmatches* ordering priority system. If you're not already familiar with how arcade mode works in mugen, refer to comments in select.def distributed with the engine.

```lua
launchStoryboard('chars/kfm/intro.def')
for i = 1, 6 do
	if not launchFight{} then return end
end
if not launchFight{order = 2} then return end
if not launchFight{order = 3} then return end
launchStoryboard('chars/kfm/ending.def')
```

The example above works as follows. First we're starting intro storyboard via premade function called `launchStoryboard`, than we're fighting against 6 enemies with default settings (random selection from  characters pool with order 1, random stage and so forth), followed by matches against opponents with order = 2 and order = 3. The custom arcade path is concluded with ending storyboard.

Let's say we want the final fight to be against secret boss, but only if player has won all rounds along the way (match against order = 3 character otherwise). In such case the code can look for example like this:
```lua
if consecutivewins() == 7 then
	if not launchFight{p2char = {"SuaveDude"}} then return end
else
	if not launchFight{order = 3} then return end
end
```

For more complicated conditions that can't be easily read post-match (like amount of perfect rounds etc.), you may need to either save this data during game to character variables/maps (so that it can be later read via `var` / `fvar` / `map` ["triggers"](Miscellaneous-Info/#lua_triggers)) or run actual lua code during fight to dynamically store everything you need (see `lua` argument of launchFight function below).

Above example implementation, while functional, still needs few more additions to make it work reliably in all situations.
1. Let's say SuaveDude has the same order number as the rest of characters (which makes him valid for random selection like any other character with this order). Usually we don't want rival character to be a possible random opponent. This can be solved by using launchFight function `exclude = {list of characters to exclude}` argument.
2. Another problem is a situation when character can be changed on continue (at the same time swapping current Lua arcade path with another one). Additional `matchno()` trigger precautions are needed to ensure that we won't display the intro storyboard or fights that we've cleared already, when the new Lua file associated with particular character is read from the beginning.
3. `return` can be used at any point of the script execution, which ends the current script run. In order to mark that there are no more matches left (so that the mode should be considered "cleared") add `setMatchNo(-1)` call before returning (usually at the end of your script, since that's the natural place where basic path without branching is concluded). Only doing so will trigger end credits display as well as hiscores appending.

As a reference here is an example of code that recreates Street Fighter Alpha 3 arcade path, where Karin fights against random enemies (that are not bosses or her rivals), 2 rival matches in fifth and ninth fight, forced simul match against 2 characters at the same time, and final battle against defined boss. It will work correctly regardless of what team mode we've selected for p1 and p2 at the start and we can continue arcade progress even if the previous character has been switched to Karin at the middle of arcade run. Rival stages are not assigned in this example since we're assuming that they are already associated with particular characters via select.def parameters.
```lua
if matchno() == 1 and not continue() then
	launchStoryboard('chars/Karin/intro.def')
end

for i = matchno(), 4 do
    if not launchFight{exclude = {"Blanka", "Sakura", "Juni", "Juli", "Final Bison"}} then return end
end

if matchno() == 5 then
	if not launchFight{p2char = {"Blanka"}} then return end
end

for i = matchno(), 8 do
    if not launchFight{exclude = {"Sakura", "Juni", "Juli", "Final Bison"}} then return end
end

if matchno() == 9 then
	local ok = launchFight{
		p2char = {"Sakura"},
		exclude = {"Juni", "Juli", "Final Bison"}, --since we're not forcing single mode
	}
	if not ok then return end
end

if matchno() == 10 then
	local ok = launchFight{
		p2char = {"Juni", "Juli"},
		p2numchars = 2, --prevents appending additional chars in case of larger default team size
		p2teammode = "simul",
	}
	if not ok then return end
end

local ok = launchFight{
	p2char = {"Final Bison"},
	p2teammode = "single",
}
if not ok then return end

launchStoryboard('chars/Karin/ending.def')

setMatchNo(-1)
```

While this may seem overwhelming at first, keep in mind that usually your code can be reused among different characters with very little changes. For example adopting above Karin arcade path to [every other SFA3 character](https://streetfighter.fandom.com/wiki/List_of_rival_battles#Street_Fighter_Alpha_3) is a matter of changing rival names and in some cases removing or swapping Juni/Juli fight with Balrog (so it's not much work at all)

Once you familiarize yourself with pre-made lua functions, as well as basic Lua syntax (at least read how to declare [variables](https://www.tutorialspoint.com/lua/lua_variables.htm), use [if statements](https://www.tutorialspoint.com/lua/if_statement_in_lua.htm), [loops](https://www.tutorialspoint.com/lua/lua_loops.htm), [arrays](https://www.tutorialspoint.com/lua/lua_arrays.htm), [tables](https://www.tutorialspoint.com/lua/lua_tables.htm) and [functions](https://www.tutorialspoint.com/lua/lua_functions.htm)) you should be able to create both simple and more complicated, branching storylines with different story routes, secret bosses, multiple endings etc.

If you experienced problems refer to [this article](Miscellaneous-Info/#lua_troubleshooting) for information how to troubleshoot Lua scripts.

## <a name="arcs_functions">Functions</a>

### <a name="arcs_functions_launchfight">launchFight</a>

>Format:  
>**launchFight{args}**  
>  
>Required arguments:  
>**none**  
>  
>Return:  
>**bool**  
>Returns *false* if further lua script execution should be stopped (based on function parameter and match result), otherwise *true*  
>  
>Optional arguments:  
>  
>**continue** = *bool* (true or false)  
>Decides if character is allowed to continue and rematch lost or draw fight. If *false* the continue screen won't show up but the lua script execution continues. (this can be useful for example for branching storyline on defeat)  
>- default arcade path: true  
>- default story mode: true  
>  
>**quickcontinue** = *bool* (true or false)  
>Decides if player is allowed to select new character after continue screen. If *false* the rematch is done with the same character.  
>- default arcade path: value heritage from options  
>- default story mode: true regardless of what is set (select screen is disabled in story mode)  
>  
>**order** = *num* (int)  
>Random selection limited to characters with this order.  
>- default arcade path: 1  
>- default story mode: 1  
>  
>**p1char** = {*list*} (table)  
>List of characters (names/paths enclosed in quotation, separated by commas) to assign to p1 team side.  
>- default arcade path: characters chosen in select screen  
>- default story mode: previously assigned chars  
>  
>**p1pal** = *num* (int) (nighty build only)  
>Forces particular pal to p1.  
>  
>**p1numchars** = *num* (int)  
>Forces particular team size.  
>- default arcade path: team size chosen during select screen, but not less than p1char count  
>- default story mode: at least 1, but not less than p1char count  
>  
>**p1numratio** = {*numlist*} (int)  
>List of ratio settings (1-4) to assign to p1 team side characters if turns team mode is selected. Example for 3 players: *p1numratio = {1, 1, 2}*  
>- default arcade path: same as the ratio chosen during select screen, not assigned otherwise  
>- default story mode: not assigned  
>  
>**p1teammode** = "*mode*" (string)  
>Assigns p1 team mode to `single`, `simul`, `tag` or `turns`.  
>- default arcade path: team mode chosen during select screen  
>- default story mode: single  
>  
>**p1rounds** = *num* (int)  
>Number of rounds p1 has to lose to be considered defeated.  
>- default arcade path: value heritage from options  
>- default story mode: value heritage from options  
>  
>**p1orderselect** = *bool* (true or false)  
>Decides if p1 is allowed to switch [team order](Miscellaneous-Info/#orderselect).  
>- default arcade path: true  
>- default story mode: false  
>  
>**p2char** = {*list*} (table)  
>List of characters (names/paths enclosed in quotation, separated by commas) to assign to p2 team side.  
>- default arcade path: random characters with the particular *order*, up to the team size chosen in the select screen  
>- default story mode: 1 random characters with the particular *order*  
>  
>**p2pal** = *num* (int) (nighty build only)  
>Forces particular pal to p2.  
>  
>**p2numchars** = *num* (int)  
>Forces particular team size.  
>- default arcade path: team size chosen during select screen, but not less than p2char count  
>- default story mode: at least 1, but not less than p2char count  
>  
>**p2numratio** = {*numlist*} (int)  
>List of ratio settings (1-4) to assign to p2 team side characters if turns team mode is selected. Example for 3 players: *p2numratio = {1, 1, 2}*  
>- default arcade path: follows *arcade.ratiomatches* select.def settings in arcade, if selected, not assigned otherwise  
>- default story mode: not assigned  
>  
>**p2teammode** = "*mode*" (string)  
>Assigns p2 team mode to `single`, `simul`, `tag` or `turns`.  
>- default arcade path: team mode chosen during select screen  
>- default story mode: single  
>  
>**p2rounds** = *num* (int)  
>Number of rounds p2 has to lose to be considered defeated.  
>- default arcade path: rounds assigned as select.def parameter or value heritage from options  
>- default story mode: value heritage from options  
>  
>**p2orderselect** = *bool* (true or false)  
>Decides if p2 is allowed to switch [team order](Miscellaneous-Info/#orderselect).  
>- default arcade path: true  
>- default story mode: false  
>  
>**exclude** = {*list*} (table)  
>List of characters (names/paths enclosed in quotation, separated by commas) to exclude from random selection (affects only this match, characters are still available during next function call). Characters that we've already fight against in the current aracde run with this character are automatically excluded.  
>- default arcade path: empty list  
>- default story mode: empty list  
>  
>**music\<roundno\>** = {"path", volume, loopstart, loopend} (table)  
>Music that should be used at the start of round. path string can be optionally followed by volume, loopstart and loopend values. <roundno> (typed as number) portion of argument name is optional and decides round on which the music will be played (defaults to 1 if omitted)  
>- default arcade path: music assigned as select.def parameter or default stage music  
>- default story mode: default stage music  
>  
>**musiclife** = {"path", volume, loopstart, loopend} (table)  
>Music that should be used when player's controlled character has (by default) less then 30% life during deciding round. Further adjustments available via stage DEF file. path string can be optionally followed by volume, loopstart and loopend values.  
>- default arcade path: music assigned as select.def parameter or default stage music  
>- default story mode: default stage music  
>  
>**musicvictory** = {"path", volume, loopstart, loopend} (table)  
>Music file that should start right after character scores final round K.O. and continue throughout the victory screen. path string can be optionally followed by volume, loopstart and loopend values, separated by commas.  
>- default arcade path: music assigned as select.def parameter or default stage music  
>- default story mode: default stage music  
>  
>**stage** = "*path*" (string)  
>Path to the stage to be used in this match.  
>- default arcade path: stage assigned as select.def parameter or randomized  
>- default story mode: randomized  
>  
>**ai** = *ailevel* (float)  
>Set a float value between 1 and 8 to force AI Level regardless of difficulty and AI ramping settings.  
>- default arcade path: ai assigned as select.def parameter or value following AI ramping settings  
>- default story mode: value heritage from options  
>  
>**time** = *num* (int)  
>Overwrites round time (in seconds) for this match.  
>- default arcade path: value heritage from options, adjusted by tag team size  
>- default story mode: value heritage from options, adjusted by tag team size  
>  
>**vsscreen** = *bool* (true or false)  
>Decides if versus screen should be shown before fight.  
>- default arcade path: true  
>- default story mode: false  
>  
>**victoryscreen** = *bool* (true or false)  
>Decides if victory screen should be shown after fight.  
>- default arcade path: true  
>- default story mode: false  
>  
>**lua** = "*code*" (string)  
>Lua code that will be executed each frame during match. (e.g. call your custom function to store extra match data gathered via Lua version of CNS/ZSS style [triggers](Miscellaneous-Info/#lua_triggers))  
>  
>**music\<roundno\>** = {"*path*", *volume*, *loopstart*, *loopend*} (table)  
>Music that should be used at the start of round. *path* string can be optionally followed by *volume*, *loopstart* and *loopend* values. *\<roundno\>* (typed as number) portion of argument name is optional and decides round on which the music will be played (defaults to 1 if omitted)  
>- default arcade path: music assigned as select.def parameter or default stage music  
>- default story mode: default stage music  
>  
>**musiclife** = {"*path*", *volume*, *loopstart*, *loopend*} (table)  
>Music that should be used when player's controlled character has (by default) less then 30% life during deciding round. Further adjustments available via stage DEF file. *path* string can be optionally followed by *volume*, *loopstart* and *loopend* values.  
>- default arcade path: music assigned as select.def parameter or default stage music  
>- default story mode: default stage music  
>  
>**musicvictory** = {"*path*", *volume*, *loopstart*, *loopend*} (table)  
>Music file that should start right after character scores final round K.O. and continue throughout the victory screen. *path* string can be optionally followed by *volume*, *loopstart* and *loopend* values, separated by commas.  
>- default arcade path: music assigned as select.def parameter or default stage music  
>- default story mode: default stage music  

```ini
launchFight{
	p2char = {"Juni", "Juli"},
	p2numchars = 2,
	p2teammode = "simul",
	p2rounds = 1,
	time = 60,
	stage = "stages/dolls.def",
}
```

### <a name="arcs_functions_launchstoryboard">launchStoryboard</a>

>Format:  
>launchStoryboard(path)  
>  
>Return:  
>*bool*  
>Returns *false* if storyboard doesn't exist, otherwise *true*  
>  
>Required arguments:  
>path of the storyboard to execute  

```ini
launchStoryboard('chars/kfm/intro.def')
```

# <a name="attract">Attract mode</a>

Ikemen GO can be setup for use in coin-operated arcade cabinets. When the attract mode is enabled in screenpack, the engine goes into following loop until credit is detected:

* Logo storyboard (*logo.storyboard* parameter from *[Attract Mode]* group)
* Intro storyboard (*intro.storyboard* parameter from *[Attract Mode]* group)
* Demo match (defined via *[Demo Mode]* group)
* Hiscores screen (defined via *[Hiscore Info]* group)
* Start screen (defined using parameters with *start.* prefix from *[Attract Mode]* group)
* Demo match (defined via *[Demo Mode]* group)
* Hiscores screen (defined via *[Hiscore Info]* group)

Receiving credit during any of these screens (credit key is adjustable in *[Attract Mode]* group) moves us to Start screen, in which player has to press start button to exit it. At this step additional storyboard may be displayed (if assigned to *start.storyboard* parameter from *[Attract Mode]* group) - this storyboard can be used for example to show "How to play" presentation. *[Attract Mode]* group also supports all *[Title Info]* menu related parameters, which optionally allows to define more than one mode for selection. The menu screen uses the same backgrounds as start screen and is skipped if there is only 1 [menu itemname](Screenpack-features/#submenus) assigned for attract mode (*arcade* by default). After these steps player can select the character in standard select screen. During match second player may interrupt the fight (parameters defined via *[Challenger Info]* group). After game over screen (either by finishing the mode or not having enough credits to continue) the engine goes back into main attract mode loop. Esc key in attract mode loop skips between screens and resets credits, instead of exiting the program.

Refer to screenpack distributed with engine for a working example of fully functional attract mode.

# <a name="character_processing_order">Character processing order</a>

Individual characters have a specific order in which they are processed in relation to one another, determined by their MoveType or ID. Characters are processed as follows:

1. Players in MoveType A
2. Helpers in MoveType A
3. Players in MoveType I
4. Players in MoveType H
5. Helpers in MoveType I
6. Helpers in MoveType H

If two characters are in the same tier, they will be processed according to their ID, with characters with a lower ID being processed first.

For example, when both P1 and P2 are idle, P1 will be processed before P2. If P2 attacks and P1 does not, however, P2 will be processed first.

This order serves to minimize the mechanical differences between characters fighting in the left or right side of the screen.

# <a name="cmd">Command line arguments</a>

Ikemen GO accepts optional command line parameters for Quick-VS mode.

The format is (optional parameters are enclosed in square brackets):

```ini
  ./Ikemen_GO [player1 player2 [-s stage]]
```

For example, to start quick versus between players named *kfm* and *suave*, you can type:

```ini
  ./Ikemen_GO kfm suave
```

To play the same two characters in a stage named *temple*, type:


```ini
  ./Ikemen_GO kfm suave -s temple
```

You can specify exact .def files paths for both players and stage:

```ini
  ./Ikemen_GO kfm/newkfm.def suave -s stages/temple.def
```

Here is a list of all supported command line options:

Quick VS Options:
* `-p<n> <playername>`: Loads player n, eg. -p3 kfm (if missing players are loaded in order ascending)
* `-p<n>.ai <level>`: Sets player n's AI to *\<level\>*, eg. -p1.ai 8
* `-p<n>.color <col>` / `-p<n>.pal <col>`: Sets player n's palette to *\<col\>*
* `-p<n>.power <power>`: Sets player n's power to *\<power\>*
* `-p<n>.life <life>`: Sets player n's life to *\<life\>*
* `-p<n>.lifeMax <lifeMax>`: Sets player n's max life to *\<lifeMax\>*
* `-p<n>.lifeRatio <lifeRatio>`: Sets player n's [life ratio](Miscellaneous-Info/#ratio) to *\<lifeRatio\>*
* `-p<n>.attackRatio <attackRatio>`: Sets player n's [attack ratio](Miscellaneous-Info/#ratio) to *\<attackRatio\>*
* `-p<n>.dizzyPoints <dizzyPoints>`: Sets player n's [dizzy points](Miscellaneous-Info/#dizzy) to *\<dizzyPoints\>*
* `-p<n>.guardPoints <guardPoints>`: Sets player n's [guard points](Miscellaneous-Info/#guardbreak) to *\<guardPoints\>*
* `-p<n>.input <pn>`: Sets player n's controls to use *\<pn\>*'s input settings
* `-tmode1 <tmode>`: Sets p1 team mode to *\<tmode\>*
* `-tmode2 <tmode>`: Sets p2 team mode to *\<tmode\>*
* `-time <num>`: Round time (-1 to disable)
* `-rounds <num>`: Plays for *\<num\>* rounds, and then quits
* `-s <stagename>`: Loads stage *\<stagename\>*. eg. -s stages/stage0.def
* `-loadmotif`: Quick-VS started without skipping motif, chars and stage loading
* `-ip`: Can be used to establish netplay connection for Quick-VS. Set IP address for peer, leave the argument blank for host

General/Debug Options:
* `-h` / `-?`: Displays help screen listing some of these parameters
* `-log <logfile>`: Records match data to *\<logfile\>*
* `-r <path>` / `-rubric <path>`: Loads motif *\<path\>*. eg. -r motifdir or -r motifdir/system.def
* `-lifebar <path>`: Loads lifebar *\<path\>*. eg. -lifebar data/fight.def
* `-storyboard <path>`: Loads storyboard *\<path\>*. eg. -storyboard chars/kfm/intro.def
* `-config <path>`: Loads *\<path\>* config file. eg. -config save/config2.json
* `-stats <path>`: Loads *\<path\>* stats file. eg. -stats save/stats2.json
* `-debug`: Start the match with debug mode already enabled
* `-nojoy`: Disables joysticks
* `-nomusic`: Disables music
* `-nosound`: Disables all sound effects and music
* `-togglelifebars`: Disables display of the Life and Power bars
* `-maxpowermode`: Enables auto-refill of Power bars
* `-ailevel <level>`: Changes game difficulty setting to *\<level\>* (1-8)
* `-speed <speed>`: Changes game speed setting to *\<speed\>* (10%-200%)
* `-stresstest <frameskip>`: Stability test (AI matches at speed increased by *\<frameskip\>*)
* `-speedtest`: Speed test (match speed x100)
* `-windowed`: Disables fullscreen
* `-setport`: Overrides port number


# <a name="common">Common files (air, cmd, const, fx, states)</a>

Common files can be defined in dedicated *save/config.json* arrays. Files path lookup priority: character def directory, screenpack directory, lifebar directory, main ikemen directory, data directory.

* <a name="CommonAir">`CommonAir`</a>: Common animations using character's local sprites. Appended to the character's AIR data.

* <a name="CommonCmd">`CommonCmd`</a>: Common commands. Appended to the character's CMD data.

* <a name="CommonConst">`CommonConst`</a>: Common constants. Appended to the character's CNS data. Can be overridden in the character's own [Constants] group.

* <a name="CommonFX">`CommonFX`</a>: CommonFx are packs of graphic and/or sound effects defined in a .def file that can be called during the match by using a specific prefix before animation and sound numbers, much like 'F' for the lifebar's fightfx. They can be used in all places where lifebar's FightFx can be used. Sample CommonFx .def file:

```ini
[Info]
prefix = MK
fx.scale = 1

[Files]
sff = mk.sff
air = mk.air
snd = mk.snd
```

Note: the letters "F" and "S" are currently reserved and should not be used for your own prefixes.  

* <a name="CommonStates">`CommonStates`</a>: Common states. These are similar to `common1.cns`, except they will be loaded regardless of the character's `DEF` file.  
  
```ini
  "CommonStates": [
    "data/functions.zss",
    "data/action.zss",
    "data/dizzy.zss",
    "data/guardbreak.zss",
    "data/score.zss",
    "data/tag.zss",
    "data/training.zss"
  ],
```


# <a name="dizzy">Corner Push</a> (nightly build only)

Ikemen's corner push slightly differs from Mugen's. Instead of only being checked at the moment a hit connects, the velocity offset is now saved and will only be applied when the target reaches the corner. This means hitting an opponent that's a bit away from the corner can still inflict corner push on the player, unlike Mugen. This change should in theory not break any Mugen characters, so it skips backward compatibility checks.  

In addition, if the character has IkemenVersion, the corner push friction will depend on what the target is doing (standing, crouching, etc) like a regular hit would, instead of using a fixed, arbitrary value.

# <a name="dizzy">Dizzy mechanics</a>

Ikemen GO offers common solution for Dizzy mechanics, often found in commercial games.

When this feature is enabled in options, the character loses Dizzy Points by receiving damage. Once there are no Dizzy Points left, the character goes into Dizzy state (short stun period in which they are vulnerable).

Dizzy functionality can be adjusted via `data/dizzy.zss` file. Individual states listed there can be overridden by adding them to character's own code, and the negative states can be disabled on a per-character basis, by setting `Default.Enable.Dizzy` to 0 in character's CNS file under [[Constants]](Character-features/#cns_constants) section.

Exact Dizzy Points damage value can be assigned directly in HitDef, via optional [dizzypoints](State-controllers/#changed_hitdef_dizzypoints) parameter. If omitted, it defaults to *hit_damage* (from HitDef `damage` parameter) multiplied by the value of `Default.LifeToDizzyPointsMul` / `Super.LifeToDizzyPointsMul` specified in `data/common.const`.

Dizzy Points will start to recover, if character menages to avoid pressure (blocking and receiving damage) for a while.

Amount of Dizzy Points to start with can be set via [dizzypoints](Character-features#cns_data_dizzypoints) parameter under character's cns [Data] section. If omitted, it defaults to *Life* parameter.

Dizzy Points can be optionally visualized by meter, via lifebar [[StunBar]](Lifebar-features#new_stunbar) section. Being strucked increases the meter (full stun meter means that the character has no Dizzy Points left and is forced to Dizzy state)

State numbers reserved by Ikemen GO Dizzy implementation, as defined in [common.const](Miscellaneous-Info/#CommonConst):
```ini
; dizzy.zss states
StateDizzy = 6565300
StateDizzyFallDown_standCrouch = 6565301
StateDizzyFallDown_air = 6565302
StateDizzyLyingDown = 6565303
StateDizzyBirdsHelper = 6565310
```

# <a name="gamecontrollerdb">GameControllerDb.txt (nightly only)</a>
I.K.E.M.E.N-GO has support for gamecontrollerdb.txt, loaded through the GameOption Config.GamepadMappings which by default is located at `external/gamecontrollerdb.txt`. This contains additional game controller DB entries for I.K.E.M.E.N-GO not included in the base input implementation.

## "Stuck" axes during joystick config
If your controller is not recognized, use a utility such as [https://generalarcade.com/gamepadtool/](https://generalarcade.com/gamepadtool/) to create a new base controller mapping for this file.

Additionally, if your controller has "stuck axes", usually denoted by running I.K.E.M.E.N-GO in a terminal/command prompt and observing the output during joystick config. If it's outputting something such as:

```
[input_glfw.go][checkAxisForTrigger] 1.AXIS joy=0 i=2 s:-5 axes[i]=-1, name =
```

... then it means it is stuck on an axis (most likely a trigger input).

Make a note of what value it says i is. In this case, there is a 2, so an entry for skipping axis 2 might look something like:

```
03000000500000000200000050000000,My Controller AxisSkip_2,platform:Mac OS X,a:b0,b:b1,x:b2,y:b3,back:b10,guide:b9,start:b8,leftstick:b6,rightstick:b7,leftshoulder:b4,rightshoulder:b5,dpup:h0.1,dpdown:h0.4,dpleft:h0.8,dpright:h0.2,leftx:a0,lefty:a1,rightx:a2,righty:a3,lefttrigger:a5,righttrigger:a4,
```

... keep appending values to AxisSkip, separated by _, for each value of i that produces output similar to the above. So if, after changing it to the above, you get another error:

```
[input_glfw.go][checkAxisForTrigger] 1.AXIS joy=0 i=5 s:-10 axes[i]=-1, name = My Controller AxisSkip_2
```

Again, make note of i. In this case, it is 5, so we must modify the name in our entry to be:

```
03000000500000000200000050000000,My Controller AxisSkip_2_5,platform:Mac OS X,a:b0,b:b1,x:b2,y:b3,back:b10,guide:b9,start:b8,leftstick:b6,rightstick:b7,leftshoulder:b4,rightshoulder:b5,dpup:h0.1,dpdown:h0.4,dpleft:h0.8,dpright:h0.2,leftx:a0,lefty:a1,rightx:a2,righty:a3,lefttrigger:a5,righttrigger:a4,
```

Keep modifying the name for as many stuck axes as your controller has.

# <a name="modes">Game Modes</a>

By default Ikemen GO supports following game modes:

* **Arcade Mode** (`arcade`) fight against AI-controlled opponents in a customizable arcade ladder
* **Team Arcade** (`teamarcade`) team of fighters fights against AI-controlled opponents in a customizable arcade ladder
* **Team Cooperative** (`teamcoop`) team up with other player(s) against AI-controlled opponents in a customizable arcade ladder
* **Versus Mode** (`versus`) choose a fighter to defeat a player controlled opponent
* **Team Versus** (`teamversus`) choose a team of fighters to defeat team of player controlled opponents
* **Versus Cooperative** (`versuscoop`) team up with other player(s) to defeat co-op team of player controlled opponents
* **Quick Match** (`freebattle`) practice your skills against AI controlled CPU character(s) of your choice
* **Story Mode** (`storymode`) follow story mode arcs designed for this mugen game (for this mode to show up in main menu at least 1 arc needs to be assigned under [StoryMode] group in select.def)
* **Online Versus** (`netplayversus`) choose fighter(s) to defeat online player controlled opponent(s)
* **Online Cooperative** (`netplayteamcoop`) team up with online player against AI-controlled opponents in a customizable arcade ladder
* **Online Survival** (`netplaysurvivalcoop`) defeat as many opponents as you can in a row with an online player controlled teammate
* **Training Mode** (`training`) practice special attacks and combos with a customizable AI-controlled opponent
* **Time Attack** (`timeattack`) fight against AI-controlled opponents in a customizable arcade ladder, beating previous time records
* **Survival** (`survival`) defeat as many opponents as you can on a single Health Meter
* **Survival Cooperative** (`survivalcoop`) defeat as many opponents as you can with a player controlled teammate, on a single Health Meter
* **Boss Rush** (`bossrush`) defeat all bosses in a row (for this mode to show up in main menu at least 1 character needs `boss = 1` parameter set in select.def)
* **Bonus Games** (`bonusgames`) - defeat selected bonus character (for this mode to show up in main menu at least 1 character needs `bonus = 1` parameter set in select.def)
* **Watch Mode** (`watch`) watch CPU controlled match of your choice
* **Randomtest** (`randomtest`) watch endless CPU controlled matches (unlike demo that triggers in main menu, this mode is not completely random, matches results are saved to *save/autolevel.save* file, which grades characters AI based on how they performed against each other)
* **Replay** (`replay`) watch saved replays of your online matches
* **Options** (`options`) adjust game settings

Which modes are selectable in-game and how they are orginized is [adjustable](Screenpack-features/#submenus) via screenpack.



# <a name="states">Global states</a>

In MUGEN, each character has access to three special, global states, numbered -1, -2, and -3. These states are constantly executed without the character having to be in them.

State -1 generally contains state controllers that determine state transition rules based on user input (commands) or CPU instructions (AI).  
State -2 contains other state controllers that need to be checked every tick.  
State -3 contains state controllers which should be checked every tick unless the player is temporarily using another player's state data (for instance, when the player is being thrown).  
  
Once declared in one file, these states can't be assigned again in different file.  
  
If the character is a "helper", i.e. spawned by the `Helper` state controller, it will not have access to states -2 and -3. The helper will not access state -1 either, unless it has `keyctrl` parameter enabled.

Ikemen GO works similarly, but allows for more flexibility. Each negative state can have multiple `Statedef` declarations across multiple files, appending each on top of existing ones. This allows, for example, using the `common1.cns` file for global code that affects all characters that reference it.  
  
Ikemen GO also allows helpers to access states -2 and -3 through the [keyctrl](State-controllers/#changed_helper_keyctrl) parameter.

Most notably, Ikemen GO also offers 2 new global states:
* StateDef -4: This state functions like State -2, except that is not halted by Pause/SuperPause and can be used by helpers without any limitations (even if keyctrl is set to 0).  
* StateDef +1: This state functions like State -4, except that it is processed after the character's current state. This allows some checks that are not possible in negative states.

States in Ikemen GO are processed in this order: `-4`, `-3`, `-2`, `-1`, `normal states`, `+1`

**Global state execution quick reference**
State | Pause | Custom State | Helper States
--- | :---: | :---:| :---:
-4 | ✔️ | ✔️ | ✔️ 
-3 | ❌ | ❌ | ❌
-2 | ❌ | ✔️ | ❌
-1 | ❌ | ❌ | ❌
+1 | ✔️ | ✔️ | ✔️


# <a name="guardbreak">Guard Break mechanics</a>

Ikemen GO offers common solution for Guard Break (Guard Crush) mechanics, often found in commercial games.

When this feature is enabled in options, the character loses Guard Points by blocking attacks. Once there are no Guard Points left, the character goes into Guard Break state (short stun period in which they are vulnerable).

Guard Break functionality can be adjusted via `data/guardbreak.zss` file. Individual states listed there can be overridden by adding them to character's own code, and the negative states can be disabled on a per-character basis, by setting `Default.Enable.GuardBreak` to 0 in character's CNS file under [[Constants]](Character-features/#cns_constants) section.

Exact Guard Points damage value can be assigned directly in HitDef, via optional [guardpoints](State-controllers/#changed_hitdef_guardpoints) parameter. If omitted, it defaults to *hit_damage* (from HitDef `damage` parameter) multiplied by the value of `Default.LifeToGuardPointsMul` / `Super.LifeToGuardPointsMul` specified in `data/common.const`.

Guard Points will start to recover, if character menages to avoid pressure (blocking and receiving damage) for a while.

Amount of Guard Points to start with can be set via [guardpoints](Character-features#cns_data_guardpoints) parameter under character's cns [Data] section. If omitted, it defaults to *Life* parameter.

Guard Points can be optionally visualized by meter, via lifebar [[GuardBar]](Lifebar-features#new_guardbar) section. Blocking attacks decreases the meter (empty guard meter means that the character has no Guard Points left and is forced to Guard Break state)

State numbers reserved by Ikemen GO Guard Break implementation, as defined in [common.const](Miscellaneous-Info/#CommonConst):
```ini
; guardbreak.zss states
StateGuardBreakHit = 6565400
StateGuardBreakRecover = 6565401
```


# <a name="inputoptions">Input Options</a> (nightly build only)

The `config.ini` file allows setting some extra input options.


## <a name="inputoptions_buttonassist">Button Assist</a>

Mugen's input parser can be erratic when it comes to input delay. This delay, however, can make pressing two buttons simultaneously easier to do than in a classic arcade fighting game.
Because many players are used to this extra leniency, Ikemen GO offers the option to delay button presses by a single frame to make simultaneous button presses easier to perform as in Mugen.

```ini
ButtonAssist = 1
```


## <a name="inputoptions_socdresolution">SOCD Resolution</a>

This setting allows defining how you want SOCD (simultaneous opposing cardinal directions) to be resolved by the engine. In other words, you can define what should happen if a player presses forward and back or up and down simultaenously.

>0 = No resolution  
>Allows pressing both directions at the same time. Mugen behavior.  
>  
>1 = Last input priority  
>Only the last direction is registered.  
>  
>2 = Absolute priority  
>F has priority over B. U has priority over D.
>  
>3 = First direction priority  
>Only the first direction is registered.  
>  
>4 = Deny either direction  
>Nothing happens. Ikemen behavior up until version 0.99. Default behavior.  

Currently this feature only works in offline play. During netplay type 4 is enforced.  

```ini
SOCDResolution = 4
```


# <a name="guarding_frameadvantage">Guarding and frame advantage</a>

In Mugen, characters will check if they should start guarding before processing their states. This makes it so that a character is unable to guard in the same frame where they return to an idle state, and wrongly makes them able to guard in the first frame of an attack.

In Ikemen GO, a character's states will be processed before checking if the character should start guarding. This allows a character to guard in the same frame that they return to an idle state. This is similar to most fighting games, but the opposite of what Mugen did.

Because of this change and to maintain backward compatibility, Mugen characters (without ikemenversion) inflict +1 "hittime" in every Hitdef.

**Note:** For these reasons, frame data scripts developed for Mugen may be off by 1 frame when used in Ikemen GO.


# <a name="jugglesystem">Juggle system</a> (nightly build only)

The native juggle system used by characters behaves slightly differently from Mugen if the character has `ikemenversion`. It will generally behave in a more predictable way. The following changes are present:

* Juggle points will be evaluated even if the enemy is not yet a target of the player

* Juggle points will not be evaluated if the enemy is not in a falling state

In addition, when a `StateDef` is not `movetype = A`, its `juggle` parameter will default to 0 rather than inheriting the previous state's value. This behavior currently does not require `ikemenversion`.


# <a name="movelists">Movelists</a>

Ikemen GO Pause menu allows viewing character's commands during the game. The command data has to be assigned via character's DEF file, under *[Files]* section, using new [movelist](Character-features/#def_files_movelist) file type.

The implementation is similar to [command.dat](http://www.progettosnaps.net/command/) functionality known from MAME (the same concept, just with additional align and colors syntax, and more intuitive glyph naming conventions).

Here is an example movelist declaration:
```
<#f0f000>:Throws:</>
Seoi Nage				[_B/_F]_+[^MP/^HP]
Tsukami Nage				[_B/_F]_+[^MK/^HK]

<#f0f000>:Air Throw:</>
Izuna Otoshi				_AIR[_B/_F]_+[^MP/^HP]

<#f0f000>:Command Moves:</>
Hiji Otoshi				_AIR_D_+^MP
Kubi Kudaki				_F_+^MP
Kamaitachi				_DF_+^HK
Sankaku Tobi				_AIRcorner_F

<#f0f000>:Special Moves:</>
Forward Leap				_D_DF_F_+^P
_!Bushin Izuna Otoshi			_)^P
_!Izuna No Hiji Otoshi			_(^P
Houzantou				_D_DB_B_+^P
```
which with default screenpack and art resources distributed with engine is automatically converted to look like this in game:
![movelist](https://user-images.githubusercontent.com/8928195/97225259-b8724680-17d2-11eb-833d-0111c3bdce42.png)

As you can see movelist file is a normal text file in which text can be mixed with image references (let's call them *glyphs*). Declared glyphs (by default prefixed with `_` and `^`, followed by uppercase letters or symbols) are swapped with appropriate images scaled to match font height. Enclosing portion of text between `<#hex_rgba></>` (where `hex_rgba` is HTML style RGBA hex color declaration) changes text color. Text alignment can be adjusted in each line via TAB key (none = left align, 1 TAB = text centered, 2 or more = right align). Other than this the file is rendered exactly as it is.

Refer to *chars/kfm/movelist.dat* for anather example of movelist declaration.

Expected glyph sprite offset in SFF file: x = 0, y = sprite height. Recommended sprite resolution: 64x64. New glyphs can be added into `data/glyphs.sff` file and declared via screenpack DEF file under `[Glyphs]` section, using following format:
`glyphTextRef = spriteGoup, spriteIndex`

Example:

```ini
[Glyphs]
^3P = 64, 0
_QCF = 109, 0
```

Refer to `[Menu]` section in screenpack DEF file distributed with the engine (*data/system.def*) for list of parameters that can be used to adjust fonts, scale, positioning etc.

List of all glyphs assigned by default
<table class="tftable" border="1">
<tr><th>Image</th><th>Glyph</th><th>Sprite</th><th>Comment</th></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097003-7202d780-166c-11eb-8768-0972490f29ca.png"</td><td>^A</td><td>1, 0</td><td>A</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097004-7202d780-166c-11eb-87c7-f4dd92160120.png"</td><td>^B</td><td>2, 0</td><td>B</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097005-729b6e00-166c-11eb-8c4e-8ac7eb3c4d98.png"</td><td>^C</td><td>3, 0</td><td>C</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097006-73340480-166c-11eb-91aa-4228e3bcd74e.png"</td><td>^D</td><td>4, 0</td><td>D</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097019-76c78b80-166c-11eb-9f2c-34f209f10a0d.png"</td><td>^W</td><td>23, 0</td><td>W</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097020-77602200-166c-11eb-94c5-7685fc8d08a9.png"</td><td>^X</td><td>24, 0</td><td>X</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097021-77f8b880-166c-11eb-9588-7fd5f7287d99.png"</td><td>^Y</td><td>25, 0</td><td>Y</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097022-77f8b880-166c-11eb-937b-7f71baafc0f1.png"</td><td>^Z</td><td>26, 0</td><td>Z</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097031-7af3a900-166c-11eb-86d3-4b11a8c20379.png"</td><td>_+</td><td>39, 0</td><td>+ (press at the same time as previous button)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097302-53521000-166f-11eb-927f-f89fcd488aca.png"</td><td>_.</td><td>40, 0</td><td>...</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097036-7cbd6c80-166c-11eb-8d37-edd2eeb83e25.png"</td><td>_DB</td><td>41, 0</td><td>Down-Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097035-7c24d600-166c-11eb-9dd6-1f5db50e4fc5.png"</td><td>_D</td><td>42, 0</td><td>Down</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097037-7d560300-166c-11eb-91e9-40bfc0727e09.png"</td><td>_DF</td><td>43, 0</td><td>Down-Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097034-7c24d600-166c-11eb-81ea-aec07d11d990.png"</td><td>_B</td><td>44, 0</td><td>Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097041-7e873000-166c-11eb-8738-24e20db460fc.png"</td><td>_F</td><td>46, 0</td><td>Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097063-85ae3e00-166c-11eb-8df7-fa58976da5e4.png"</td><td>_UB</td><td>47, 0</td><td>Up-Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097585-23583c00-1672-11eb-920b-1f65b4361c62.png"</td><td>_U</td><td>48, 0</td><td>Up</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097064-8646d480-166c-11eb-91b4-84f97dd1e226.png"</td><td>_UF</td><td>49, 0</td><td>Up-Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097017-76c78b80-166c-11eb-99ef-e6689994cb30.png"</td><td>^S</td><td>51, 0</td><td>Start</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097013-74fdc800-166c-11eb-9eb9-53470dbe3448.png"</td><td>^M</td><td>52, 0</td><td>Menu (Select/Back)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097016-762ef500-166c-11eb-9f00-b58d61473da5.png"</td><td>^P</td><td>53, 0</td><td>Any Punch (X / Y / Z)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097009-73cc9b00-166c-11eb-9583-cc8caa7b964c.png"</td><td>^K</td><td>54, 0</td><td>Any Kick (A / B / C)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097011-74fdc800-166c-11eb-8787-75df8fc166a2.png"</td><td>^LP</td><td>57, 0</td><td>Light Punch (X)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097015-762ef500-166c-11eb-9716-6d2a318d3985.png"</td><td>^MP</td><td>58, 0</td><td>Medium Punch (Y)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097008-73cc9b00-166c-11eb-8ed4-f59679cdadac.png"</td><td>^HP</td><td>59, 0</td><td>Heavy Punch (Z)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097010-74653180-166c-11eb-9e91-51568216562e.png"</td><td>^LK</td><td>60, 0</td><td>Light Kick (A)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097014-75965e80-166c-11eb-8f37-696c96616300.png"</td><td>^MK</td><td>61, 0</td><td>Medium Kick (B)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097007-73340480-166c-11eb-935b-4fe646fe61ad.png"</td><td>^HK</td><td>62, 0</td><td>Heavy Kick (C)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097001-716a4100-166c-11eb-8040-f04da052e7cc.png"</td><td>^3K</td><td>63, 0</td><td>3 Kick (A+B+C)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097002-716a4100-166c-11eb-970b-16ed162c2498.png"</td><td>^3P</td><td>64, 0</td><td>3 Punch (X+Y+Z)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97096999-70391400-166c-11eb-8b90-8cde7a47b33d.png"</td><td>^2K</td><td>65, 0</td><td>2 Kick (A+B / B+C / A+C)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097000-70d1aa80-166c-11eb-80c5-b8aa9dc74d97.png"</td><td>^2P</td><td>66, 0</td><td>2 Punch (X+Y / Y+Z / X+Z)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097028-79c27c00-166c-11eb-9923-f3a1bc5e066a.png"</td><td>_-</td><td>90, 0</td><td>Arrow (tap following Button immediately - use in combos)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097023-78914f00-166c-11eb-84ae-816c96958721.png"</td><td>_!</td><td>91, 0</td><td>Continue Arrow (follow with this move)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097069-88109800-166c-11eb-8a2b-ac1536b012a9.png"</td><td>~DB</td><td>92, 0</td><td>hold Down-Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097068-87780180-166c-11eb-8d59-b7a1a88c72d6.png"</td><td>~D</td><td>93, 0</td><td>hold Down</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097070-88a92e80-166c-11eb-82f8-b9eccb962ac4.png"</td><td>~DF</td><td>94, 0</td><td>hold Down-Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097067-87780180-166c-11eb-8143-504f42175bdb.png"</td><td>~B</td><td>95, 0</td><td>hold Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097071-88a92e80-166c-11eb-8049-b7e30e158b81.png"</td><td>~F</td><td>96, 0</td><td>hold Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097073-89da5b80-166c-11eb-8342-395db1f30619.png"</td><td>~UB</td><td>97, 0</td><td>hold Up-Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097072-8941c500-166c-11eb-8f3a-e1d722047173.png"</td><td>~U</td><td>98, 0</td><td>hold Up</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097075-89da5b80-166c-11eb-92cc-b6c6055c5ebb.png"</td><td>~UF</td><td>99, 0</td><td>hold Up-Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097047-8050f380-166c-11eb-8ce1-2a23591f6659.png"</td><td>_HCB</td><td>100, 0</td><td>1/2 Circle Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097050-81822080-166c-11eb-88d2-12acef0071f3.png"</td><td>_HUF</td><td>101, 0</td><td>1/2 Circle Forward Up</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097048-80e98a00-166c-11eb-89d2-3afe589b057b.png"</td><td>_HCF</td><td>102, 0</td><td>1/2 Circle Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097049-80e98a00-166c-11eb-899c-a96b326f9c82.png"</td><td>_HUB</td><td>103, 0</td><td>1/2 Circle Back Up</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097057-83e47a80-166c-11eb-882b-b3901aa7dd87.png"</td><td>_QFD</td><td>104, 0</td><td>1/4 Circle Forward Down</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097055-834be400-166c-11eb-8eb1-396f2b5dd305.png"</td><td>_QDB / _QCB</td><td>105, 0</td><td>1/4 Circle Down Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097054-82b34d80-166c-11eb-9aac-14eebe3d4389.png"</td><td>_QBU</td><td>106, 0</td><td>1/4 Circle Back Up</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097060-847d1100-166c-11eb-84ec-2ba41972a01a.png"</td><td>_QUF</td><td>107, 0</td><td>1/4 Circle Up Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097053-821ab700-166c-11eb-9cab-1c80c62ea663.png"</td><td>_QBD</td><td>108, 0</td><td>1/4 Circle Back Down</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097056-834be400-166c-11eb-857e-1b758aeb3a67.png"</td><td>_QDF / _QCF</td><td>109, 0</td><td>1/4 Circle Down Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097058-83e47a80-166c-11eb-9d18-484d3dd50add.png"</td><td>_QFU</td><td>110, 0</td><td>1/4 Circle Forward Up</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097059-847d1100-166c-11eb-8f9f-d8d6ffa2dac1.png"</td><td>_QUB</td><td>111, 0</td><td>1/4 Circle Up Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097044-7f1fc680-166c-11eb-83cf-d5239cf5d6c2.png"</td><td>_FDF</td><td>112, 0</td><td>Full Clock Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097045-7fb85d00-166c-11eb-95df-92ec09598052.png"</td><td>_FUB</td><td>113, 0</td><td>Full Clock Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097046-7fb85d00-166c-11eb-8144-025b1f7bf7a2.png"</td><td>_FUF</td><td>114, 0</td><td>Full Count Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097043-7f1fc680-166c-11eb-9f20-6fd1e428e6e3.png"</td><td>_FDB</td><td>115, 0</td><td>Full Count Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097066-86df6b00-166c-11eb-9a1f-8a37001430cf.png"</td><td>_XFF</td><td>116, 0</td><td>2x Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097065-8646d480-166c-11eb-8ebb-02fe4f5a01e7.png"</td><td>_XBB</td><td>117, 0</td><td>2x Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097039-7dee9980-166c-11eb-81e9-84194546e8e0.png"</td><td>_DSF</td><td>118, 0</td><td>Dragon Screw Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097038-7d560300-166c-11eb-8d25-a45723c2c586.png"</td><td>_DSB</td><td>119, 0</td><td>Dragon Screw Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097033-7b8c3f80-166c-11eb-922b-cfa08f69ef26.png"</td><td>_AIR</td><td>121, 0</td><td>AIR</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097061-8515a780-166c-11eb-9e5f-0d9d54fc7865.png"</td><td>_TAP</td><td>122, 0</td><td>TAP</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097051-81822080-166c-11eb-8d91-42e296e1b99c.png"</td><td>_MAX</td><td>123, 0</td><td>MAX</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097040-7dee9980-166c-11eb-8790-8a02f686610f.png"</td><td>_EX</td><td>124, 0</td><td>EX</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097029-7a5b1280-166c-11eb-870e-c25120381cbd.png"</td><td>_^</td><td>127, 0</td><td>Air</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097032-7b8c3f80-166c-11eb-8215-c48b07d055c4.png"</td><td>_=</td><td>128, 0</td><td>Squatting</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097026-7929e580-166c-11eb-8e2c-47ca07b7a5e3.png"</td><td>_)</td><td>129, 0</td><td>Close</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097025-7929e580-166c-11eb-8b58-2bbdf717be18.png"</td><td>_(</td><td>130, 0</td><td>Away</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097030-7af3a900-166c-11eb-80d2-7ed42184f666.png"</td><td>_`</td><td>135, 0</td><td>Small Dot</td></tr>
</table>

# <a name="mugencompatibilityindicator">Mugen Compatibility Indicator</a> (nightly build only)

When a Mugen character is loaded, the clipboard will print a message indicating which compatibility mode the character is using (WinMugen, 1.0 or 1.1). This is important because the behavior of some state controllers may change according to it.

# <a name="midi">MIDI playback</a>

Ikemen GO supports playback of MIDI files with use of a soundfont (.sf2) file. This file is not included in Ikemen GO by default, but can be supplied by placing a `soundfont.sf2` file into the `sound` directory.

# <a name="buttons">New buttons</a>

Ikemen GO supports 2 more button assignments: `d` and `w`. By default they're declared in common.cmd file and are used by common tag  code (tag.zss) to switch tag team players.

# <a name="netplay">Netplay</a>

## <a name="netplay_general">General information</a>

In Ikemen GO there are no dedicated servers, one player hosts and the other connects. Ikemen's netcode is your typical delay-based netcode. Because of how peer-to-peer netplay works (the engine only sends inputs and waits to the other player to receive them), both players essentially need the same game and configuration (all options from `Game Settings` and `Engine Settings` should not differ, e.g. speed, life, time etc. Video, Audio, and Input settings can be unique to each game since they don't affect gameplay)

The host never has to enter anything in the IP window when attempting netplay; the peer, however, needs to enter the host's public IP. By default, simply doing that won't work, even with Ikemen Go being allowed through the firewall.

A common solution is for the host to [forward port](https://www.noip.com/support/knowledgebase/general-port-forwarding-guide/) 7500 (or whatever port they want to use, most people leave it at the default of 7500) through their router settings; doing so allows the peer to enter the host's public IP when connecting and all should be good. Be aware that the peer does not need to port forward, just the host.

The process can be streamlined by using VLAN/LANbridgers/tunneling software like Hamachi and Radmin. Both players will need to install the same software and occupy the same room/lobby/whatever, with the peer entering the host's IP address as assigned by the software (instead of sharing their public IP).

If this has all been done correctly and you're still not able to connect, make sure Ikemen GO and the VLAN are allowed through your firewall. Also try swapping who's hosting, as sometimes people aren't able to host, but can connect just fine.

However, it's possible to open multiple instances and play online.

## <a name="netplay_hamachi">Hamachi LAN</a>

You can setup a [Hamachi LAN](https://www.vpn.net) which allows people in your Hamachi network to connect to your LAN server via Hamachi connection.

**Setup**
1. Get your friends to join your Hamachi network. (Network>Join an existing network...)

**Host**
1. Set the Hamachi options and open the LAN network.
2. Distribute the virtual IPv4 (IP) address in the 25.x.x.x range to the other players; this can be done over Hamachi's chat window or another chat method.
3. Start IKEMEN and go to "Network".
4. Press "Host Game" and wait for your opponent to join.

**Other Players**
1. Start IKEMEN and go to "Network".
2. Press "Join Game" and "New Address" (if it's the first time you're connecting to this opponent)
3. Enter the opponent name into IKEMEN. Press Enter.
4. Type in virtual IPv4 (IP) address that you've received from your oppoent. Press Enter. You are now done adding in your opponent to your list of names to connect to.
5. The network game will start after selecting the player's name that is currently hosting a game.

# <a name="orderselect">Order Select</a>

Ikemen GO expands Mugen versus screen order switching system with a more advanced implementation inspired by commercial games, such as King of Fighters and Capcom vs SNK 2.

To maintain backward compatibility with Mugen screenpacks, by default the new system visually doesn't differ from normal versus screen, with all action buttons being set to confirm currently selected order. To enable full order select functionality, appropriate parameters needs to be added into your screenpack *system.def* file. Refer to *data/system.base.def* `[VS Screen]` section for a full list of available order parameters.

After assembling your team (all team modes are valid), you can change your team order before each match start loading. The order switching is achieved by pressing buttons associated with particular team position (for example A, B, X, Y), until you select all fighters in your team (with last team member being selected automatically). For CPU controlled side, order selection is randomized.

You can press skip button (Start by default) at any time to stop changing the order. In such case your remaining team slots will be filled in the order the characters were originally selected. Optionally additional timer can be implemented to limit amount of time player has for making the order decision.

Screenpack can be set to display visual feedback how many team members still needs to be selected, but the exact order position fighters occupy is revealed only when both sides confirm their order (which results in characters portraits and icons changing to optional *done* variant, with portraits and names positioning adjusted in order of selected team members).

By default Order Select system is enabled in following [game modes](Miscellaneous-Info/#modes): *arcade*, *bossrush*, *freebattle*, *netplayversus*, *survival*, *timeattack*, *versus*. Order Select can be also disabled on per team side basis - if team consist of only a single character, or if it's disabled by appropriate [launchFight](Miscellaneous-Info/#arcs_functions_launchfight) function argument.

# <a name="rankings">Rankings</a>

Game modes that have certain goal to achieve log data of your achievements forming high score tables (rankings). Depending on game mode goal, different data is displayed in ranking tables: total [score](Miscellaneous-Info/#score), time to clear the mode, amount of enemies beaten. By default there are 10 logged results rendered in ranking. Scoring better than the worst logged result allows player to enter his or her name during ranking screen and the result is being logged in the `save/stats.json` file. Playthrough assisted with debug keys is not logged for future use.

How rankings look like can be adjusted via `[Hiscore Info]` screenpack section (refer to default system.def distributed with engine for a working example).

Rankings are displayed in following situations:
- in modes that can be "cleared" when there are no more matches left (either due to losing and not having any credits left, or finishing whole mode), after results screen
- as part of the [attract mode](Miscellaneous-Info/#attract) loop
- by pressing start button when any of the modes that produces rankings is higlighted in main menu (needs at least 1 hiscore data already logged, key can be changed or disabled via `menu.hiscore.key` parameter under screenpack *[Title Info]*)

# <a name="ratio">Ratio Team mode</a>

New team mode option that works exactly the same as Ratio Battle team mode in Capcom VS SNK 2:

>Ratio mode allows each team to select up to 3 characters and distribute 4 "ratio levels" amongst them, which affects character's life and damage (percentages adjustable in options). On Team selection screen, when Ratio mode is highlighted, you can hit Left or Right to switch between all the possible ratio configurations. Life regeneration between rounds uses values set for Turns and Survival modes (adjustable in options).  
>  
>Default values:  
>Ratio 1: Health: -20% Damage: -18%  
>Ratio 2: Health:  +0% Damage:  +0%  
>Ratio 3: Health: +17% Damage: +17%  
>Ratio 4: Health: +40% Damage: +30%  
>  
>Like in CVS2, arcade ratio mode works differently then standard arcade, supporting uneven team counts between fights. Refer to select.def distributed with the engine for more info.  

*TeamMode* trigger recognizes this mode as "Turns". *RatioLevel* trigger can be used to return the character's ratio level (from 1 to 4, if the ratio level is set, otherwise it returns 0).

To enable Ratio Mode option add following line to screenpack DEF file, under [Select Info]:
```ini
teammenu.itemname.ratio = Ratio ;or other name that you want to display in team selection screen
```

You will also need to assign icon elements for all possible ratio combinations to be displayed in the team selection screen (refer to default system.def file distributed with the engine for a reference)

In order to display ratio level during match lifebar needs to be updated, as explained in lifebar [[Ratio]](Lifebar-features/#new_ratio) section documentation.

# <a name="redlife">Red Life mechanics</a>

Ikemen GO offers common solution for Red Life mechanics, often found in commercial games with Tag mode.

When this feature is enabled in options, characters utilize a Red Life bar in addition to their regular Life bar.

Red Life measures how much life a character can recover under the right conditions. Its working principle is that characters start each round with their secondary Red Life bar set to the same value as their maximum Life. Whenever a character takes damage, a percentage of it is subtracted from their Red Life. When the character is resting, their Life recovers slowly until it is the same as their Red Life. Life regeneration implementation can be adjusted via `data/tag.zss` file.

Exact Red Life value can be assigned directly in HitDef, via optional [redlife](State-controllers/#changed_hitdef_redlife) parameter. If omitted, it defaults to hit_damage (from HitDef damage parameter) multiplied by the value of `Default.LifeToRedLifeMul` (for normal and special attacks) or `Super.LifeToRedLifeMul` (for hyper attacks) specified in `data/common.const`. *TargetLifeAdd* by default also affects Red Life and is multiplied by this constant.

Dedicated state controllers can be used to manually control red life value: [TargetRedLifeAdd](State-controllers/#new_targetredlifeadd), [RedLifeAdd](State-controllers/#new_redlifeadd), [RedLifeSet](State-controllers/#new_redlifeset).

Red Life can be optionally visualized under [LifeBar] section, via [pX.red](Lifebar-features/#existing_lifebar_redlife) element. Since life recovery happens (by default) only when character is tagged out, visualizing Red Life only makes sense for [[Tag LifeBar]](Lifebar-features#new_taglifebar) section and its variants.

# <a name="save">Save files</a>

Configuration, game stats and replays are stored in save directory.

# <a name="score">Score system</a>

Ikemen GO has in-engine support for scores that is flexible enough to allow creating both Capcom vs SNK 2 style GP System (float values, same move affecting both attacker's and opponent's score) as well as traditional Street Fighter style scores. Values can be assigned directly in HitDef sctrl, scores are remembered between matches, lifebar def file has now [Score] section, where you can adjust how it will be rendered in-game.

By default the engine is also distributed with score.zss file, which contains global code that works for all characters without patching, implementing default score rewards (HitDef score assignment prevents default score reward for damage dealt).

The default score reward system is easy to edit (score.zss has self-explanatory code, thanks to the extensive use of dedicated triggers and named maps), follows score rewards known from classic Capcom fighting games (designed after Street Fighter Alpha 3, tracks everything that game gave score rewards for, using roughly the same values), and is tied to damage in order to give comparable results to all mugen characters.

# <a name="shaders">Shaders</a>

I.K.E.M.E.N-Go supports OpenGL shaders written as paired .frag and .vert files. The .frag and .vert must be identically named and are case-sensitive on UNIX platforms. OpenGL 2.1 (`#version 120`), OpenGL 3.2 (`#version 150`) and Vulkan 1.3 (SPIR-V) are supported; keep in mind shaders written for one platform may not support the other unless the differences are properly accounted for. The default [shaders included with the engine](https://github.com/ikemen-engine/Ikemen-GO/tree/develop/external/shaders) include support for both OpenGL 2.1, OpenGL 3.2 and Vulkan 1.3(SPIR-V compiled from glsl version 450) so it is recommended that you study these default shaders for reference when converting or writing your own shaders for the engine.

Ikemen GO does not support on the fly compilation of SPIR-V shader from glsl file. You will have to compile your own shaders into SPIR-V in order to use them in Vulkan. Install Vulkan SDK and use the following commands to compile glsl shaders to SPIR-V. 
```glslc -fshader-stage=vert shader.vert.glsl -o shader.vert.spv -std=450```
```glslc -fshader-stage=frag shader.frag.glsl -o shader.frag.spv -std=450```

For more information on writing OpenGL shaders, please read the [official Khronos documentation](https://www.khronos.org/opengl/wiki/OpenGL_Shading_Language) for the OpenGL shading language. Specifically, the [Core Language Specification](https://www.khronos.org/opengl/wiki/Core_Language_(GLSL)) may be of particular interest.

Shader passes are implemented as of the nightly release. Select the shaders in the options menu (or add them in config.ini) in the order you want them processed.

# <a name="tag">Tag Team mode</a>

New team mode option meant to be used with CNS/ZSS code that implements Tag system. The engine is distributed with `data/tag.zss` file, containing global tag code that works for all characters without patching. Individual states from this file can be overridden by adding them to character's own code, and the negative states can be disabled on a per-character basis, by setting `Default.Enable.Tag` to 0 in character's CNS file under [[Constants]](Character-features/#cns_constants) section.

[TeamMode](Triggers/#changed_teammode) trigger recognizes this team mode as `Tag`. Unlike Simul mode, AI of the characters controlled by the player side is disabled.

To enable Tag Mode option add following line to screenpack DEF file, under [Select Info]:
```ini
teammenu.itemname.tag = Tag ;or other name that you want to display in team selection screen
```

Ikemen GO is distributed with barebones implementation of tag system that by default allows players to switch only when point character is having control, staying on the ground, and is not being hit. This code can be used as a base code for custom tag implementations.

If you're using some other tag system, default zss file assignment in [CommonStates](Miscellaneous-Info/#CommonStates) should be removed from config.json (or replaced with another CNS/ZSS file that handles this task, if the external tag system is meant to be installed this way - refer to readme file distributed with tag system of your choice)

State numbers reserved by Ikemen GO tag implementation, as defined in [common.const](Miscellaneous-Info/#CommonConst):
```ini
; tag.zss states
StateTagEnteringScreen = 6565600
StateTagLeavingScreen = 6565610
StateTagWaitingOutside = 6565611
StateTagJumpingIn = 6565620
StateTagLanding = 6565621
```

# <a name="zss">ZSS file format</a>

ZSS (Zantei State Script), added in IKEMEN GO, is a state description format that can be used instead of CNS. The basic structure is the same as CNS, but the syntax is significantly different.

Almost all CNS descriptions can be replaced with ZSS, and local variables and functions can be used as features that are not available in CNS. ZSS could be useful for the people who:
* Feel that the CNS format is redundant.
* Want to compress or reuse code.
* Don't like to describe complicated processes many times.
* Have programming experience.

For a reference check out kfmZ character and default zss files distributed with the engine, located in data directory.

Full ZSS documentation is available here: https://github.com/ikemen-engine/Ikemen-GO/wiki/ZSS
