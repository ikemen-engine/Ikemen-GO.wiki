Some features may change during development of Ikemen GO, making content created for older versions of the engine sometimes become incompatible with newer versions. This page explains how to update the deprecated code.  

# <a name="char">Character Changes</a>

## <a name="char_triggers">Triggers</a>

### <a name="char_triggers_getplayerid">GetPlayerID</a>

`GetPlayerID` is removed in Ikemen GO 1.0. It can be replaced with a cleaner `Player` redirection.

```ini
trigger1 = GetPlayerID(5) = Player(5), ID
trigger2 = PlayerID(GetPlayerID(5)), ID = Player(5), ID
```


### <a name="char_triggers_majorversion">MajorVersion</a>

`MajorVersion` is removed in Ikemen GO 1.0. It is equivalent to `MugenVersion >= 1.0`. You may also be interested in the `IkemenVersion` trigger.