- [About BGctrl SinY and SinX](Miscellaneous-Info/#sin)
- [About BoundHigh fluctuation](Miscellaneous-Info/#boundhigh)
- [About Explod XAngle and YAngle](Miscellaneous-Info/#angle)
- [Arcade Paths / Story Mode](Miscellaneous-Info/#arcs)
  * [Basics](Miscellaneous-Info/#arcs_basics)
  * [Functions](Miscellaneous-Info/#arcs_functions)
    + [launchFight](Miscellaneous-Info/#arcs_functions_launchfight)
    + [launchStoryboard](Miscellaneous-Info/#arcs_functions_launchstoryboard)
- [Attract mode](Miscellaneous-Info/#attract)
- [Command line arguments](Miscellaneous-Info/#cmd)
- [Common files](Miscellaneous-Info/#common)
- [Dizzy mechanics](Miscellaneous-Info/#dizzy)
- [Game Modes](Miscellaneous-Info/#modes)
- [Guard Break mechanics](Miscellaneous-Info/#guardbreak)
- [Installing and distributing](Miscellaneous-Info/#installing)
  * [Installing the engine](Miscellaneous-Info/#installing_engine)
  * [Installing characters and stages](Miscellaneous-Info/#installing_chars)
  * [Using motifs](Miscellaneous-Info/#installing_motifs)
  * [Customizing and distributing motifs](Miscellaneous-Info/#installing_customizing)
  * [Updating mugen content](Miscellaneous-Info/#installing_mugen)
  * [Updating to new engine version](Miscellaneous-Info/#installing_updating)
- [Lua](Miscellaneous-Info/#lua)
  * [General information](Miscellaneous-Info/#lua_general)
  * [Content unlocking](Miscellaneous-Info/#lua_unlock)
  * [External modules](Miscellaneous-Info/#lua_modules)
  * [Triggers](Miscellaneous-Info/#lua_triggers)
  * [Troubleshooting](Miscellaneous-Info/#lua_troubleshooting)
- [Movelists](Miscellaneous-Info/#movelists)
- [New buttons](Miscellaneous-Info/#buttons)
- [Negative states](Miscellaneous-Info/#states)
- [Netplay](Miscellaneous-Info/#netplay)
  * [General information](Miscellaneous-Info/#netplay_general)
  * [Hamachi LAN](Miscellaneous-Info/#netplay_hamachi)
- [Order Select](Miscellaneous-Info/#orderselect)
- [Rankings](Miscellaneous-Info/#rankings)
- [Ratio Team mode](Miscellaneous-Info/#ratio)
- [Red Life mechanics](Miscellaneous-Info/#redlife)
- [Save files](Miscellaneous-Info/#save)
- [Score system](Miscellaneous-Info/#score)
- [Tag Team mode](Miscellaneous-Info/#tag)
- [ZSS file format](Miscellaneous-Info/#zss)

# <a name="sin">About BGctrl SinY and SinX</a>

Mugen 1.1 has a bug that *BGctrl*'s *SinY* and *SinX* parameters ignore the `looptime` of *BGCtrlDef*. Therefore, in Ikemen GO, the sinusoidal motions applied by *SinY* and *SinX* may look strange if the stage has been created with bugged mugen behaviour in mind. This can be dealt with by combining the *BGCtrlDef* `looptime` and the *SinY*/*SinX* `Value` with 2 items (period).

# <a name="boundhigh">About BoundHigh fluctuation</a>

***Reasons for not handling BoundHigh fluctuation processing by ZoomOut***

In MUGEN 1.1, BoundRight and BoundLeft fluctuate depending on the value of ZoomOut, so Ikemen GO also has a corresponding process. Similarly, the BoundHigh also changes depending on the ZoomOut value. However, in the case of the BoundHigh, the correction process is not performed because the value to be corrected is not constant depending on the stage (ZoomDelta of the background layer that determines the BoundHigh of the stage may differ).

In BoundRight and BoundLeft, there is almost always a background layer with a reference ZoomDelta of 1, so the value that shifts due to the ZoomOut is constant regardless of the stage. On the other hand, BoundHigh has a ZoomDelta of the layer corresponding to the upper limit of the background that determines it, e.g. 0.2 if it does not scroll so much, or 1 in the case of a single picture stage. In this case, the correction value is smaller in the stage where the ZoomDelta is 0.2 compared to stage where the ZoomDelta is 1. And just read def to determine which layer determines the BoundHigh (ZoomDelta is not necessarily the smallest layer). Therefore, the BoundHigh gap cannot be corrected automatically. This is not a problem in MUGEN 1.1 because there is a bug that will not reach the stage display limit unless zoomed out maximum. And since BoundHigh may be set according to this, the value to be corrected by the stage is not constant.

There are also a number of stage creators who ignore the 1.1 zoom-out bug and set BoundHigh. In this case, no correction is performed as intended by the author.

# <a name="angle">About Explod XAngle and YAngle</a>

In Mugen 1.1, if *XAngle* and *YAngle* [Explod](http://www.elecbyte.com/mugendocs-11b1/sctrls.html#explod) parameters are used, image is drawn in perspective projection and is distorted depending on the position of the image on the screen. In Ikemen GO, the image will be drawn in orthographic projection by default if the mugen version of the character is not 1.1. Therefore, the image will not be distorted and is easier to work on. You can change the projection method using the new explod parameter `projection`.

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

# <a name="common">Common files</a>

Ikemen GO uses following common files, that works globally and are loaded from data directory:

* <a name="common.air">`common.air`</a>: common animations using character's local sprites (path is adjustable via *save/config.json*)

* <a name="common.cmd">`common.cmd`</a>: common commands (path is adjustable via *save/config.json*)

* <a name="common.const">`common.const`</a>: common constant variable declaration (constant variables assigned via character's CNS [[Constants]](Character-features/#cns_constants) section have priority over values assigned in this file, path is adjustable via *save/config.json*)

* <a name="common.snd">`common.snd`</a>: common sounds (already existed in mugen, path is assigned via lifebar DEF file)

* <a name="CommonStates">`CommonStates`</a>: cns/zss files referenced in *save/config.json* CommonStates array work globally for all characters without patching, similarly to *common1.cns*. Unlike mugen, in Ikemen GO [negative states](Miscellaneous-Info/#states) assignments can be present in more than one file at once. By default engine is distributed with following files containing global common states code: `action.zss`, `dizzy.zss`, `guardbreak.zss`, `score.zss`, `tag.zss`, `training.zss`.

* <a name="fightfx">`fightfx.sff` and `fightfx.air`</a>: common animations using common sprites (already existed in mugen, but here working [without limitations](State-controllers/#changed_all_fightfx))

* <a name="stCommon">`stCommon`</a>: [common states](https://mugenguild.com/forum/topics/common-states-common1-cns-cns-169597.0.html) with basic parts of the game engine, assigned via character's DEF file `stCommon` parameter. By default Ikemen GO is distributed with zss version of `common1.cns` file, normally assigned to this parameter, named `common1.cns.zss` (engine always tries to load file with extra ZSS extension, if referenced CNS file is not found)

# <a name="dizzy">Dizzy mechanics</a>

Ikemen GO offers common solution for Dizzy mechanics, often found in commercial games.

When this feature is enabled in options, character looses Dizzy Points by receiving damage. Once there are no Dizzy Points left, character goes into Dizzy state (short stun period in which they are vulnerable).

Dizzy functionality can be adjusted via `data/dizzy.zss` file. Individual states listed there can be overridden by adding them to character's own code, and the negative states can be disabled on a per-character basis, by setting `Default.Enable.Dizzy` to 0 in character's CNS file under [[Constants]](Character-features/#cns_constants) section.

Exact Dizzy Points damage value can be assigned directly in HitDef, via optional [dizzypoints](State-controllers/#changed_hitdef_dizzypoints) parameter. If omitted, it defaults to *hit_damage* (from HitDef `damage` parameter) multiplied by the value of `Default.LifeToDizzyPointsMul` specified in `data/common.const` (0 in stock file since all auto damage to Dizzy Points calculations are done from within `data/dizzy.zss` file by default, taking more factors into account)

Dizzy Points will start to recover, if character menages to avoid pressure (blocking and receiving damage) for a while.

Amount of Dizzy Points to start with can be set via [dizzypoints](Character-features#cns_data_dizzypoints) parameter under character's cns [Data] section. If omitted, it defaults to *Life* parameter.

Dizzy Points can be optionally visualized by meter, via lifebar [[StunBar]](Lifebar-features#new_stunbar) section. Being strucked increases the meter (full stun meter means that the character has no Dizzy Points left and is forced to Dizzy state)

State numbers reserved by Ikemen GO Dizzy implementation, as defined in [common.const](Miscellaneous-Info/#common.const):
```ini
; dizzy.zss states
StateDizzy = 5300
StateDizzyFallDown_standCrouch = 5301
StateDizzyFallDown_air = 5302
StateDizzyLyingDown = 5303
StateDizzyBirdsHelper = 5310
```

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
* **Training Mode** (`training`) practice special attacks and combos with training KFM by stupa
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

# <a name="installing">Installing and distributing</a>

## <a name="installing_engine">Installing the engine</a>

Latest Ikemen GO release is available for download at [this location](https://ci.appveyor.com/project/Windblade-GR01/ikemen-go), under `Artifacts` tab. The engine comes with sample content, so it's ready to use right after extracting it.

## <a name="installing_chars">Installing characters and stages</a>

Extract downloaded characters into `chars` directory and stages into `stages` directory. Character and stages also have to be added into *select.def* file (by default located in `data/select.def`, but the path can be changed by custom motifs, read below for more information)

Refer to default *select.def* file distributed with engine for detailed information how to add characters and stages.

## <a name="installing_motifs">Using motifs</a>

A motif is a custom configuration of the graphics and sounds used in the game's interface, as well as other things such as the character roster. The base motif is found in the *data/* directory. Custom motifs are placed as subdirectories under *data/*. For example, the "kfm" motif is placed in *data/kfm/* directory and can be assigned as `motif` in *save/config.json* or called via `-r` [command line argument](Miscellaneous-Info/#cmd).

Here's what a motif covers:
- character roster and stage list, character and stage parameters, basic modes settings (select.def)
- screenpack definition file with parameters that control graphics, sounds and music interface, customization options (system.def)
- storyboard files
- lifebar definition file with parameters that control fight screen graphics and sounds (fight.def)

To set the default motif, edit *save/config.json* file (equivalent to Mugen's *data/mugen.cfg*) with a text editor, and change "motif" setting to your motif path, e.g. *data/kfm/system.def*.

To install a downloaded motif, first extract the file into a new directory. Open that directory to see if there are files in it; if so, move that directory into Ikemen's *data/* directory. If there is a single directory instead, move that bottom-level directory into the *data/* directory.

## <a name="installing_customizing">Customizing and distributing motifs</a>

First things first, let's quote mugen system.def file:

***DO NOT MODIFY OR OVERWRITE MOTIF FILES***

Information like this is also present in mugen read me file. While not enforced, following this advice is even more important in Ikemen Go than it used to be in mugen, due to how often this engine is updated and how base files are meant to be used as a working example of new features. Keeping the content portable makes migration between versions much easier.

To make your own motif, create a subdirectory under *data/* with the name of your motif, and copy system.def into the new directory. If you'd like to edit any other files besides system.def, make copies of them in your motif directory and change them there. Any data file that doesn't exist in your motif directory will default to the one in the *data/* directory, so if you did not copy *select.def* over, *data/select.def* will be used when you run with your motif selected.

Fonts are search in directories in the following order:
- motif subdirectory
- *data/* directory (not recommended to keep custom fonts here)
- *font/* directory (not recommended to keep custom fonts here)

In other words the recommended place for custom fonts is inside your motif subdirectory, alongside all the other motif files (use relative paths to reference subdirectory, E.g. *font/myFont.def* referenced in *data/kfm/system.def* file will first check if the font is present in *data/kfm/font/myFont.def* path, before looking anywhere else)

Unless you're making a fullgame/compilation, do NOT distribute your motif with Ikemen GO executable or files that are not related to motif. The engine is available on different operating systems, so for many users convince of having an executable included in the package is meaningless. Files unrelated to motif makes migration between engine version harder for people that want to install your motif.

## <a name="installing_mugen">Updating mugen content</a>

Ikemen GO aims for full compatibility with characters, stages, storyboards, lifebars and screenpacks released for Mugen 1.0 and Mugen 1.1 (official engine releases). When it comes to Winmugen content the compatibility is meant to be at the same level as Mugen 1.1 (we're not aiming for better backward compatibility than mugen itself does). If something doesn't work it means that either the content itself is buggy (Ikemen Go engine and scripts are less tolerant for wrong syntax compared to mugen) or it's a compatibility issue that should be [reported here](https://github.com/Windblade-GR01/Ikemen-GO/issues) (if ticket for particular issue doesn't exist yet).

Characters and stages can use any of the new Ikemen GO features, regardless of `mugenversion` parameter set in their DEF files.

To maintain backward compatibility with mugen content, almost all Ikemen GO specific screenpack and lifebar features are disabled by default - after installing mugen motif you will get pretty much the same functionality as in vanilla mugen, with almost none of the Ikemen GO additions, such as [submenus](Screenpack-features/#submenus), new [game modes](Miscellaneous-Info/#modes), [tag](Miscellaneous-Info/#tag) and [ratio](Miscellaneous-Info/#ratio) team modes, [score](Miscellaneous-Info/#score) system, and many other features unique to Ikemen GO.

In order to update mugen motifs start by testing the engine, without replacing default screenpack and lifebar, to familiarize yourself with new functionalities. Ikemen GO comes with default motif files that can be used as a base for updating mugen screenpack and lifebars:
- *data/select.def*: character roster and stage list with comments explaining all the new character and stage parameters, as well as basic modes settings
- *data/system.def*: winmugen 240p screenpack definition file
- *data/mugen1/system.def*: mugen 1.0 720p screenpack definition file
- *data/big/system.def*: a version of mugen 1.0 720p screenpack with more slots
- *data/fight.def*: winmugen 240p lifebar definition file
- *data/mugen1/system.def*: mugen 1.0 720p lifebar definition file

Updating mugen motif is a matter of copying new motif sections and parameters over from one of the default Ikemen GO motif DEF files to your screenpack and/or lifebar DEF files, and adjusting their values as needed. They are all marked with *Ikemen feature* comment, for easier recognizing which parameters are unique to Ikemen GO. You don't need special knowledge to do so - any mugen screenpack or lifebar tutorial will teach you how to work with motifs.

As of today only new [lifebar features](Lifebar-features) have been fully documented. As mentioned in the [screenpack page](Screenpack-features), screenpack parameters won't be documented until the engine stabilize feature-wise. Until then everything related to these parameters may change without notice. Most of the new screenpack parameters have self-explanatory names though, so it should be fairly easy to use them despite lack of documentation.

`data/work` directory contains art and sound assets that can be easily imported to your custom screenpack and lifebar files using [Fighter Factory](http://fighterfactory.virtualltek.com/) program (*import.ffe* files can be used to automate assets importing).

## <a name="installing_updating">Updating to new engine version</a>

Updating to new version (if you use content that follows guidance present in this article) is a matter of moving over your motif subdirectory, *chars*, *sound*, *stage* folders and setting correct path in *save/config.json* `motif` setting. About a minute of work total.

# <a name="guardbreak">Guard Break mechanics</a>

Ikemen GO offers common solution for Guard Break (Guard Crush) mechanics, often found in commercial games.

When this feature is enabled in options, character looses Guard Points by blocking attacks. Once there are no Guard Points left, character goes into Guard Break state (short stun period in which they are vulnerable).

Guard Break functionality can be adjusted via `data/guardbreak.zss` file. Individual states listed there can be overridden by adding them to character's own code, and the negative states can be disabled on a per-character basis, by setting `Default.Enable.GuardBreak` to 0 in character's CNS file under [[Constants]](Character-features/#cns_constants) section.

Exact Guard Points damage value can be assigned directly in HitDef, via optional [guardpoints](State-controllers/#changed_hitdef_guardpoints) parameter. If omitted, it defaults to *hit_damage* (from HitDef `damage` parameter) multiplied by the value of `Default.LifeToGuardPointsMul` specified in `data/common.const`.

Guard Points will start to recover, if character menages to avoid pressure (blocking and receiving damage) for a while.

Amount of Guard Points to start with can be set via [guardpoints](Character-features#cns_data_guardpoints) parameter under character's cns [Data] section. If omitted, it defaults to *Life* parameter.

Guard Points can be optionally visualized by meter, via lifebar [[GuardBar]](Lifebar-features#new_guardbar) section. Blocking attacks decreases the meter (empty guard meter means that the character has no Guard Points left and is forced to Guard Break state)

State numbers reserved by Ikemen GO Guard Break implementation, as defined in [common.const](Miscellaneous-Info/#common.const):
```ini
; guardbreak.zss states
StateGuardBreakHit = 5400
StateGuardBreakRecover = 5401
```

# <a name="lua">Lua</a>

## <a name="lua_general">General information</a>

Ikemen GO engine is written in [golang](#https://golang.org/) programming language. On top of it the engine uses [Lua](#https://www.lua.org/) as an embedded scripting language, allowing the application functionality to be adjusted after it has been [built](#https://en.wikipedia.org/wiki/Software_build).

Among others, Lua scripts are responsible for following tasks:
- Logic behind everything that is displayed outside fight (including screenpack logic, which controls interface rendering)
- Features expanding match functionality: Stuff like continue screen, pause menu etc.)
- Game modes logic: The engine is responsible for actual fighting. Who will enter the match and what to do with the match result is handled by external Lua scripts.
- Game configuration

Default Lua scripts are available within `external/script` directory. Due to the fact that scripts are often updated and expanded between versions, any changes made to them locally may not be forward compatible with future engine releases (at least until the engine stabilizes feature wise). For this reason editing scrips directly is not recommended for normal players that use the engine as a Mugen replacement, but for full game makers who decide to branch off to tailor the scripts to work exactly as they need (or don't mind extra work in case of code conflicts).

Following sections briefly showcase some of the features that use Lua and at the same time don't require editing default Lua scripts directly. Article dedicated to [Arcade Paths / Story Mode arcs](Miscellaneous-Info/#arcs) also brings up the topic of external Lua scripts.

Explanation how Lua language works or how to edit default scripts to your liking is outside scope of this article. Refer to [Lua 5.1 reference manual](http://www.lua.org/manual/5.1/) and dedicated sites specializing in teaching programming languages instead (e.g. [1](https://somedudesays.com/2019/07/lua-tutorial-basics/), [2](https://www.tutorialspoint.com/lua/)).

## <a name="lua_unlock">Content unlocking</a>

Current iteration of Lua scripts support in-game unlocking of characters, stages and game modes via optional *select.def* and screenpack parameters.

**Character unlocking**

Characters locked via *select.def* `hidden` parameter can be unlocked using `unlock` parameter assigned in the same line. Everything that follows *unlock* parameter is treated as pure Lua code (which means it has to be very last parameter in line). Lua code condition is executed each time the mode is initiated and upon returning to main menu. It should return boolean data type. If the code evaluates to boolean *true* the character locked via select.def *hidden* parameter becomes selectable. If the character has been unlocked, but later on the condition returns *false*, such character becomes locked again.

***example 1***

Below is an example of unlocking SuaveDude character based on data gathered during matches (by default used for generating hiscores).

When the game is started, data present within *saves/stats.json* file is read into a Lua [table](https://www.tutorialspoint.com/lua/lua_tables.htm) called `stats` (table structure is the same as in json file). Let's say you want to unlock the character only if player has finished arcade mode (made it to the end defeating final boss) at least once. In such case unlocking condition (pasted right after `unlock =` parameter in *select.def* line that adds hidden character) can look for example as follows:

```lua
stats.modes ~= nil and stats.modes.arcade ~= nil and stats.modes.arcade.clear >= 1
```
Above code will return *true* if condition is met, unlocking SuaveDude as a result, or *false* if player has not finished arcade mode at least once or deleted old *stats.json* file. Appropriate table existence checks are needed before reading the value - otherwise script execution would crash if the subtable is missing)

***example 2***

Let's say we want to make SuaveDude available in all modes, but not in "Boss Rush". In such case the unlock condition can look like this (using one of the [listed functions](Miscellaneous-Info/#lua_triggers) that returns the same data as [GameMode](Triggers/#new_gamemode) trigger)
```lua
gamemode() ~= "bossrush"
```

***example 3***

Due to how [online play](Miscellaneous-Info/#netplay_general) works (only inputs being sent over, which means both players essentially need the same game, including exactly the same looking and behaving select screens), having additional condition that ensures that characters and stages are unlocked during netplay is recommended. `network()` function returns *true* only in online modes, so it can be used for this purpose, for example like this:
```lua
(--[[here goes normal condition for unlocking, like in example 1 and 2]]) or network()
```

***example 4***

As explained in *select.def*, character parameters are defined in the same line as the character itself, which limits complexity of code that can be written there. For this reason, for more complicated conditions, it's worth to prepare Lua [function](https://www.tutorialspoint.com/lua/lua_functions.htm) (loaded via [external modules](Miscellaneous-Info/#lua_modules) functionality) and call it instead.

```lua
--function declared via external module
function myFunction(myArgument)
  --any Lua code goes here. The function should return boolean data type (true or false)
end
```

**Stage unlocking**

As above but the select.def `unlock` parameter is assigned as stage parameter.

**Game Mode unlocking**

Game Modes can be locked in screenpack DEF file, under *[Title Info]* section, by using special `menu.unlock.<itemname>` parameter (where *\<itemname\>* should replaced with [itemname](Screenpack-features/#submenus) parameter associated with particular mode in main menu). Text assigned to this parameter is read as a pure Lua code and works in similar fashion to character and stages unlocking (mode will be visible only if the parameter is missing or if it returns true, otherwise the mode is hidden). Unlike characters and stages, game modes unlocking is runtime permanent (as soon as the mode is unlocked, the condition won't be checked again, until the game is restarted).

## <a name="lua_modules">External modules</a>

External lua scripts (let's call them *modules*) are meant to implement features coded in Lua without directly modifying scripts distributed with engine.

There are 3 alternative ways to load external modules. Modules are loaded after all default scripts in following order:
1. Any file with `lua` extension placed in `external/mods` directory will be loaded automatically (alphabetical order)
2. Paths to lua files can be added into *save/config.json* `Modules` table (in the same way as files are added to config.json `CommonStates`)
3. Screenpack can be distributed with its own lua file, referenced in DEF file, under `[Files]` section, via `module = path_to_lua_file` parameter

Keep in mind that despite external modules making your script changes portable (easy to share and not being overwritten by the engine itself upon update), we can't promise that these files will be always compatible with future engine iterations. For example functions overwritten by a module may be changed in a way that your code is not ready for. Ikemen GO Lua code itself could also benefit from a major refactoring effort, so if anyone will ever bother to do it, it could lead to major changes to the scripts flow and logic.

In most cases using modules requires good understanding of scripts distributed with the engine (you need to know how something has been implemented in order to override how it works or expand its current functionality). As an example here is an external module code that adds completely new game mode, without need to edit any of the existing Lua scripts.

```lua
-- main.t_itemname is a table that stores game mode initialization functions. Each key of this table corresponds to itemname used in screenpack DEF file.
-- The table can be appended like any other Lua table. After doing so your new mode will work correctly with screenpack menu system.
-- Refer to external/script/main.lua to familiarize yourself with how this table looks like (selecting one of the existing modes as a base may be a good idea).
-- Check main.f_default() function that lists pre-made game mode flags that makes mode configuration easier (by default almost all flags that control pre-made functionalities within start.lua are set to false, so they have to be enabled here, if you want to use them).
-- Below code is just an example, not something that is meant to be used as it is.
main.t_itemname.mynewmode = function()
	main.f_playerInput(main.playerInput, 1) --keep this in all single player modes
	main.t_pIn[2] = 1 --keep it like this if you want p1 to have control over p2 side team menu selection
	main.charparam = {ai = true, music = true, single = true, stage = true, time = true} --which select.def charparam should be used
	main.lifebar = {match = true, p2ai = true} --which lifebar elements should be rendered
	main.matchWins = {draw = {0, 0}, simul = {1, 1}, single = {1, 1}, tag = {1, 1}} --amount of rounds to win for each team side and team mode
	main.storyboard = {credits = true, gameover = true} --which storyboards should be active
	main.teamMenu = {
		{ratio = true, simul = true, single = true, tag = true, turns = true}, --which team modes should be selectable by P1 side
		{ratio = true, simul = true, single = true, tag = true, turns = true}, --which team modes should be selectable by P2 side
	}
	main.versusScreen = true --if versus screen should be shown
	main.txt_mainSelect:update({text = 'Select screen title text'})
	setGameMode('awesomemode') --change it to string that you want GameMode CNS trigger to return
	main.luaPath = 'data/myscreenpack/awesomemode.lua' --path to script executed by start.f_selectMode() function. Refer to this article for information how to write script like this: https://github.com/K4thos/Ikemen_GO/wiki/wipMiscellaneous-Info/#arcs
	return start.f_selectMode --assigns which function should be called after mode initialization (same functions is used by all default modes but it can be overriden, if you prefer to write your own code)
end
```

This is enough to make your external mode functional within engine. Don't forget to also add it to your screenpack DEF file, as explained in [this article](Screenpack-features/#submenus).

Since external modules code is loaded after default lua scripts, while having access to everything initiated before it, it's also possible to overwrite any function or table present in default script, without touching the file directly. The more intrusive the change is the higher chance that it won't be forward compatible though.

## <a name="lua_triggers">Lua "triggers"</a>

Full list of functions externalized by engine into Lua is not documented at this point (you will have to dive into existing scripts to learn their names and how to use them for now). Instead the below list is limited only to Lua functions that works pretty much the same way as CNS/ZSS triggers (useful for implementing more advanced [Arcade Paths / Story Mode arcs](Miscellaneous-Info/#arcs)). Functions without additional comment either work like CNS/ZSS trigger equivalents or are self explanatory. Triggers that in CNS return so called *boolean int* here returns *true* or *false* instead of 1 or 0. All functions are case sensitive. They work from within Lua both in-match and after match.

**Trigger Redirection**

Redirection returns *true* if it successfully finds *n-th* player, or *false* otherwise. Lua "trigger" functions code used after redirection will be executed via matched player/helper, as long as new redirection is not used.

- `player(n)`
- `parent(n)`
- `root(n)`
- `helper(n)`
- `target(n)`
- `partner(n)`
- `enemy(n)`
- `enemynear(n)`
- `playerid(n)`

**Trigger with CNS equivalents**

- `ailevel()`
- `alive()`
- `anim()`
- `animelemlength()`
- `animelemno(time_offset)`
- `animelemtime(element)`
- `animexist(animNo)`
- `animlength()`
- `animtime()`
- `attack()`
- `authorname()`
- `backedge()`
- `backedgebodydist()`
- `bottomedge()`
- `cameraposX()`
- `cameraposY()`
- `camerazoom()`
- `canrecover()`
- `combocount()`
- `command("command_name")`
- `consecutivewins()`
- `const("param_name")`
- `const240p(value)`
- `const480p(value)`
- `const720p(value)`
- `ctrl()`
- `defence()`
- `dizzy()`
- `dizzypoints()`
- `dizzypointsmax()`
- `drawgame()`
- `facing()`
- `firstattack()`
- `framespercount()`
- `frontedge()`
- `frontedgebodydist()`
- `frontedgedist()`
- `fvar()`
- `gameheight()`
- `gamemode()`
- `gametime()`
- `gamewidth()`
- `gethitvar("param_name")`
- `getplayerid(player_no)`
- `guardbreak()`
- `guardpoints()`
- `guardpointsmax()`
- `hitcount()`
- `hitdefattr()`: returns string starting with S, C or A, followed by hitdef attributes separated by commas e.g. *hitdefattr() == "S, HT"*
- `hitfall()`
- `hitover()`
- `hitoverridden()`
- `hitpausetime()`
- `hitshakeover()`
- `hitvelX()`
- `hitvelY()`
- `id()`
- `incustomstate()`
- `indialogue()`
- `inguarddist()`
- `isasserted("flag_name")`
- `ishelper(optional_id)`
- `ishometeam()`
- `ishost()`
- `leftedge()`
- `life()`
- `lifemax()`
- `localscale()`
- `lose()`
- `loseko()`
- `losetime()`
- `majorversion()`
- `map("map_name")`
- `matchno()`
- `matchover()`
- `memberno()`
- `movecontact()`
- `movecountered()`
- `moveguarded()`
- `movehit()`
- `movereversed()`
- `movetype()`
- `name(optional_playerno)`: optional argument value changes the trigger to work as equivalent of CNS *P1Name*, *P2Name*, *P3Name*, *P4Name* (relative to currently redirected player)
- `numenemy()`
- `numexplod(optional_id)`
- `numhelper(optional_id)`
- `numpartner()`
- `numproj()`
- `numprojid(id)`
- `numtarget(id)`
- `p2bodydistX()`
- `p2bodydistY()`
- `p2distX()`
- `p2distY()`
- `p2life()`
- `p2movetype()`
- `p2stateno()`
- `p2statetype()`
- `palno()`
- `parentdistX()`
- `parentdistY()`
- `pausetime()`
- `physics()`
- `playeridexist(id)`
- `playerno()`
- `posX()`
- `posY()`
- `power()`
- `powermax()`
- `prevstateno()`
- `projcanceltime(id)`
- `projcontacttime(id)`
- `projguardedtime(id)`
- `projhittime(id)`
- `ratiolevel()`
- `receiveddamage()`
- `receivedhits()`
- `redlife()`
- `rightedge()`
- `rootdistX()`
- `rootdistY()`
- `roundno()`
- `roundsexisted()`
- `roundstate()`
- `roundtype()`
- `score()`
- `scoretotal()`
- `screenheight()`
- `screenposX()`
- `screenposY()`
- `screenwidth()`
- `selfanimexist(anim_no)`
- `selfstatenoexist(state_no)`
- `stagebackedge()`
- `stageconst()`
- `stagefrontedge()`
- `stagetime()`
- `stagevar("param_name")`
- `standby()`
- `stateno()`
- `statetype()`
- `sysfvar(var_no)`
- `sysvar(var_no)`
- `teamleader()`
- `teammode()`
- `teamside()`
- `teamsize()`
- `tickspersecond()`
- `time()`
- `timeelapsed()`
- `timemod(value)`
- `timeremaining()`
- `timetotal`
- `topedge()`
- `uniqhitcount()`
- `var(var_no)`
- `velX()`
- `velY()`
- `win()`
- `winhyper()`
- `winko()`
- `winperfect()`
- `winspecial()`
- `wintime()`

**Lua/debug only triggers**

- `animelemcount()`
- `animelemtimesum()`
- `animtimesum()`
- `animowner()`
- `attack()`
- `continue()`
- `defence()`
- `displayname()`
- `gameend()`
- `gamespeed()`
- `lasthitter(team_side)`
- `localcoord()`
- `matchtime()`
- `network()`
- `paused()`
- `roundover()`
- `roundstart()`
- `selectno()`
- `spritegroup()`
- `spritenumber()`
- `stateowner()`
- `stateownerid()`
- `stateownername()`
- `tickcount()`
- `vsync()`
- `winnerteam()`

## <a name="lua_troubleshooting">Troubleshooting scripts</a>

Regardless of what kind of Lua code you're working on it's useful to have a way to dynamically print the result of it on screen. In order to do so start Ikemen Go with any command-line interpreter ([Command Prompt](https://en.wikipedia.org/wiki/Cmd.exe) on Windows, Terminal on unix, etc.). On Windows the easiest way to do it is creating a [batch file](https://en.wikipedia.org/wiki/Batch_file).

Use Lua `print()` function to print out values or calculations on those values to command-line window. Basic information how to use it can be found in [this tutorial](https://somedudesays.com/2019/07/lua-tutorial-basics/).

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

# <a name="buttons">New buttons</a>

Ikemen GO supports 2 more button assignments: `d` and `w`. By default they're declared in common.cmd file and are used by common tag  code (tag.zss) to switch tag team players.

# <a name="states">Negative states</a>

In MUGEN each character has three special states, numbered -1, -2, and -3, constantly monitored without the character having to be in them. Once declared in one file they can't be assigned again in different file.

State -1 generally contains state controllers that determine state transition rules based on user input (commands). State -2 contains other state controllers that need to be checked every tick. State -3 contains state controllers which are checked every tick unless the player is temporarily using another player's state data (for instance, when the player is being thrown). If the character is a "helper" character, i.e., spawned by the Helper state controller, that character will not have the special states -3 and -2. The helper character will not have the special state -1 either, unless it has keyctrl parameter enabled.

Ikemen GO works similarly but doesn't restrict negative statedef assignment just to one file - if statedef declaration is found in multiple files, extra states will be appended on top of existing ones (this allows for example to use common1.cns file for global code that affects all characters that reference this file). Ikemen GO also offers additional -4 statedef that works like -1, but is not halted by Pause/SuperPause and can be used by helpers without any limitations (even if keyctrl is set to 0). [keyctrl](State-controllers/#changed_helper_keyctrl) parameter can be used to enable helper to inherit other root's negative states.

States in Ikemen GO are loaded in this order: `-4`, `-3`, `-2`, `-1`, `normal states`

# <a name="netplay">Netplay</a>

## <a name="netplay_general">General information</a>

In Ikemen Go there are no dedicated servers, one player hosts and the other connects. Ikemen's netcode is your typical delay-based netcode. Because of how peer-to-peer netplay works (the engine only sends inputs and waits to the other player to receive them), both players essentially need the same game and configuration (all options from `Game Settings` and `Engine Settings` should not differ, e.g. speed, life, time etc. Video, Audio, and Input settings can be unique to each game since they don't affect gameplay)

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

When this feature is enabled in options, percentage of the amount of damage character receives from a hit adds into Red Life value.

Exact Red Life value can be assigned directly in HitDef, via optional [redlife](State-controllers/#changed_hitdef_redlife) parameter. If omitted, it defaults to hit_damage (from HitDef damage parameter) multiplied by the value of `Default.LifeToRedLifeMul` specified in `data/common.const`. *TargetLifeAdd* damage also adds into Red Life and is multiplied by this constant.

Red Life will start to recover, if character is tagged out (has `Standby` flag assigned by [TagOut](State-controllers/#new_tagout) sctrl). Character's normal Life is recovered alongside Red Life. Life regeneration implementation can be adjusted via `data/tag.zss` file.

Dedicated state controllers can be used to manually control red life value: [TargetRedLifeAdd](State-controllers/#new_targetredlifeadd), [RedLifeAdd](State-controllers/#new_redlifeadd), [RedLifeSet](State-controllers/#new_redlifeset).

Red Life can be optionally visualized under [LifeBar] section, via [pX.red](Lifebar-features/#existing_lifebar_redlife) element. Since life recovery happens (by default) only when character is tagged out, visualizing Red Life only makes sense for [[Tag LifeBar]](Lifebar-features#new_taglifebar) section and its variants.

# <a name="save">Save files</a>

Configuration, game stats and replays are stored in save directory.

# <a name="score">Score system</a>

Ikemen GO has in-engine support for scores that is flexible enough to allow creating both Capcom vs SNK 2 style GP System (float values, same move affecting both attacker's and opponent's score) as well as traditional Street Fighter style scores. Values can be assigned directly in HitDef sctrl, scores are remembered between matches, lifebar def file has now [Score] section, where you can adjust how it will be rendered in-game.

By default the engine is also distributed with score.zss file, which contains global code that works for all characters without patching, implementing default score rewards (HitDef score assignment prevents default score reward for damage dealt).

The default score reward system is easy to edit (score.zss has self-explanatory code, thanks to the extensive use of dedicated triggers and named maps), follows score rewards known from classic Capcom fighting games (designed after Street Fighter Alpha 3, tracks everything that game gave score rewards for, using roughly the same values), and is tied to damage in order to give comparable results to all mugen characters.

# <a name="tag">Tag Team mode</a>

New team mode option meant to be used with CNS/ZSS code that implements Tag system. The engine is distributed with `data/tag.zss` file, containing global tag code that works for all characters without patching. Individual states from this file can be overridden by adding them to character's own code, and the negative states can be disabled on a per-character basis, by setting `Default.Enable.Tag` to 0 in character's CNS file under [[Constants]](Character-features/#cns_constants) section.

[TeamMode](Triggers/#changed_teammode) trigger recognizes this team mode as `Tag`. Unlike Simul mode, AI of the characters controlled by the player side is disabled.

To enable Tag Mode option add following line to screenpack DEF file, under [Select Info]:
```ini
teammenu.itemname.tag = Tag ;or other name that you want to display in team selection screen
```

Ikemen GO is distributed with barebones implementation of tag system that by default allows players to switch only when point character is having control, staying on the ground, and is not being hit. This code can be used as a base code for custom tag implementations.

If you're using some other tag system, default zss file assignment in [CommonStates](Miscellaneous-Info/#CommonStates) should be removed from config.json (or replaced with another CNS/ZSS file that handles this task, if the external tag system is meant to be installed this way - refer to readme file distributed with tag system of your choice)

State numbers reserved by Ikemen GO tag implementation, as defined in [common.const](Miscellaneous-Info/#common.const):
```ini
; tag.zss states
StateTagEnteringScreen = 5600
StateTagLeavingScreen = 5610
StateTagWaitingOutside = 5611
StateTagJumpingIn = 5620
StateTagLanding = 5621
```

# <a name="zss">ZSS file format</a>

ZSS (Zantei State Script), added in IKEMEN GO, is a state description format that can be used instead of CNS. The basic structure is the same as CNS, but the syntax is significantly different.

Almost all CNS descriptions can be replaced with ZSS, and local variables and functions can be used as features that are not available in CNS. ZSS could be useful for the people who:
* Feel that the CNS format is redundant.
* Want to compress or reuse code.
* Don't like to describe complicated processes many times.
* Have programming experience.

For a reference check out kfmZ character and default zss files distributed with the engine, located in data directory.

Full ZSS documentation is available here: https://github.com/Windblade-GR01/Ikemen_GO/wiki/ZSS
