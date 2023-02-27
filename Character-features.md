# <a name="cns">Character CNS</a>

## <a name="cns_constants">[Constants]</a>

Ikemen GO allows you to set an unlimited amount of new float type constant variables that are detectable by the [Const](Triggers/#changed_const) trigger. These can be declared in the character's CNS (file referenced as `cns` in the character's DEF file), under the optional [Constants] section. Character's constant variables will overwrite the default constant variables assigned via the `data/common.const` file. Constant variable names should not contain spaces or brackets.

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

# <a name="def">Character DEF</a>

## <a name="def_files">[Files]</a>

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

## <a name="def_info">[Info]</a>

### <a name="def_info_ikemenversion">IkemenVersion</a>

The `IkemenVersion` flag is an optional flag used to enable engine functionality or change older behaviour, based on engine version, in order to maintain backward compatibility with legacy content. It defaults to 0.

Currently, `IkemenVersion` affects the following functionality:
- `ModifyExplod`: Ikemen GO exclusive [ModifyExplod parameters](State-controllers/#changed_modifyexplod) that also existed in MUGEN for Explod controller (`anim`, `space`, `ignorehitpause`) only work for players with `ikemenversion` greater than 0.
- Negative states: In MUGEN, declaring negative `StateDef` in one file prevents doing so in other files. For players with `ikemenversion` greater than 0, this limitation is lifted - if `StateDef` declaration is found in multiple files, extra states will be appended on top of existing ones. Special case are files defined under [CommonStates](Miscellaneous-Info/#CommonStates) since they don't require `ikemenversion` declared to work like this.

### <a name="def_info_lifebarname">LifebarName</a>

The name of the character to be displayed on the lifebar can be specified. If no name is specified, the default name "DisplayName" will be used.

### <a name="def_info_portraitscale">PortraitScale</a>

This setting specifies the display magnification of the portrait, overriding the display magnification according to Localcoord.

```ini
portraitscale = 1.0
```

## <a name="size">[Size]</a>
### <a name="size_zenable">z.enable</a>

Set this to `1` to enable collision based on the Z-axis. Setting it to `0` will disable collision, but the `pos.z` variable can still be changed with `posSet/Add` and `velSet/Add` even when this feature is disabled.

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