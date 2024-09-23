# <a name="cmd">Character Commands</a>

The character's Command file (referenced to as `cmd` in the character's DEF file) has the following new features.  

## <a name="cmd_lrinputs">L and R inputs</a> (nightly build only)

In addition to B and F, characters can now use L (left) and R (right) absolute directions when defining commands.  

Example:
```ini
[Command]
name = "QCR_x"
command = ~D, DR, R, x
```

# <a name="cns">Character Constants</a>

The character's Constants file (referenced to as `cns` in the character's DEF file) has the following new features.  

## <a name="cns_constants">[Constants]</a>

Defining a `[Constants]` block in Ikemen GO allows you to set an unlimited amount of your own custom float type constants. These will be detectable by the [Const](Triggers/#changed_const) trigger.  
A character's constants will overwrite the default constants assigned via the `data/common.const` file.  
Constant names should not contain spaces or brackets.

```ini
[Constants]
Default.Attack.LifeToPowerMul = 0.7
Default.GetHit.LifeToPowerMul = 0.6
Super.TargetDefenceMul = 1.5
Default.LifeToGuardPointsMul = -1.5
Default.LifeToDizzyPointsMul = 0
Default.LifeToRedLifeMul = 0.25
Default.IgnoreDefeatedEnemies = 1
Input.PauseOnHitPause = 1
```

## <a name="cns_data">[Data]</a>

### <a name="cns_data_dizzypoints">dizzypoints</a>

Amount of [Dizzy](Miscellaneous-Info/#dizzy) Points to start with (defaults to Life)

### <a name="cns_data_guardpoints">guardpoints</a>

Amount of [Guard](Miscellaneous-Info/#guardbreak) Points to start with (defaults to Life)

### <a name="cns_data_guardsoundchannel">guardsound.channel</a>

The default channel for guardsounds. Defaults to -1, meaning the sound will play on any free channel.

### <a name="cns_data_hitsoundchannel">hitsound.channel</a>

The default channel for hitsounds. Defaults to -1, meaning the sound will play on any free channel.


## <a name="cns_size">[Size]</a>

### <a name="cns_size_attack_dist_back">attack.dist.back</a> (nightly build only)

Sets the default distance that a player can attack behind the enemy and still allow them to enter proximity guard.

### <a name="cns_size_height_crouch">height.crouch</a> (nightly build only)

Sets the character's height value while crouching.

### <a name="cns_size_height_crouch">height.air</a> (nightly build only)

Sets the character's height value while in the air. Takes two parameters: top and bottom.

### <a name="cns_size_height_crouch">height.down</a> (nightly build only)

Sets the character's height value while lying down.

### <a name="cns_size_proj_attack_dist_back">proj.attack.dist.back</a> (nightly build only)

Sets the default distance that a player's projectile can be behind the enemy and still allow them to enter proximity guard.


### <a name="cns_size_pushfactor">PushFactor</a> (nightly build only)

The push factor constant determines how smoothly a player size box overlap is resolved. Lower values will make players push "out of" each other more gradually. Default 1.0.


### <a name="cns_size_weight">Weight</a> (nightly build only)

The weight constant is factored into how much characters can push each other. If two players push each other with the same velocity, the player with the higher weight constant will win the struggle proportionally. Defaults to 100.


### <a name="cns_size_zwidth">z.width</a>

The full support for z-axis is currently a work in progress. Complete documentation will be made available once the development of z-axis functionality has been completed.

### <a name="cns_size_attackzwidth">attack.z.width</a>

The full support for z-axis is currently a work in progress. Complete documentation will be made available once the development of z-axis functionality has been completed.

## <a name="cns_velocity">[Velocity]</a>

### <a name="cns_velocity_airgethitkoadd">air.gethit.ko.add</a>

Extra velocity for a KO'd character in the air (x, y, z). Defaults to `-2, -2, 0` for 240p chars (auto scaled based on localcoord, if omitted).

### <a name="cns_velocity_airgethitkoymin">air.gethit.ko.ymin</a>

Minimum y-velocity for a non-falling KO'd character in the air. Defaults to `3` for 240p chars (auto scaled based on localcoord, if omitted).

### <a name="cns_velocity_groundgethitkoxmul">ground.gethit.ko.xmul</a>

Multiplier for the x-velocity of a KO'd character on the ground. Defaults to `0.66` for 240p chars.

### <a name="cns_velocity_groundgethitkoadd">ground.gethit.ko.add</a>

Extra velocity for a KO'd character on the ground (x, y, z). Defaults to `-2.5, -2, 0` for 240p chars (auto scaled based on localcoord, if omitted).

### <a name="cns_velocity_groundgethitkoymin">ground.gethit.ko.ymin</a>

Minimum y-velocity for a non-falling KO'd character on the ground. Defaults to `-6` for 240p chars (auto scaled based on localcoord, if omitted).

# <a name="def">Character Definition</a>

The character's Definition file (the `DEF` file itself) supports the following new features.  

## <a name="def_files">[Files]</a>

All parameters in the [Files] section of the character definition file are now optional. This update is particularly beneficial for AttachedChars that do not intend to utilize sprites, sounds or commands, but solely character state code. In such cases, they can simply declare st files and proceed accordingly without the need for additional parameters.

### <a name="def_files_font">Font</a>

Up to 10 fonts can be specified in the same way as in motif definition files (*fight.def* and *system.def*). These fonts can be used with the [Text](State-controllers/#new_textrender) controller. Fonts are searched in the following order: the character's DEF file directory, the motif directory, the mugen program directory, *data/*, and *font/*. Currently, font loading for [AttachedChar](Stage-features#info_attachedchar) is not supported.

```ini
font0 = font/jg.fnt
font1 = font/num1.fnt
font2 = mssansserif-tt36.def
font2.height = 36
```

### <a name="def_files_movelist">Movelist</a>

The Ikemen GO Pause menu allows you to view a character's commands during the game. The command data must be assigned via the character's DEF file, under the *Files* section, using the new `movelist` file type (recommended file extension: `dat`).

```ini
[Files]
movelist = movelist.dat
```

## <a name="def_info">[Info]</a>

### <a name="def_info_ikemenversion">IkemenVersion</a>

The IkemenVersion flag is an optional flag that can be used to enable specific engine functionalities or modify older behaviors based on the engine version. Its purpose is to maintain backward compatibility with legacy content. The default value of this flag is 0.
Functionality affected by IkemenVersion:

##### ModifyExplod

Ikemen GO exclusive [ModifyExplod parameters](State-controllers/#changed_modifyexplod) that also existed in MUGEN for Explod controller (`anim`, `space`, `ignorehitpause`) only work for players with `ikemenversion` greater than 0.

##### Negative states

In MUGEN, declaring negative StateDef in one file prevents doing so in other files. However, for players with an IkemenVersion greater than 0, this limitation is lifted. States defined in the current statedef will be appended to the states of the previously defined statedef. A special case exists for ZSS files and files defined under [CommonStates](Miscellaneous-Info/#CommonStates) since they don't require an IkemenVersion declared to work like this.

##### DefenceMulSet

In MUGEN, the DefenceMulSet state controller multiplies the amount of damage taken by the player's defense value. However, this is not the behavior stated in the docs. Additionally, the DefenceMulSet state controller in MUGEN only starts working when the character is already in a hit state (typically from the second hit onward). To maintain backward compatibility with this behavior, Ikemen GO uses two new DefenceMulSet parameters: mulType and onHit. The default values of these parameters depend on the IkemenVersion. When IkemenVersion is greater than 0, the DefenceMulSet state controller works as advertised in the docs (defense is multiplied instead of divided, and there is no delay before it kicks in). Otherwise, the bugged MUGEN behavior is replicated.

##### Projectile chainid and nochainid

Contrary to the MUGEN docs, the Projectile state controller does not support the ChainID and NochainID parameters. This behavior has been replicated by default in Ikemen GO. However, when IkemenVersion is greater than 0, the Projectile state controller takes these parameters into account.

##### AssertSpecial NoKO flag

If IkemenVersion is greater than 0, the AssertSpecial state controller NoKO flag affects only the player/helper that called it. Otherwise, the MUGEN behavior is replicated, and all players and helpers are affected. The new GlobalNoKo flag can be used to replicate the old MUGEN behavior.

##### Command

If IkemenVersion is greater than 0, when redirecting a command trigger to another player, command will first check if the other player is performing its own command with that name. If not, it'll check if it's performing the command from our own command list. Otherwise it will work like mugen.

### <a name="def_info_lifebarname">LifebarName</a>

The name of the character to be displayed on the lifebar can be specified. If no name is specified, the default name "DisplayName" will be used.

### <a name="def_info_portraitscale">PortraitScale</a>

This setting specifies the display magnification of the portrait, overriding the display magnification according to Localcoord.

```ini
portraitscale = 1.0
```

## <a name="def_map">[Map]</a>

This variant of associative array allows to link a string and a float value for each character. This can be used as a variable, as a tag, or as a flag for a specific technique. For example, a map can be set by adding the following description to the character def file:

```ini
[Map]
Ryu = 1
Streetfighter = 1
man = 1
birthyear = 1964
Japan = 1
Ansatsuken = 1
```

This map can be recognized by a [Map](Triggers/#new_map) trigger and its value can be modified or set by [MapSet](State-controllers/#new_mapset) and [MapAdd](State-controllers/#new_mapadd) state controllers. Note that spaces cannot be used in map names.

## <a name="cns_remappreset">[RemapPreset X]</a>

Ikemen GO allows you to remap your character's sprites using the [RemapSprite](State-controllers/#new_remapsprite) state controller. You can use the *[RemapPreset X]* sections, declared in your character's CNS (referenced as `cns` in the character's DEF file), alongside other constant groups, to prepare multiple sprite remaps in advance and use them all at once. There can be multiple *[RemapPreset X]* sections in the cns file; `X` is the name of the preset.

```ini
[RemapPreset Claw]
5000,0 = 5000,100
5071,10 = 5071,110
5071,20 = 5071,120

[RemapPreset ClawAndMask]
5000,0 = 5000,200
5071,10 = 5071,210
5071,20 = 5071,220
```