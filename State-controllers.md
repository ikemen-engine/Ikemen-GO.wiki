- [New state controllers](State-controllers/#new)
  * [AssertCommand](State-controllers/#new_assertcommand) (nightly build only)
  * [AssertInput](State-controllers/#new_assertinput)
  * [Dialogue](State-controllers/#new_dialogue)
  * [Camera](State-controllers/#new_camera)
  * [DizzySet](State-controllers/#new_dizzyset)
  * [DizzyPointsAdd](State-controllers/#new_dizzypointsadd)
  * [DizzyPointsSet](State-controllers/#new_dizzypointsset)
  * [GuardBreakSet](State-controllers/#new_guardbreakset)
  * [GuardPointsAdd](State-controllers/#new_guardpointsadd)
  * [GuardPointsSet](State-controllers/#new_guardpointsset)
  * [Height](State-controllers/#new_height) (nightly build only)
  * [HitScaleSet](State-controllers/#new_hitscaleset)
  * [LifebarAction](State-controllers/#new_lifebaraction)
  * [LoadFile](State-controllers/#new_loadfile)
  * [MapAdd](State-controllers/#new_mapadd)
  * [MapSet](State-controllers/#new_mapset)
  * [MatchRestart](State-controllers/#new_matchrestart)
  * [ModifyBGCtrl](State-controllers/#new_modifybgctrl)
  * [ModifyChar](State-controllers/#new_modifychar) (nightly build only)
  * [ModifyStageVar](State-controllers/#new_modifystagevar)
  * [ParentMapAdd](State-controllers/#new_parentmapadd)
  * [ParentMapSet](State-controllers/#new_parentmapset)
  * [PlayBgm](State-controllers/#new_playbgm)
  * [PrintToConsole](State-controllers/#new_printtoconsole)
  * [RedLifeAdd](State-controllers/#new_redlifeadd)
  * [RedLifeSet](State-controllers/#new_redlifeset)
  * [RemapSprite](State-controllers/#new_remapsprite)
  * [RootMapAdd](State-controllers/#new_rootmapadd)
  * [RootMapSet](State-controllers/#new_rootmapset)
  * [RootVarAdd](State-controllers/#new_rootvaradd)
  * [RootVarSet](State-controllers/#new_rootvarset)
  * [RoundTimeAdd](State-controllers/#new_roundtimeadd)
  * [RoundTimeSet](State-controllers/#new_roundtimeset)
  * [SaveFile](State-controllers/#new_savefile)
  * [ScoreAdd](State-controllers/#new_scoreadd)
  * [TagIn](State-controllers/#new_tagin)
  * [TagOut](State-controllers/#new_tagout)
  * [TargetDizzyPointsAdd](State-controllers/#new_targetdizzypointsadd)
  * [TargetGuardPointsAdd](State-controllers/#new_targetguardpointsadd)
  * [TargetRedLifeAdd](State-controllers/#new_targetredlifeadd)
  * [TargetScoreAdd](State-controllers/#new_targetscoreadd)
  * [TeamMapAdd](State-controllers/#new_teammapadd)
  * [TeamMapSet](State-controllers/#new_teammapset)
  * [Text](State-controllers/#new_textrender)
- [Changes to state controllers](State-controllers/#changed)
  * [All states](State-controllers/#changed_all)
    + [fightfx actions](State-controllers/#changed_all_fightfx)
    + [RedirectID](State-controllers/#changed_all_redirectid)
  * [AllPalFx parameters](State-controllers/#changed_allpalfx)
    + [invertblend](State-controllers/#changed_allpalfx_invertblend)
  * [AngleDraw parameters](State-controllers/#changed_angledraw)
    + [RescaleClsn](State-controllers/#changed_angledraw_rescaleclsn) (nightly build only)
  * [AppendToClipboard, DisplayToClipboard](State-controllers/#changed_clipboard)
  * [AssertSpecial parameters](State-controllers/#changed_assertspecial)
    + [AnimateHitpause](State-controllers/#changed_assertspecial_animatehitpause) (nightly build only)
    + [AnimFreeze](State-controllers/#changed_assertspecial_animfreeze)
    + [AutoGuard](State-controllers/#changed_assertspecial_autoguard)
    + [GlobalNoKo](State-controllers/#changed_assertspecial_globalnoko)
    + [IgnoreClsn2Push](State-controllers/#changed_assertspecial_ignoreclsn2push) (nightly build only)
    + [Immovable](State-controllers/#changed_assertspecial_immovable) (nightly build only)
    + [NoAiLevel](State-controllers/#changed_assertspecial_noailevel)
    + [NoAirJump](State-controllers/#changed_assertspecial_noairjump)
    + [NoBrake](State-controllers/#changed_assertspecial_nobrake)
    + [NoCrouch](State-controllers/#changed_assertspecial_nocrouch)
    + [NoDizzyPointsDamage](State-controllers/#changed_assertspecial_nodizzypointsdamage)
    + [NoFastRecoverFromLieDown](State-controllers/#changed_assertspecial_nofastrecoverfromliedown)
    + [NoFallCount](State-controllers/#changed_assertspecial_nofallcount)
    + [NoFallDefenceUp](State-controllers/#changed_assertspecial_nofalldefenceup)
    + [NoGetUpFromLieDown](State-controllers/#changed_assertspecial_nogetupfromliedown)
    + [NoGuardKo](State-controllers/#changed_assertspecial_noguardko)
    + [NoGuardDamage](State-controllers/#changed_assertspecial_noguarddamage)
    + [NoGuardPointsDamage](State-controllers/#changed_assertspecial_noguardpointsdamage)
    + [NoHardcodedKeys](State-controllers/#changed_assertspecial_nohardcodedkeys)
    + [NoHitDamage](State-controllers/#changed_assertspecial_nohitdamage)
    + [NoInput](State-controllers/#changed_assertspecial_noinput)
    + [NoIntroReset](State-controllers/#changed_assertspecial_nointroreset)
    + [NoJump](State-controllers/#changed_assertspecial_nojump)
    + [NoKo](State-controllers/#changed_assertspecial_noko)
    + [NoKoVelocity](State-controllers/#changed_assertspecial_nokovelocity)
    + [NoMakeDust](State-controllers/#changed_assertspecial_nomakedust)
    + [NoPowerBarDisplay](State-controllers/#changed_assertspecial_nopowerbardisplay)
    + [NoStand](State-controllers/#changed_assertspecial_nostand)
    + [NoTurnTarget](State-controllers/#changed_assertspecial_noturntarget)
    + [PostRoundInput](State-controllers/#changed_assertspecial_postroundinput)
    + [RoundFreeze](State-controllers/#changed_assertspecial_roundfreeze)
    + [RoundNotSkip](State-controllers/#changed_assertspecial_roundnotskip)
  * [AttackDist parameters](State-controllers/#changed_attackdist)
    + [back](State-controllers/#changed_attackdist_back) (nightly build only)
  * [ChangeAnim parameters](State-controllers/#changed_changeanim)
    + [ReadPlayerID](State-controllers/#changed_changeanim_readplayerid)
  * [DefenceMulSet parameters](State-controllers/#changed_defencemulset)
    + [MulType](State-controllers/#changed_defencemulset_multype)
    + [OnHit](State-controllers/#changed_defencemulset_onhit)
  * [EnvShake parameters](State-controllers/#changed_envshake)
    + [Mul](State-controllers/#changed_envshake_mul)
  * [Explod parameters](State-controllers/#changed_explod)
    + [AnimElem](State-controllers/#changed_explod_animelem)
    + [AnimElemLooped](State-controllers/#changed_explod_animelemlooped)
    + [FocalLength](State-controllers/#changed_explod_focallength)
    + [PalFx](State-controllers/#changed_explod_palfx)
    + [Projection](State-controllers/#changed_explod_projection)
    + [RemoveOnChangeState](State-controllers/#changed_explod_removeonchangestate)
    + [under](State-controllers/#changed_explod_under)
    + [window](State-controllers/#changed_explod_window)
  * [Helper parameters](State-controllers/#changed_helper)
    + [ExtendsMap](State-controllers/#changed_helper_extendsmap)
    + [Immortal](State-controllers/#changed_helper_immortal)
    + [InheritChannels](State-controllers/#changed_helper_inheritchannels)
    + [InheritJuggle](State-controllers/#changed_helper_inheritjuggle)
    + [keyctrl](State-controllers/#changed_helper_keyctrl)
    + [KOVelocity](State-controllers/#changed_helper_kovelocity)
    + [Preserve](State-controllers/#changed_helper_preserve)
    + [Standby](State-controllers/#changed_helper_standby)
  * [HitDef parameters](State-controllers/#changed_hitdef)
    + [DizzyPoints](State-controllers/#changed_hitdef_dizzypoints)
    + [envshake.mul](State-controllers/#changed_hitdef_envshakemul)
    + [forcecrouch](State-controllers/#changed_hitdef_forcecrouch) (nightly build only)
    + [fall.envshake.mul](State-controllers/#changed_hitdef_fallenvshakemul)
    + [GuardPoints](State-controllers/#changed_hitdef_guardpoints)
    + [guard.dist.back](State-controllers/#changed_hitdef_guard_dist_back) (nightly build only)
    + [guard.sparkangle](State-controllers/#changed_hitdef_guardsparkangle)
    + [guardsound.channel](State-controllers/#changed_hitdef_guardsoundchannel)
    + [hitsound.channel](State-controllers/#changed_hitdef_hitsoundchannel)
    + [RedLife](State-controllers/#changed_hitdef_redlife)
    + [Score](State-controllers/#changed_hitdef_score)
    + [sparkangle](State-controllers/#changed_hitdef_sparkangle)
    + [TeamSide](State-controllers/#changed_hitdef_teamside)
  * [HitOverride parameters](State-controllers/#changed_hitoverride)
    + [KeepState](State-controllers/#changed_hitoverride_keepstate)
  * [ModifyExplod parameters](State-controllers/#changed_modifyexplod)
    + [anim](State-controllers/#changed_modifyexplod_anim)
    + [ignorehitpause](State-controllers/#changed_modifyexplod_ignorehitpause)
    + [space](State-controllers/#changed_modifyexplod_space)
    + [under](State-controllers/#changed_modifyexplod_under)
  * [PalFx parameters](State-controllers/#changed_palfx)
    + [invertblend](State-controllers/#changed_palfx_invertblend)
    + [sinmul](State-controllers/#changed_palfx_sinmul)
    + [sincolor](State-controllers/#changed_palfx_sincolor)
  * [PlaySnd parameters](State-controllers/#changed_playsnd)
    + [Priority](State-controllers/#changed_playsnd_priority)
  * [Projectile parameters](State-controllers/#changed_projectile)
    + [ProjRescaleClsn](State-controllers/#changed_projectile_projrescaleclsn) (nightly build only)
    + [ProjAngle](State-controllers/#changed_projectile_projangle)
  * [ScreenBound parameters](State-controllers/#changed_screenbound)
    + [StageBound](State-controllers/#changed_screenbound_stagebound)
  * [SelfState parameters](State-controllers/#changed_selfstate)
    + [ReadPlayerID](State-controllers/#changed_selfstate_readplayerid)
  * [TargetLifeAdd parameters](State-controllers/#changed_targetlifeadd)
    + [Dizzy](State-controllers/#changed_targetlifeadd_dizzy)
  * [Zoom parameters](State-controllers/#changed_zoom)
    + [CameraBound](State-controllers/#changed_zoom_camerabound)
    + [StageBound](State-controllers/#changed_zoom_stagebound)
    + [Time](State-controllers/#changed_zoom_time)

# <a name="new">New state controllers</a>

## <a name="new_assertcommand">AssertCommand</a> (nightly build only)

This controller allows (de)activating the player's commands without any button presses. If the player has multiple commands with the same name, the controller will affect all of them.

>Required parameters:  
>name = *command_name* (string)  
>String specifying the command to assert.  
>  
>Optional parameters:  
>buffertime = *time* (int)  
>How long the command will be active for.  

```ini
[State Test]
type = AssertCommand
trigger1 = time = 10
name = "QCF_x"
buffertime = 5
```

## <a name="new_assertinput">AssertInput</a>

This controller allows you to assert up to three input flags simultaneously via single sctrl. Similarly to AssertSpecial, there is no limit how many times this controller is called. Each flag will be automatically "de-asserted" at every game tick, so you must assert a flag for each tick that you want it to be active. Ikemen interprets input flags the same was as if corresponding input keys were pressed.

>Required parameters:  
>flag = *flag_name* (string)  
>String specifying the flag to assert.  
>  
>Optional parameters:  
>flag2 = *flag2_name* (string)  
>An optional flag to assert.  
>  
>flag3 = *flag3_name* (string)  
>Another optional flag to assert.  
>  
>Details:  
>The flag name can be one of the following input keys (case sensitive):  
>U, D, L, R, a, b, c, x, y, z, s, d, w, m  

## <a name="new_camera">Camera</a>

Changes the camera position and the way players interact with screen and stage edges. **This SCTRL is still experimental and subject to possible changes, there is no guarantee this will be supported as is in future IKEMEN Go versions.**

>Required parameters:  
>view = "*map_name*" (string)  
>Specifies the type of view to implement. 
>  View: Can be "Fighting", "Follow" or "Free". Fighting works like common MUGEN camera, Follow anchors the camera to a specific player/helper and 
>  follows it, and Free is not bound to anything other than own camera limitations.
>  Pos: X (float), Y (float). This should be used during Free view, as this lets a character directly control the camera position values.
>  FollowID: ID (int). When in Follow view and a player/helper ID is specified in this parameter, camera will start following that player/helper.

>  When in Free view, Screenbound and Movecamera will not influence camera or char positions. Follow view will only be influenced by 
>  Screenbound/Movecamera from the player being followed (this might change in the future).

## <a name="new_dialogue">Dialogue</a>

Assigns a dialogue data to be displayed either right before lifebar calls fight during first round (last frame of  RoundState = 1) or at the last active frame of the final round (RoundState = 4, right before screen starts fading out). If more than 1 player calls this sctrl, who will end up initiating dialogue is chosen randomly.

>Required parameters:  
>textX = "*dialogue_info*" (string)  
>String containing information needed for displaying dialogue. There can be multiple *text* parameters assigned, each suffixed with numbers in ascending order. The parameter stores both text, as well as optional tokens (enclosed in <> brackets) for controlling other aspects of dialogue (listed below).
>  
>Optional parameters:  
>hidebars = *bars_flag* (int)  
>Set to nonzero to hide lifebars as soon as the sctrl is called (by default lifebar is hidden only when actual dialogue starts).  
>  
>force = *force_flag* (int)  
>Set to nonzero to force dialogue start immediately, ignoring normal rules.  

How the rendered dialogue will look like (positioning, default face sprites, background definition, default time between text etc.) is controlled by `[Dialogue Info]` screenpack parameters (refer to system.def distributed with engine for a working example). By default player who called the state controller will use screenpack parameters prefixed with *p1* and his *enemy(0)* will be assigned to use *p2* parameters (this is adjustable via text tokens).

With appropriate screenpack parameters it's possible to skip to the next *text* parameter during dialogue via button press, without ending it all together. If this screenpack group is missing, dialogue won't be initiated at all (`enabled` parameter defaults to 0).

**Optional text tokens**

Tokens prefixed with *pX* (where X is 1 or 2) refers to screenpack `[Dialogue Info]` parameters prefixed the same way. Some tokens accepts *redirection* argument that points to which player assets (sprite, sound, anim, state) should be used.

Following redirection are supported:
- `self`: redirects to player that called the sctrl
- `playerno(X)`: redirects to [playerno](Triggers/#new_playerno) X
- `enemy(X)`: redirects to enemy X of the player that called the sctrl (defaults to 0, the first enemy, if bracket is ommiteed)
- `partner(X)`: redirects to partner X of the player that called the sctrl (defaults to 0, the first partner, if bracket is ommiteed)
- `enemyname(name)`: redirects to the enemy with matching name (the internal `name` parameter specified in .DEF file)
- `partnername(name)`: redirects to the partner with matching name (the internal `name` parameter specified in .DEF file)

Token list:
- `<pX>`: changes which dialogue box side (replace X with 1 or 2) should be used to render text. Defaults to p1 side.
- `<pXname=name>`: changes pX side name displayed during dialogue to the string within quotation marks
- `<pXname=redirection>`: changes pX side name displayed during dialogue to the redirected player displayname (as specified in displayname parameter within the .DEF file)
- `<pXface=redirection,group_no,sprite_no>`: changes pX side sprite group and index that should be used to render face portrait. Defaults to sprite numbers assigned via screenpack (also defaults to these numbers if specified ones are missing, unless *group_no* is set to -1 - in such case face rendering is completely disabled).
- `<sound=redirection,group_no,sound_no,volumescale>`: plays back a sound. *volumescale* argument is optional (defaults to 100).
- `<anim=redirection,anim_no>`: changes the action number of the player's animation
- `<state=redirection,state_no>`: changes the state number of the player
- `<map=redirection,map_name,value,map_type>`: modifies player's map. *map_type* controls what kind of operation on map should be performed (`set`: equivalent of [MapSet](State-controllers/#new_mapset), `add`: equivalent of [MapAdd](State-controllers/#new_mapadd)), 
- `<displayname=redirection>`: part of the dialogue text replaced automatically with redirected player displayname (as specified in displayname parameter within the .DEF file)
- `<wait=ticks>`: amount of ticks delay before sctrl resume further text parameter parsing

As an example, below code showcases Symphony of the Night (in)famous cutscene recreated with Dialogue sctrl, using various advanced tokens (keep in mind that in most cases, when you don't have to switch face sprites, play voiceovers or adjust timings, the only commonly used *text* token is `<pX>`)

Click on the image to watch the video corresponding to below code.

[![IMAGE ALT TEXT](http://img.youtube.com/vi/BbUnJT9KnnU/0.jpg)](http://www.youtube.com/watch?v=BbUnJT9KnnU "Ikemen GO SotN cutscene")

```ini
[State 191, Dialogue]
type = Dialogue
trigger1 = enemy,Name="Demitri Maximoff"
hidebars = 1
text1 = "<p1><p1face=self,9100,0><p2face=enemy,9100,4><sound=self,9100,0>Die monster.<wait=60> You don't belong in this world!"
text2 = "<p2><sound=enemy,9100,0>It was not by my hand that I am once again given flesh.<wait=120> I was called here by humans, who wish to pay me tribute.<wait=170>"
text3 = "<p1><p1face=self,9100,1><sound=self,9100,1>Tribute!?!<wait=30> You steal men's souls, and make them your slaves!<wait=90>"
text4 = "<p2><p2face=enemy,9100,2><sound=enemy,9100,1>Perhaps the same could be said of all religions...<wait=30>"
text5 = "<p1><p1face=self,9100,7><sound=self,9100,2>Your words are as empty as your soul!<wait=80><p1face=self,9100,4> Mankind ill needs a savior such as you!<wait=70>"
text6 = "<p2><p2face=enemy,9100,5><sound=enemy,9100,2>What is a man?<wait=75><p1face=self,9100,2> A miserable little pile of secrets!<wait=75> But enough talk...<wait=30> Have at you!"

[State 180, Dialogue]
type = Dialogue
trigger1 = Win && enemy,Name="Demitri Maximoff"
text1 = "<p2><p1face=self,9100,6><p2face=enemy,9100,3><sound=enemy,9200,0><anim=self,0><state=enemy,5500>How?<wait=120> How is that I have been so defeated?<wait=120>"
text2 = "<p1><p1face=self,9100,3><sound=self,9200,0><displayname=enemy>, you have been doomed ever since you lost the ability to love.<wait=20>"
text3 = "<p2><p2face=enemy,9100,0><sound=enemy,9200,1>Ah...<wait=90> sarcasm.<p1face=self,9100,5><wait=40><state=self,186>"
```

## <a name="new_dizzyset">DizzySet</a>

Sets the player's Dizzy flag. For the duration that this flag is set, combo hit counter does not reset and the combo count lifebar text will stay on screen. 

>Required parameters:  
>value = *dizzy_flag* (int)  
>Set to nonzero to add Dizzy flag, or 0 to remove it.  

## <a name="new_dizzypointsadd">DizzyPointsAdd</a>

Adds the specified amount to the player's dizzy points.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is the number to add to the player's dizzy points.  

## <a name="new_dizzypointsset">DizzyPointsSet</a>

Sets the amount of dizzy points that the player has.

>Required parameters:  
>value = *set_amt* (int)  
>*set_amt* is the new value to set the player's dizzy points to.  

## <a name="new_guardbreakset">GuardBreakSet</a>

Sets the player's Guard Break flag.

>Required parameters:  
>value = *break_flag* (int)  
>Set to nonzero to add Guard Break flag, or 0 to remove it.  

## <a name="new_guardpointsadd">GuardPointsAdd</a>

Adds the specified amount to the player's guard points.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is the number to add to the player's guard points.  

## <a name="new_guardpointsset">GuardPointsSet</a>

Sets the amount of guard points that the player has.

>Required parameters:  
>value = *set_amt* (int)  
>*set_amt* is the new value to set the player's guard points to.  

## <a name="new_height">Height</a> (nightly build only)

Temporarily changes the vertical size of the player's "push box" for 1 frame. Similar to Width in function. A positive value will make the box larger, and a negative one will make it smaller.

>Required parameters:  
>value = *top_extra_size, bottom_extra_size* (int)

```ini
[State Test]
type = Height
trigger1 = P2StateType = L
value = 0, -30
```
## <a name="new_hitscaleset">HitScaleSet</a>

Configures the damage scales based on the parameters provided.
Hitscale effects stacks multiplicatively (being applied on each hit and the cumulative effect can be calculated by multiplying the effects together)
If there is a HitScale for a specific ID it takes priority over the default one.

The damage scale gets reset once the enemy char leaves hit state.

**Required Parameters:**
- **affects** `string array` Valid values are: "damage", "hitTime" and "pauseTime"

(Only 1, `mul` or `add` is required, but both can be used)

- **mul** `float` Damage multiplier. For example a **mul** of 0.5 halves the damage.

- **add** `floar` Value to add to the damage.

**Optional Parameters:**
- **id** `int` Makes hitScale affect only the specified target.

- **addType** `string` Specifies how **add** and **mul** interact. (Defaults to "MulFirst")
  - `"AddFirst"` Applies **add** then multiplies the damage by **mul**.
  - `"MulFirst"` Multiplies the damage by **mul** the adds **add**.

- **min** `float` Minimum damage scale. (Percentage)

- **max** `float` Maximum damage scale, takes into account both **mul** and 

- **reset** `0|1|2`
  - `0` Does nothing.
  - `1` Ignores the active scale value for the next time a target is hit.
  -  `2` Resets all the active damage scaling for your targets.

- **force** `bool` Apiles the damage scaling without waiting for the enemy to be hit.

## <a name="new_lifebaraction">LifebarAction</a>

Displays text/sprites/anims synchronized with each other, using [lifebar data](Lifebar-features/#new_action). The intended use case is implementation of messages, often found in commercial fighting games.

>Required parameters:  
>none  
>  
>Optional parameters:  
>top = *top_flag* (int)  
>Set to nonzero to move the message on top of the messages queue (by default new messages is appended as the end).  
>  
>time = *time_set* (int)  
>Specifies how long in ticks the message should be displayed. Defaults to time assigned by lifebar DEF file.  
>  
>timemul = *time_mul* (float)  
>Specifies the desired time multiplier. For instance, *time_mul* of 0.5 halves the time in which the message is displayed.
>  
>anim = *anim_no* (int)  
>Specifies the number of the animation that should be used as a message (declared in lifebar DEF file).  
>  
>spr = *group_no*, *sprite_no* (int, int)  
>Values correspond to the identifying pair assigned to sprite in the lifebar sff file.  
>  
>snd = *group_no*, *sound_no* (int, int)  
>Values correspond to the identifying pair assigned to sound in the lifebar snd file.  
>  
>text = *"message"* (string)  
>Text to be rendered as a message.  

Refer to *data/action.zss* file and default lifebar distributed with engine for a working example.

## <a name="new_loadfile">LoadFile</a>

Loads the specified data and overrides the data of the execution character. Note that all the data before reading will disappear.

>Required parameters:  
>savedata = *var_type* (string)  
>Specifies the data type that should be read. Valid values for var_type are "var", "fvar", and "map".  
>  
>path = "*save_path*" (string)  
>Specifies the path of the file to be read (relative to the character folder). An error occurs if you make a mistake in the path.  

```ini
[State Test]
type = LoadFile
trigger1 = time = 10
savedata = var
path = "kfm.gob"
```

## <a name="new_mapadd">MapAdd</a>

Adds value to player's map.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we add value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to add to the map.  

## <a name="new_mapset">MapSet</a>

Sets value to player's map. This state controller can be used to change a number that has already been set via character's DEF file or to set a new map.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we assign value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to assign to the map.  

## <a name="new_matchrestart">MatchRestart</a>

Reset the round or match and resume. By default (when no optional parameters are set) has the same effect as F4 debug key (round restart). Optionally allows characters and stage reloading, which also changes the state controller functionality to work like shift+F4 debug key (match restart).

>Required parameters:  
>none  
>  
>Optional parameters:  
>pXdef = "*char_path*" (string)  
>Path of the def file to read when reloading player 1-8 (replace X with player number). *char_path* can be relative to the folder of character that triggered MatchRestart or top ikemen directory.  
>  
>stagedef = "*stage_path*" (string)  
>Path of the stage def file to read when reloading. *stage_path* can be relative to the folder of character that triggered MatchRestart or top ikemen directory.  
>  
>reload = *p1, p2, p3, p4, p5, p6, p7, p8* (int)  
>This parameter specifies whether to reload particular character. Defaults to 0 (round is reset without characters reloading)  

```ini
[State Test]
type = MatchRestart
trigger1 = time = 10
p1def = "kfm.def"
p2def = "../suavedude/suavedude.def"
stagedef = "stages/stage0.def"
reload = 1, 1
```

## <a name="new_modifybgctrl">ModifyBGCtrl</a>

Modifies the parameters of an existing stage [background controller](http://www.elecbyte.com/mugendocs/bgs.html#background-controllers).

>Required parameters:  
>id = *sctrlid* (int)  
>Specifies which controllers should be modified (all BGCtrl marked with [sctrlid](Stage-features/#bgctrl_sctrlid) will be affected)  
>  
>Optional parameters:  
>time = *start_time*, *end_time*, *looptime* (int)  
>time values that should modify background controller time parameter.  
>  
>value = *value_1*, *value_2*, *value_3* (int)  
>values that should modify background controller value parameter (used by following BGCtrl types: *Visible*, *Enabled*, *Anim*, *SinX*, *SinY*; only SinX and SinY use more than 1 value).  
>  
>x = *value_x* (float)  
>x value that should modify background controller *x* parameter (used by following BGCtrl types: *VelSet*, *VelAdd*, *PosSet*, *PosAdd*).  
>  
>y = *value_y* (float)  
>y value that should modify background controller *y* parameter (used by following BGCtrl types: *VelSet*, *VelAdd*, *PosSet*, *PosAdd*).  
>  
>Notes:  
>This state controller affects background controllers marked with [sctrlid](Stage-features/#bgctrl_sctrlid), which is normally not known by individual characters. For this reason the best way to use this sctrl is through [AttachedChar](Stage-features#info_attachedchar) associated with particular stage.

```ini
[State Test]
trigger1 = 1
type = ModifyBGCtrl
sctrlID = 1
value = 0
```

## <a name="new_modifychar">ModifyChar</a> (nightly build only)

Allows changing some character parameters that are otherwise out of reach. This state controller should be used with care.

>Required parameters:  
>none  
>  
>Optional parameters:  
>  
>displayname = *name*(string)  
>Changes the character's displayname.  
>  
>lifebarname = *name* (string)  
>Changes the character's lifebarname.  
>  
>lifemax = *points* (int)  
>Changes the character's maximum life points.  
>  
>powermax = *points* (int)  
>Changes the character's maximum life points.  
>  
>dizzypointsmax = *points* (int)  
>Changes the character's maximum dizzy points.  
>  
>guardpointsmax = *points* (int)  
>Changes the character's maximum guardpoints.  
>  
>teamside = *side* (int)  
>Changes the character's team side.  

```ini
[State Test]
type = ModifyChar
trigger1 = time = 0
name = "Suave Dude"
lifemax = 2000
teamside = 2
```

## <a name="new_modifystagevar">ModifyStageVar</a>

This SCTRL lets a character modify basic stage parameters or "stage vars", as declared in the stage .def file. Not all parameters are modifable for now, but the SCTRL could be expanded in the future to allow it.

>Required parameters:  
>none  
>  
>Optional parameters:  
>camera.ytension.enable = *enable_flag* (bool)  
>camera.boundleft = *bound_left* (int)  
>camera.boundright = *bound_right* (int)  
>camera.boundhigh = *bound_high* (int)  
>camera.boundlow = *bound_low* (int)  
>camera.verticalfollow = *vertical_follow* (float)  
>camera.floortension = *floor_tension* (int)  
>camera.tensionhigh = *tension_high* (int)  
>camera.tensionlow = *tension_low* (int)  
>camera.tension = *tension* (int)  
>camera.startzoom = *start_zoom* (float)  
>camera.zoomout = *zoom_in* (float)  
>camera.zoomin = *zoom_out* (float)  
>playerinfo.leftbound = *left_bound* (float)  
>playerinfo.rightbound = *right_bound* (float)  
>scaling.topscale = *top_scale* (float) (<mugen 1.0)  
>bound.screenleft = *screen_left* (int)  
>bound.screenright = *screen_right* (int)  
>stageinfo.zoffset = *zoffset* (int)  
>stageinfo.zoffsetlink = *zoffset_link* (int)  
>stageinfo.xscale = *xscale* (float)  
>stageinfo.yscale = *yscale* (float)  
>shadow.intensity = *intensity* (int)  
>shadow.color = *r* (int), *g* (int), *b* (int) (<mugen 1.1)  
>shadow.yscale = *yscale* (float)  
>shadow.fade.range = *end* (int), *begin* (int)  
>shadow.xshear = *xshear* (float)  
>reflection.intensity = *intensity* (int)  

## <a name="new_parentmapadd">ParentMapAdd</a>

If the player is a helper, adds value to parent's map. If the player is not a helper, this controller does nothing. Parent refers to the instance that spawned the helper.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we add value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to add to the map.  

## <a name="new_parentmapset">ParentMapSet</a>

If the player is a helper, sets value to parent's map. If the player is not a helper, this controller does nothing. Parent refers to the instance that spawned the helper.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we assign value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to assign to the map.  

## <a name="new_playbgm">PlayBgm</a>

Plays back a music. Supported file formats: *mp3*, *ogg*, *wav*. 

>Required parameters:  
>none  
>  
>Optional parameters:  
>bgm = "*bgm_path*" (string)  
>Path of the music file to play. Leave it blank if you want to stop current music. *bgm_path* file lookup starts relative to character's directory, followed by checking path relative to top ikemen directory, finally the file existance is checked in *sound* directory.  
>  
>loop = *loop_flag* (int)  
>Set *loop_flag* to a nonzero value to have the bgm loop over and over, or 0 to disable looping. Defaults to 1.
>  
>volume = *volume_scale* (int)  
>Adjust the volume. 100 is for 100%. Defaults to 100. If *bgm_path* is not specified, *volume_scale* alters volume for currently playing bgm.  
>  
>loopstart = *start_sample* (int)  
>Loop start position sample number.  
>  
>loopend = *end_sample* (int)  
>Loop end position sample number.  
>  
>startposition = *sample_point* (int)  
>Sample point where the music should start playing.  

## <a name="new_printtoconsole">PrintToConsole</a>

This controller is only useful for debugging. PrintToConsole prints a specified message to debug mode console, as well as terminal / command line window, if it's opened.

The syntax is the same as DisplayToClipboard:

>Required parameters:  
>text = "*format_string*" (string)  
>*format_string* must be encased in double-quotes. It is a printf format string, so if you know about printf, you can skip this description. The format string contains any text you wish to display. You can also use \n to generate a line break, and \t to generate a tab character (tab width is equivalent to 4 characters). To display the value of an arithmetic expression, you can put a %d (for ints) or a %f (for floats) in the format string, then specify the expression in the params list. To display a % character, you must put %% in the format string.  
>  
>Following format specifiers are accepted: %v (any type), %d, %i, %f, %F, %e, %E, %g, or %G. Format specifier syntax such as %0.2f is also supported. Recognized escape sequences are \n, \t, \\, and \".  
>  
>Optional parameters:  
>params = *exp_1, exp_2, (...)*  
>Unlimited amount of numeric arguments can be specified in the format string. These should be listed under the params item, in order. The type of each parameter must match its format specifier. You cannot specify more or less parameters than are called for in the format string.  
>  
>If there is a type mismatch between the format specifier and the parameter actually provided, then the actual value of the parameter will be shown in an appropriate form for that type, using default formatting options.  

```ini
[State Test]
type = PrintToConsole
text = "The value of var(17) is %d, which is %f%% of 23.\n\t--Kiwi."
params = var(17):=1,var(17)/.230

; prints the following to console:
;The value of var(17) is 1, which is 4.347826% of 23.
;	--Kiwi.
```

## <a name="new_redlifeadd">RedLifeAdd</a>

Adds the specified amount to the player's red life, scaled by the player's defense multiplier if necessary.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is the number to add to the player's red life.  
>  
>Optional parameters:  
>absolute = *abs_flag* (int)  
>If *abs_flag* is 1, then *add_amt* will not be scaled (i.e. attack and defense multipliers will be ignored). Defaults to 0.  

## <a name="new_redlifeset">RedLifeSet</a>

Sets the amount of red life that the player has.

>Required parameters:  
>value = *set_amt* (int)  
>*set_amt* is the new value to set the player's red life to.  

## <a name="new_remapsprite">RemapSprite</a>

Remaps one sprite with another (or does this for multiple sprites at once, based on character's CNS [RemapPreset](Character-features/#cns_remappreset) data)

>Required parameters:  
>none  
>  
>Optional parameters:  
>reset = *reset_flag* (int)  
>Set to 1 to reset all existing sprite remaps. Defaults to 0.  
>  
>preset = "*preset_name*" (string)  
>Name of the character's CNS `RemapPreset` data.  
>  
>source = *src_spr_grp, src_spr_item* (int, int)  
>See below.  
>  
>dest = *dst_spr_grp, dst_spr_item* (int, int)  
>Any animation that references source sprite will be drawn using the dest sprite instead. Note that the dest sprite group number and item refers to an unmapped sprite numbers.  

```ini
[State Test]
type = RemapSprite
trigger1 = var(10)=1
preset = "MyTransformation"
reset = 1
```

## <a name="new_rootmapadd">RootMapAdd</a>

If the player is a helper, adds value to root's map. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we add value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to add to the map.  

## <a name="new_rootmapset">RootMapSet</a>

If the player is a helper, sets value root's map. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we assign value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to assign to the map.  

## <a name="new_rootvaradd">RootVarAdd</a>

If the player is a helper, adds value to root's working variables. Either a float variable or an int variable can be added by this controller. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters (int version):  
>v = *var_no* (int)  
>*var_no* should evaluate to an integer between 0 and 59.  
>  
>value = *int_expr* (int)  
>*int_expr* is the value to add to the int variable indicated by var_no.  
>  
>Required parameters (float version):  
>fv = *var_no* (int)  
>*var_no* should evaluate to an integer between 0 and 39.  
>  
>value = *float_expr* (float)  
>*float_expr* is the value to add to the float variable indicated by var_no.  
>  
>Alternate syntax:  
>var(var_no) = *int_expr* (int version)  
>fvar(var_no) = *float_expr* (float version)  

## <a name="new_rootvarset">RootVarSet</a>

If the player is a helper, sets value root's working variables. Either a float variable or an int variable can be set by this controller. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters (int version):  
>v = *var_no* (int)  
>*var_no* should evaluate to an integer between 0 and 59.  
>  
>value = *int_expr* (int)  
>*int_expr* is the value to assign to the int variable indicated by var_no.  
>  
>Required parameters (float version):  
>fv = *var_no* (int)  
>*var_no* should evaluate to an integer between 0 and 39.  
>  
>value = *float_expr* (float)  
>*float_expr* is the value to assign to the float variable indicated by var_no.  
>  
>Alternate syntax:  
>var(var_no) = *int_expr* (int version)  
>fvar(var_no) = *float_expr* (float version)  

## <a name="new_roundtimeadd">RoundTimeAdd</a>

Add specified amount of ticks into round time.

>Required parameters:  
>value = *add_ticks* (int)  
>add_ticks specifies the number of ticks that should be added to round time.  

## <a name="new_roundtimeset">RoundTimeSet</a>

Set round time to specified amount of ticks.

>Required parameters:  
>value = *set_ticks* (int)  
>set_ticks specifies the number of ticks that should be set as a current round time.  

## <a name="new_savefile">SaveFile</a>

Put specified data together and save it as binary. It uses gob, which is a serialized format for Go language, as the storage format. All characters specified by the character or helper who executed the function are stored at that time.

>Required parameters:  
>savedata = *var_type* (string)  
>Specifies the data type that should be saved. Valid values for var_type are "var", "fvar", and "map".  
>  
>path = "*save_path*" (string)  
>Specifies the save destination file path (relative to the character folder). Can use any extension (.gob is recommended)  

```ini
[State Test]
type = SaveFile
trigger1 = time = 10
savedata = var
path = "kfm.gob"
```

## <a name="new_scoreadd">ScoreAdd</a>

Adds the specified amount of points to P1 current score counter.

>Required parameters:  
>value = *expr* (float)  
>*expr* is the the number of score points to add to the P1 current score counter.  

```ini
[State Test]
type = ScoreAdd
trigger1 = AnimElem = 21
value = 100
```

## <a name="new_tagin">TagIn</a>

Makes the P1 and/or the specified partner exit Standby state. If no parameters are given it affects the player that called it. (Also affects helpers)

>Required parameters:  
>none  
>  
>Optional parameters:  
*All [TagOut](State-controllers/#new_tagout) parameters work with some extra ones specified bellow*  
>ctrl = "*ctrl_flag*" (int)  
>Sets the P1 control flag.  
>  
>leader = *leader_playerno* (int)  
>Sets the player who is considered a [team leader](Triggers/#new_teamleader) to the specified [playerno](Triggers/#new_playerno).  
>  
>partnerctrl = *partnerctrl_flag* (int)  
>Sets the *partner_no* control flag.  

**Example:**
```ini
[State]
type = TagIn
trigger1 = Time = 0
leader = PlayerNo
stateno = 5600
```

## <a name="new_tagout">TagOut</a>

Makes the P1 and/or the specified partner enter Standby state. If no parameters are given it affects the player that called it. (Also affects helpers)

>Required parameters:  
>none  
>  
>Optional parameters:  
>self = *self_flag* (int)  
>Set to 0 to not affect P1. Defaults to 1.  
>  
>partner = *partner_no* (int)  
>Specifies what teammate is afected.  
>  
>stateno = *state_no* (int)  
>The number of the state to change P1 to.  
>  
>partnerstateno = *partnerstate_no* (int)  
>The number of the state to change *partner_no* to.  

**Example:**
```ini
[State]
type = TagOut
trigger1 = Time = 0
```

## <a name="new_targetdizzypointsadd">TargetDizzyPointsAdd</a>

Adds the specified amount to all targets' dizzy points.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is added to each target's dizzy points.  
>  
>Optional parameters:  
>ID = *target_id* (int)  
>Specifies the desired target ID to affect. Only targets with this target ID will be affected. Defaults to -1 (affects all targets.)  

## <a name="new_targetguardpointsadd">TargetGuardPointsAdd</a>

Adds the specified amount to all targets' guard points.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is added to each target's guard points.  
>  
>Optional parameters:  
>ID = *target_id* (int)  
>Specifies the desired target ID to affect. Only targets with this target ID will be affected. Defaults to -1 (affects all targets.)  

## <a name="new_targetredlifeadd">TargetRedLifeAdd</a>

Adds the specified amount to all targets' red life, scaled by the targets' defense multipliers if necessary.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is added to each target's red life.  
>  
>Optional parameters:  
>ID = *target_id* (int)  
>Specifies the desired target ID to affect. Only targets with this target ID will be affected. Defaults to -1 (affects all targets.)  
>  
>absolute = *abs_flag* (int)  
>If *abs_flag* is 1, then *add_amt* will not be scaled (i.e. attack and defense multipliers will be ignored). Defaults to 0.  


## <a name="new_targetscoreadd">TargetScoreAdd</a>

Adds the specified amount of points to targets' current score counter.

>Required parameters:  
>value = *expr* (float)  
>*expr* is the the number of score points to add to the target's current score counter.  
>  
>Optional parameters:  
>ID = *target_id* (int)  
>Specifies the desired target ID to affect. Only targets with this target ID will be affected. Defaults to -1 (affects all targets.)  

## <a name="new_teammapadd">TeamMapAdd</a>

Adds value to all team members maps.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we add value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to add to the map.  

## <a name="new_teammapset">TeamMapSet</a>

Sets value to all team members maps.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we assign value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to assign to the map.  

## <a name="new_textrender">Text</a>

Text controller is used for displaying text on screen.

>Required parameters:  
>none  
>  
>Optional parameters:  
>removetime = *rem_time* (int)  
>The text will be removed after having been displayed for *rem_time* number of game ticks. Defaults to 1.  
>  
>layerno = *layer_no* (int)  
>Sets the layer to which the text will be drawn on. 0 is in front of the background, but behind the players. 1 is in front of the players, but behind the foreground. 2 is in front of the foreground. Defaults to 1.  
>  
>localcoord = *coord_x, coord_y* (int, int)    
>Sets custom localcoord. If omitted, lifebar font defaults to the lifebar localcoord, character font and debug font defaults to the screen localcoord.  
>  
>text = *"format_string"* (string)  
>Text to be rendered. Defaults to "%v" (rendering first *params* argument of any type). *format_string* must be encased in double-quotes. It is a *printf* format string. You can use \t to generate a tab character (tab width is equivalent to 4 characters). To display the value of an arithmetic expression, you can put a %d (for ints) or a %f (for floats) in the format string, then specify the expression in the params list. To display a % character, you must put %% in the format string. Accepted format specifiers: %v (any type), %d, %i, %f, %F, %e, %E, %g, or %G. Syntax such as %0.2f is also supported.  
>  
>params = *exp_1, exp_2, (...)*  
>Unlimited amount of numeric arguments can be specified in the format string. These should be listed under the params item, in order. The type of each parameter must match its format specifier.
>  
>font = *[F]font_no* (int)  
>*font_no* specifies the number of the font to use for text rendering. The 'F' prefix is optional: if included, then the text is rendred using lifebar (fight.def) fonts. Otherwise font [declared](Character-features#def_files_font) in character's DEF file is used. If specified font doesn't exist than the debug font is used. Defaults to debug font.  
>  
>bank = *bank_no* (int)  
>Color bank of the font to use. Refer to the font for what color banks it has. Defaults to 0.  
>  
>align = *alignment* (int)  
>*alignment* is a number representing the text alignment. 1 is left, 0 means center, and -1 is for right-alignment. Defaults to 1.  
>  
>pos = *off_x, off_y* (int, int)  
>Specify the offset at which to create the text. Defaults to 0,0.  
>  
>scale = *x_scale, y_scale* (float, float)  
>Specify the scaling factors to apply to the text in the horizontal and vertical directions. Defaults to 1,1.  
>  
>color = *r, g, b* (int, int, int)  
>Color adjustment values for the font. Defaults to 256,256,256 (no color adjustment).  

# <a name="changed">Changes to state controllers</a>

## <a name="changed_all">All states</a>

### <a name="changed_all_fightfx">fightfx actions</a>

All the remaining CNS parameters used to assign character's actions, that didn't support `F` prefix (*[Statedef]*, *ChangeState*, *SelfState*, *ChangeAnim*, *ChangeAnim2*, *Projectile*) have access to loading animations from fightfx.air (same implementation as *Explod* anim parameter).

### <a name="changed_all_redirectid">RedirectID</a>

This feature can be utilized with all state controllers. It includes an optional parameter that enables the modification of the executor of the statedef to a designated PlayerID character. Unlike Custom States this parameter allows for interference with the target without taking over the target. This makes it feasible to conveniently implement the behavior of a persistent target.

For state controllers that normally stop state execution (ChangeState/SelfState), redirecting to an ID different from the owner will keep the execution of the current state code.

Example of a poison effect that reduces life, applied without touching the opponent:

```ini
[State -2, Poison]
type = LifeAdd
trigger1 = <Is the enemy posioned? trigger>
value = -1
kill = 0
RedirectID = <Enemy id here>
```

Example of increasing team leader's (P1 or P2) map, regardless of who is running it, if leader's map is < 10.

```ini
[State Test]
type = MapAdd
trigger1 = PlayerID(GetPlayerID(TeamSide)), Map(someMapName) < 10
value = 1
RedirectID = GetPlayerID(TeamSide)
```

Some state controllers does not work for RedirectID because they are only active in the frame they are executed.
TODO: list of sctrls that can't be redirected.

## <a name="changed_allpalfx">AllPalFx parameters</a>

### <a name="changed_allpalfx_invertblend">invertblend</a>

>invertblend = *blend_mode* (int)  

Inverts current blend mode if enabled so Sub becomes Add and Add becomes Sub.

For AllPalFx it accepts 2 values:
* 0 = Disabled (mugen 1.0 blending behavior)
* 1 = Enabled (mugen 1.0 blending behavior)

Defaults to 0 im ommited. If 1 it inverts blending on chars "layer".

## <a name="changed_angledraw">AngleDraw Parameters</a>

### <a name="changed_angledraw_rescaleclsn">RescaleClsn</a> (nightly build only)

This optional parameter makes the player's collision boxes be rescaled along with the player's sprites.

Example:
```ini
[State Test]
type = AngleDraw
trigger1 = 1
Scale = 0.5, 0.5
RescaleClsn = 1
```

## <a name="changed_clipboard">AppendToClipboard, DisplayToClipboard</a>

Unlike Mugen, Ikemen GO can use unlimited amount of numeric arguments. Also it supports format specifiers, e.g. %0.2f (prints float value truncated to 2 digits), %v (prints the value in a default format and optimal formatting, regardless if it's int, float or string).

## <a name="changed_assertspecial">AssertSpecial parameters</a>

### <a name="changed_assertspecial_animatehitpause">AnimateHitpause</a>

While asserted, this flag makes the player's animation advance normally even during a hitpause.

### <a name="changed_assertspecial_animfreeze">AnimFreeze</a>

While asserted, the player's animation will be frozen on the current frame

### <a name="changed_assertspecial_autoguard">AutoGuard</a>

While asserted, makes the player guard automatically, without need to press back direction

### <a name="changed_assertspecial_globalnoko">GlobalNoKo</a>

While asserted all players won't die from taking damage.

### <a name="changed_assertspecial_ignoreclsn2push">IgnoreClsn2Push</a> (nightly build only)

In Ikemen, like Mugen, characters will push each other when both their size boxes (width * height) and their Cln2 boxes overlap. Asserting this flag makes it so that only the size boxes are checked, as in most fighting games.

### <a name="changed_assertspecial_immovable">Immovable</a> (nightly build only)

While asserted it will prevent the character from being moved when other characters push against it. If two characters with this flag move against each other, they will push each other normally.

### <a name="changed_assertspecial_noailevel">NoAiLevel</a>

While asserted, makes the player AILevel and AILevelF triggers return 0

### <a name="changed_assertspecial_noairjump">NoAirJump</a>

Disables the hard-coded state transitions to State 45 when `Ctrl=1 && StateType=A && Command="holdup"` and `AirJump.Num` allows

### <a name="changed_assertspecial_nobrake">NoBrake</a>

Disables the hard-coded state transitions to State 0 when `StateNo=20 && Command!="holdfwd" && Command!="holdback"`

### <a name="changed_assertspecial_nocrouch">NoCrouch</a>

Disables the hard-coded state transitions to State 10 when `Ctrl=1 && StateType=S && Command="holddown"`

### <a name="changed_assertspecial_nodizzypointsdamage">NoDizzyPointsDamage</a>

While asserted, player won't be affected by HitDef dizzypoints

### <a name="changed_assertspecial_nofastrecoverfromliedown">NoFastRecoverFromLieDown</a>

Disables the hard-coded faster recover from lie down on key input mashing when `StateType=L && GetHitVar(RecoverTime)>0`

### <a name="changed_assertspecial_nofallcount">NoFallCount</a>

Disables the hard-coded FallCount increment when `StateNo=5070 || StateNo=5100`

### <a name="changed_assertspecial_nofalldefenceup">NoFallDefenceUp</a>

Disables the hard-coded defence-up when `StateNo=5070 || StateNo=5100`

### <a name="changed_assertspecial_nogetupfromliedown">NoGetUpFromLieDown</a>

Disables the hard-coded state transitions to State 5120 when `StateNo=5110 && GetHitVar(RecoverTime)=0`

### <a name="changed_assertspecial_noguardko">NoGuardKo</a>

While asserted player won't die from taking cheap damage

### <a name="changed_assertspecial_noguarddamage">NoGuardDamage</a>

While asserted, player won't be affected by HitDef damage *guard_damage*

### <a name="changed_assertspecial_noguardpointsdamage">NoGuardPointsDamage</a>

While asserted, player won't be affected by HitDef guardpoints

### <a name="changed_assertspecial_nohardcodedkeys">NoHardcodedKeys</a>

Disables the hard-coded state transitions when pressing directional keys (combination of `NoJump`, `NoAirJump`, `NoCrouch`, `NoStand`, `NoWalk`, `NoBrake`, `NoStandGuard`, `NoCrouchGuard`, `NoAirGuard`)

### <a name="changed_assertspecial_nohitdamage">NoHitDamage</a>

While asserted, player won't be affected by HitDef damage *hit_damage*

### <a name="changed_assertspecial_noinput">NoInput</a>

While asserted, makes the player ignore any player/cpu inputs

### <a name="changed_assertspecial_nointroreset">NoIntroReset</a>

While asserted, prevents a player from being forced to their starting position after the round number announcement.

### <a name="changed_assertspecial_nojump">NoJump</a>

Disables the hard-coded state transitions to State 40 when `Ctrl=1 && StateType=S && Command="holdup"`

### <a name="changed_assertspecial_noko">NoKo</a>

While asserted, player won't die from taking damage

**Note:** [ikemenVersion](Character-features/#def_info_ikemenversion) changes default behaviour of this flag

### <a name="changed_assertspecial_nokovelocity">NoKoVelocity</a>

While asserted, player won't be affected by HitDef velocity adjustments upon KO

### <a name="changed_assertspecial_nomakedust">NoMakeDust</a>

While asserted, player is not generating hardcoded dust

### <a name="changed_assertspecial_nopowerbardisplay">NoPowerBarDisplay</a>

While asserted, disables displaying powerbars by this playerno (with team power share option enabled and/or lifebar design with only 1 powerbar per side, the flag has to be asserted on team leader to disable powerbar rendering for whole team)

### <a name="changed_assertspecial_nostand">NoStand</a>

Disables the hard-coded state transitions to State 12 when `StateType=C && Command!="holddown"`

### <a name="changed_assertspecial_noturntarget">NoTurnTarget</a>

While asserted, keeps the opponent from automatically turning to face the player

### <a name="changed_assertspecial_postroundinput">PostRoundInput</a>

While asserted, player's inputs are not disabled post-match (`RoundState>2 || RoundState=-1`)

### <a name="changed_assertspecial_roundfreeze">RoundFreeze</a>

While asserted, round related lifebar actions and internal timers are frozen (allows maintaining current roundstate).

### <a name="changed_assertspecial_roundnotskip">RoundNotSkip</a>

Disables intro and victory pose skipping via button press

## <a name="changed_attackdist">AttackDist Parameters</a>

### <a name="changed_attackdist_back">Back</a> (nightly build only)

This optional parameter sets the distance that a player can attack behind the enemy and still allow them to enter proximity guard.

Example:
```ini
[State Test]
type = AttackDist
trigger1 = 1
value = 100
back = 50
```

## <a name="changed_envshake">EnvShake parameters</a>

### <a name="changed_envshake_mul">Mul</a>

For every EnvShake cycle, the amplitude is multiplied by this value. Defaults to 1.

Example:
```ini
[State 3051, Shake]
type = envshake
trigger1 = !time
time = 30
ampl = 5
freq = 180
mul = 0.9
```
In this case, the screen shakes 5 pixels in the first cycle, then 4.50 pixels, then 4.05 and so on.

## <a name="changed_explod">Explod parameters</a>

### <a name="changed_explod_animelem">AnimElem</a>

>animelem = *elem_no* (int)  

Changes explod animation start frame. Defaults to 1.

Example:
```ini
[State 0, Explod]
type = Explod
trigger1 = !time
anim = 100
animelem = 3
ID = 1000
postype = none
pos = pos x+camerapos x,pos y
facing = 1
vfacing = 1
bindtime = 1
supermovetime = 0
pausemovetime = 0
scale = 1,1
sprpriority = 1
ontop = 0
shadow = 0,0,0
ownpal = 1
removetime = 10
removeongethit = 0
ignorehitpause = 1
```
In this case, when explod spawns its animation will start from the 3'rd frame.

### <a name="changed_explod_animelemlooped">AnimElemLooped</a>

>animelemlooped = *bvalue* (boolean int)  

Makes explod animation frame being looped to itself (animation freezing). Defaults to 0.

Example:
```ini
[State 0, Explod]
type = Explod
trigger1 = time%5=0
anim = anim
animelem = animelemno(0)
animelemlooped = 1
ID = 1000
postype = none
pos = pos x+camerapos x,pos y
facing = 1
vfacing = 1
bindtime = 1
supermovetime = 0
pausemovetime = 0
scale = 1,1
sprpriority = 10
ontop = 0
shadow = 0,0,0
ownpal = 1
trans = add
removetime = 40
palfx.time = 40
palfx.sinmul = -255,-255,-255,160
removeongethit = 0
ignorehitpause = 1
```
In this case, example of custom afterimage.


### <a name="changed_explod_focallength">FocalLength</a>

Focal Length of the projection. Does nothing when `projection` is not perspective or perspective2. 
This value is fixed in Mugen 1.1, the explods will look differently under different different resolution/loaclcoord/camera zoom.
In Ikemen, this value scales internally like xy scales so that the explods will always look the same.
Default value is 2048.

### <a name="changed_explod_palfx">PalFx</a>

Apply palette effects on explods. The parameters are the same as in the HitDef controller. Requires `ownpal` to be a nonzero value.

### <a name="changed_explod_projection">Projection</a>

Affect how the explod is drawn when `xangle` or `yangle` is not zero. 
- orthographic: The default value when mugen version is not 1.1 or ikemen version is not 0. The explod is drawn using orthographic projection.
- perspective: The default value when mugen version is 1.1 and ikemen version is 0. The explod is drawn using perspective projection. Distortion is affected by the position of the sprite relative to the center of the screen.
- perspective2: The explod is drawn using perspective projection. Distortion is affected by the position of the sprite relative to the center of the animation.

### <a name="changed_explod_removeonchangestate">RemoveOnChangeState</a>

If set to 1, the Explod will be removed if the character changes state. Defaults to 0.

### <a name="changed_explod_under">under</a>

If set to 1, the explod will be drawn under lifebar and below character shadows layer. This parameter is overwritten by `ontop` parameter, if also assigned. Defaults to 0.

### <a name="changed_explod_window">window</a>

>window = *x1*, *y1*, *x2*, *y2* (float)  

This parameter takes four numbers in the format of clsn which forms a rectangle where pixels beyond the rectangle are not rendered.

## <a name="changed_helper">Helper parameters</a>

### <a name="changed_helper_extendsmap">ExtendsMap</a>

If set to 1, the parent map is inherited by helper. Defaults to 0.

### <a name="changed_helper_immortal">Immortal</a>

If set to 1, the helper's life can't be reduced to 0. Defaults to 0.

### <a name="changed_helper_inheritchannels">InheritChannels</a>

If set to 1, helper shares parent's sound channels. Setting it to 2 does the same thing but for root instead of parent. Defaults to 0.

### <a name="changed_helper_inheritjuggle">InheritJuggle</a>

If set to 1, helper's attacks also update parent's target list and add to the parent's juggle points. Also, the helper will inherit its parent's juggle points against attacked enemy. Setting it to 2 does the same thing but for root instead of parent. Defaults to 0.

### <a name="changed_helper_keyctrl">keyctrl</a>

In mugen this parameter accepts a single bollean int value that makes the helper being able to read command input and inherit its root's State -1. In Ikemen GO, on top of this functionality, the parameter optionally accepts more values that enable additional root's negative state inheritage (2 means that helper inherit its root's State -2 and so forth). 

```ini
keyctrl = 1, 3
```

### <a name="changed_helper_kovelocity">KOVelocity</a>

If set to 1, the helper will be affected by increased KO Velocity (defeated character flying across the screen), just like normal player. Defaults to 0.

### <a name="changed_helper_preserve">Preserve</a>

If set to 1, the helper won't be destroyed after skipping round 1 intro and will move over to the next round, just like normal player. Defaults to 0.

### <a name="changed_helper_standby">Standby</a>

Helpers inherit standby flag from root characters. By using this parameter, a character can force a specific standby for its helper, regardless of the standby value of the character itself.

## <a name="changed_hitdef">HitDef parameters</a>

### <a name="changed_hitdef_dizzypoints">DizzyPoints</a>

>dizzypoints = *hit_value* (int)  

Specifies the amount of dizzy points to give P2 if this HitDef connects successfully. If omitted, it defaults to hit_damage (from "damage" parameter) multiplied by the value of `Default.LifeToDizzyPointsMul` / `Super.LifeToDizzyPointsMul` specified in data/common.const, scaled by the targets' defense multipliers if necessary.

### <a name="changed_hitdef_envshakemul">envshake.mul</a>

>envshake.mul = *envshake_mul* (float) 

For every envshake cycle, the envshake.ampl is multiplied by this value. Defaults to 1.

### <a name="changed_hitdef_fallenvshakemul">fall.envshake.mul</a>

>fall.envshake.mul = *fall_envshake_mul* (float) 

For every fall.envshake cycle, the fall.envshake.ampl is multiplied by this value. Defaults to 1.

### <a name="changed_hitdef_forcecrouch">forcecrouch</a> (nightly build only)

>forcecrouch = *bvalue* (boolean int)

Forces a standing opponent to crouch upon hit. Similar to ForceStand. Defaults to 0.

### <a name="changed_hitdef_guardpoints">GuardPoints</a>

>guardpoints = *hit_value* (float)  

Specifies the amount of guard points to give P2 if this HitDef is guarded. If omitted, it defaults to hit_damage (from "damage" parameter) multiplied by the value of `Default.LifeToGuardPointsMul` / `Super.LifeToGuardPointsMul` specified in data/common.const, scaled by the targets' defense multipliers if necessary.

### <a name="changed_hitdef_guard_dist_back">guard.dist.back</a> (nightly build only)

>guard.dist.back = *x_dist* (int)  

Specifies the distance that a player can attack behind the enemy and still allow them to enter proximity guard. Defaults to 0.

### <a name="changed_hitdef_guardsparkangle">guard.sparkangle</a>

>guard.sparkangle = *angle_value* (float)  

Specifies the guard hitspark rotation directly from a Hitdef. Defaults to 0.

### <a name="changed_hitdef_guardsoundchannel">guardsound.channel</a>

>guardsound.channel = *channel_no* (int)

Specifies which of the player's sound channels the guardsound should play on. If omitted, channel_no defaults to -1, meaning the sound will play on any free channel.

### <a name="changed_hitdef_hitsoundchannel">hitsound.channel</a>

>hitsound.channel = *channel_no* (int)

Specifies which of the player's sound channels the hitsound should play on. If omitted, channel_no defaults to -1, meaning the sound will play on any free channel.

### <a name="changed_hitdef_redlife">RedLife</a>

>redlife = *hit_value*, *guard_value* (int)  

Specifies the amount of red life to give P2 if this HitDef connects successfully. If omitted, it defaults to hit_damage (from "damage" parameter) multiplied by the value of `Default.LifeToRedLifeMul` / `Super.LifeToRedLifeMul` specified in data/common.const, scaled by the targets' defense multipliers if necessary. Additional second value is optional and assigns an ammout of guard red life to P2.

### <a name="changed_hitdef_score">Score</a>

>score = *p1_value*, *p2_value* (float)  

Specifies the score value added to P1 and P2 score count.

### <a name="changed_hitdef_sparkangle">sparkangle</a>

>sparkangle = *angle_value* (float)  

Specifies the hitspark rotation directly from a Hitdef. Defaults to 0.

### <a name="changed_hitdef_teamside">TeamSide</a>

Makes the HitDef be treated as an attack from the TeamSide you specify (similar to the trigger of TeamSide).

## <a name="changed_hitoverride">HitOverride parameters</a>

### <a name="changed_hitoverride_keepstate">KeepState</a>

If set to 1, the character will override a hit without changing states at all.

## <a name="changed_modifyexplod">ModifyExplod parameters</a>

### <a name="changed_modifyexplod_anim">anim</a>

Modifies the `anim` parameter of an existing Explod.

### <a name="changed_modifyexplod_ignorehitpause">ignorehitpause</a>

Modifies the `ignorehitpause` parameter of an existing Explod.

### <a name="changed_modifyexplod_space">space</a>

Modifies the `space` parameter of an existing Explod.

### <a name="changed_modifyexplod_under">under</a>

Modifies the `under` parameter of an existing Explod.

## <a name="changed_palfx">PalFx parameters</a>

### <a name="changed_palfx_invertblend">invertblend</a>

>invertblend = *blend_mode* (int)  

Inverts current blend mode if enabled so Sub becomes Add and Add becomes Sub.

For PalFx it accepts 4 values:
* 0 = Disabled (mugen 1.0 blending behavior)
* 1 = Enabled (mugen 1.0 blending behavior)
* -1 = Disabled (mugen 1.1 blending behavior)
* 2 = Enabled (mugen 1.1 blending behavior)

If character mugenversion is 1.1 and invertall = 1 and if invertblend param is ommited it inverts blend by default. For all other mugenversion invertblend = 0 if ommitted.

### <a name="changed_palfx_sinmul">sinmul</a>

>sinmul = *ampl_r*, *ampl_g*, *ampl_b*, *period* (int)  

Similliar to "sinadd" parameter but instead it creates effect related to "mul" parameter.

### <a name="changed_palfx_sincolor">sincolor</a>

>sincolor= *ampl*, *period* (int)  

Similliar to "sinadd" parameter but instead it creates effect related to "color" parameter.

## <a name="changed_playsnd">PlaySnd parameters</a>

### <a name="changed_playsnd_priority">Priority</a>

>priority = *snd_priority* (int)  

Sets the priority of the sound. Does nothing when channel is not specified. A sound with higher priority will not be interrupted by sounds with lower priority. Defaults to 0.

## <a name="changed_projectile">Projectile parameters</a>

### <a name="changed_projectile_projrescaleclsn">ProjRescaleClsn</a> (nightly build only)

This parameter makes the projectile's collision boxes match its scale.

### <a name="changed_projectile_projangle">ProjAngle</a>

Specifies the angle to rotate the Projectile animation.

## <a name="changed_screenbound">ScreenBound parameters</a>

### <a name="changed_screenbound_stagebound">StageBound</a>

Lets a character bypass leftbound and rightbound from stage.

## <a name="changed_selfstate">SelfState parameters</a>

### <a name="changed_selfstate_readplayerid">ReadPlayerID</a>

Change to the state of the character with the specified Player ID. If successful, it would take the character with the specified PlayerID to the selected state.

## <a name="changed_targetlifeadd">TargetLifeAdd parameters</a>

### <a name="changed_targetlifeadd_dizzy">Dizzy</a>

If set to 1, enables dmg to dizzy points conversion support using `Default.LifeToDizzyPointsMul` / `Super.LifeToDizzyPointsMul` const. Defaults to 1.

## <a name="changed_zoom">Zoom parameters</a>

### <a name="changed_zoom_camerabound">CameraBound</a>

TODO

### <a name="changed_zoom_stagebound">StageBound</a>

TODO

### <a name="changed_zoom_time">Time</a>

TODO

## <a name="changed_changeanim">ChangeAnim Parameters</a>

### <a name="changed_changeanim_readplayerid">ReadPlayerID</a>

This parameter lets a character get into the animation (including sprites) from another character.

## <a name="changed_defencemulset">DefenceMulSet Parameters</a>

Allows to scale the damage that the char receives or the defense stat of the character.  
This scaling happens before fallDefence and superDefence buffs.

### New Ikemen parameters
### <a name="changed_defencemulset_multype">MulType</a>
- **mulType** `int` `limit: >=0, <=1` `default: 0`  
If 0, it multiplies all damage by mulType. (Mugen default behaviour)  
If 1, it multiplies the defence by mulType.  

**Note:** [ikemenVersion](Character-features/#def_info_ikemenversion) changes default value of this parameter.

### <a name="changed_defencemulset_onhit">OnHit</a>
- **onHit** `bool` `default: true`  
If false, defenceMulSet works without delay.   
If true, defenceMulSet effect is only active if the char is already in `moveType = H`. (Mugen default behaviour)  

**Note:** [ikemenVersion](Character-features/#def_info_ikemenversion) changes default value of this parameter.