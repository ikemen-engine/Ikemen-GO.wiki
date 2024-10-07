Some features may change during development of Ikemen GO, making content created for older versions of the engine sometimes become incompatible with newer versions. This page explains how to update the deprecated code.  

# <a name="char">Character Changes</a>

## <a name="char_sctrl">State Controllers</a>

### <a name="char_sctrl_hitscaleset">HitScaleSet</a>
This state controller was dropped altogether in Ikemen GO 1.0. Numerous other methods are available to build your own scaling systems.


## <a name="char_triggers">Triggers</a>

### <a name="char_triggers_animelemlength">AnimElemLength</a>
As a property of the current animation frame, `AnimElemLength` is now included in the `AnimFrame` trigger, as `AnimFrame(time)`.

### <a name="char_triggers_bgmlength">BgmLength</a>
As a property of the current bgm, `BgmLength` is now included in the `BgmVar` trigger, as `BgmVar(length)`.

### <a name="char_triggers_bgmposition">BgmPosition</a>
As a property of the current bgm, `BgmPosition` is now included in the `BgmVar` trigger, as `BgmVar(position)`.

### <a name="char_triggers_framespercount">FramesPerCount</a>
As a fight screen parameter, `FramesPerCount` is now included in the `FightScreenVar` trigger, as `FightScreenVar(time.framespercount)`.

### <a name="char_triggers_gamefps">GameFps</a>
No direct replacement is available. The trigger is still accessible from within Lua, but not from CNS/ZSS code.

### <a name="char_triggers_getplayerid">GetPlayerID</a>
`GetPlayerID` was removed in Ikemen GO 1.0. It can be replaced with a cleaner `Player` redirection.

```ini
trigger1 = GetPlayerID(5) = Player(5), ID
trigger2 = PlayerID(GetPlayerID(5)), ID = Player(5), ID
```

### <a name="char_triggers_localscale">LocalScale</a>
While not direct replacements, `LocalCoord` or `ConstXp` can be used instead in your calculations.

### <a name="char_triggers_majorversion">MajorVersion</a>
`MajorVersion` was removed in Ikemen GO 1.0. It is equivalent to `MugenVersion >= 1.0`. You may also be interested in the `IkemenVersion` trigger.

### <a name="char_triggers_rand">Rand</a>
The `Rand` trigger name, which was previously deprecated in version 0.98, has been completely removed in favor of the existing `RandomRange` trigger name.

### <a name="char_triggers_timeleft">TimeLeft</a>
The `TimeLeft` trigger name, which was previously deprecated in version 0.98, has been completely removed in favor of the existing `TimeRemaining` trigger name.

[TODO]
- Notes about stage camera changing entirely
- Others