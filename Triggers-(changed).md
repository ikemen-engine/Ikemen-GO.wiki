The triggers in this page already existed in Mugen, but were adjusted or received new features in Ikemen GO.  

Refer to the sidebar for quicker navigation.


## <a name="changed_command">Command</a>

If a character has `ikemenversion`, when the `Command` trigger is redirected to another player, the engine will first check if the other player is performing its own command with the same name. If not, it'll check if it's performing the command from our own command list. Otherwise it will work like Mugen.  


## <a name="changed_const">Const</a>

The Const trigger can now also read the [new constants](../Character-features/#cns_constants).

### <a name="changed_const_constants">Const(constants)</a>

Returns the value of one of the player's constants. Additional float type constant variables can be set under character's CNS [[Constants]](Character-features/#cns_constants) section. The engine also comes with `data/common.const` file used to assign default constant variables for all characters.

Constants can now be also parsed in Statedef headers using const() trigger. This allows to easily change character state numbers to avoid conflicts between characters and gameplay systems.

Hint: New constant variables can be used to make your code easier to read by replacing confusing numbers (like helper ID, states etc.) with Const trigger.

```ini
[StateDef const(MyNamedStateDef)]
type = S

[State 170, 1]
type = NotHitBy
trigger1 = Ishelper(Const(MyNamedHelper))
```

### <a name="changed_const_datadizzypoints">data.dizzypoints</a>

Returns the value of the player's [Data] [dizzypoints](Character-features/#cns_data_dizzypoints) constant.

### <a name="changed_const_datafalldefenceup">data.fall.defence_up</a>

Returns the value of the player's [Data] fall.defence_up constant.

### <a name="changed_const_dataguardpoints">data.guardpoints</a>

Returns the value of the player's [Data] [guardpoints](Character-features/#cns_data_guardpoints) constant.

### <a name="changed_const_dataguardsoundchannel">data.guardsound.channel</a>

Returns the value of the player's [Data] [guardsound.channel](Character-features/#cns_data_guardsoundchannel) constant.

### <a name="changed_const_datahitsoundchannel">data.hitsound.channel</a>

Returns the value of the player's [Data] [hitsound.channel](Character-features/#cns_data_hitsoundchannel) constant.

### <a name="changed_const_size_height_crouch">size.height.crouch</a>

Returns the value of the player's [Size] [height.crouch](Character-features/#cns_size_height_crouch) constant.

### <a name="changed_const_size_height_air_top">size.height.air.top</a>

Returns the first value of the player's [Size] [height.air](Character-features/#cns_size_height_air) constant.

### <a name="changed_const_size_height_air_bottom">size.height.air.bottom</a>

Returns the second value of the player's [Size] [height.air](Character-features/#cns_size_height_air) constant.

### <a name="changed_const_size_height_down">size.height.down</a>

Returns the value of the player's [Size] [height.down](Character-features/#cns_size_height_down) constant.

### <a name="changed_const_sizezenable">size.z.enable</a>

Returns the value of the player's [Size] [z.enable](Character-features/#cns_size_zenable) constant.

### <a name="changed_const_velocityairgethitkoadd">velocity.air.gethit.ko.add</a>

Returns the value of the player's [Velocity] [air.gethit.ko.add](Character-features/#cns_velocity_airgethitkoadd) constant.
* `velocity.air.gethit.ko.add.x`
* `velocity.air.gethit.ko.add.y`
* `velocity.air.gethit.ko.add.z`

### <a name="changed_const_velocityairgethitkoymin">velocity.air.gethit.ko.ymin</a>

Returns the value of the player's [Velocity] [air.gethit.ko.ymin](Character-features/#cns_velocity_airgethitkoymin) constant.

### <a name="changed_const_velocitygroundgethitkoxmul">velocity.ground.gethit.ko.xmul</a>

Returns the value of the player's [Velocity] [ground.gethit.ko.xmul](Character-features/#cns_velocity_groundgethitkoxmul) constant.

### <a name="changed_const_velocitygroundgethitkoadd">velocity.ground.gethit.ko.add</a>

Returns the value of the player's [Velocity] [ground.gethit.ko.add](Character-features/#cns_velocity_groundgethitkoadd) constant.
* `velocity.ground.gethit.ko.add.x`
* `velocity.ground.gethit.ko.add.y`
* `velocity.ground.gethit.ko.add.z`

### <a name="changed_const_velocitygroundgethitkoymin">velocity.ground.gethit.ko.ymin</a>

Returns the value of the player's [Velocity] [ground.gethit.ko.ymin](Character-features/#cns_velocity_groundgethitkoymin) constant.

## <a name="changed_gameheight">GameHeight</a>

If mugenVersion is specified as 1.0 in character's [[Info]](Character-features/#def_info) section, GameHeight returns the same value as ScreenHeight.

## <a name="changed_gamewidth">GameWidth</a>

If mugenVersion is specified as 1.0 in character's [[Info]](Character-features/#def_info) section, GameWidth returns the same value as ScreenWidth.

## <a name="changed_gethitvar">GetHitVar</a>

### <a name="changed_gethitvar_air_velocity_x">air.velocity.x</a> (nightly build only)

Returns the first value of the last HitDef's `air.velocity.x` parameter, even if the player was not hit in the air. (float)

### <a name="changed_gethitvar_air_velocity_y">air.velocity.y</a> (nightly build only)

Returns the first value of the last HitDef's `air.velocity.y` parameter, even if the player was not hit in the air. (float)

### <a name="changed_gethitvar_airguard_velocity_x">airguard.velocity.x</a> (nightly build only)

Returns the first value of the last HitDef's `airguard.velocity.x` parameter, even if the player did not guard in the air. (float)

### <a name="changed_gethitvar_airguard_velocity_y">airguard.velocity.y</a> (nightly build only)

Returns the first value of the last HitDef's `airguard.velocity.y` parameter, even if the player did not guard in the air. (float)

### <a name="changed_gethitvar_animtype">air.animtype, fall.animtype, ground.animtype</a>

Returns the literal value specified in the HitDef.

### <a name="changed_gethitvar_attr">attr</a>

Returns numerical representation of the last HitDef `attr` assignment. (int)

Possible values:
* Standing Normal Attack = 65
* Crouching Normal Attack = 66
* Aerial Normal Attack = 68
* Standing Normal Throw = 129
* Crouching Normal Throw = 130
* Aerial Normal Throw = 132
* Standing Normal Projectile = 257
* Crouching Normal Projectile = 258
* Aerial Normal Projectile = 260
* Standing Super Attack = 513
* Crouching Super Attack = 514
* Aerial Super Attack = 516
* Standing Super Throw = 1025
* Crouching Super Throw = 1026
* Aerial Super Throw = 1028
* Standing Super Projectile = 2049
* Crouching Super Projectile = 2050
* Aerial Super Projectile = 2052
* Standing Hyper Attack = 4097
* Crouching Hyper Attack = 4098
* Aerial Hyper Attack = 4100
* Standing Hyper Throw = 8193
* Crouching Hyper Throw = 8194
* Aerial Hyper Throw = 8196
* Standing Hyper Projectile = 16385
* Crouching Hyper Projectile = 16386
* Aerial Hyper Projectile = 16388

Hint: All of these values are present in `data/common.const` as constant varaiables that can be used with Const trigger.

### <a name="changed_gethitvar_dizzypoints">dizzypoints</a>

Returns last HitDef `dizzypoints` value. (int)

### <a name="changed_gethitvar_down_velocity_x">down.velocity.x</a> (nightly build only)

Returns the first value of the last HitDef's `down.velocity.x` parameter, even if the player was not hit while down. (float)

### <a name="changed_gethitvar_down_velocity_y">down.velocity.y</a> (nightly build only)

Returns the first value of the last HitDef's `down.velocity.y` parameter, even if the player was not hit while down. (float)

### <a name="changed_gethitvar_facing">facing</a> (nightly build only)

Returns last HitDef `p2facing` value. (int)

### <a name="changed_gethitvar_fallenvshakemul">fall.envshake.mul</a>

Returns last HitDef `fall.envshake.mul` value. (float)

### <a name="changed_gethitvar_frame">frame</a> (nightly build only)

Returns true only during the same frame where the player got hit by an attack. (bool)

### <a name="changed_gethitvar_ground_velocity_x">ground.velocity.x</a> (nightly build only)

Returns the first value of the last HitDef's `ground.velocity.x` parameter, even if the player was not hit on the ground. (float)

### <a name="changed_gethitvar_ground_velocity_y">ground.velocity.y</a> (nightly build only)

Returns the first value of the last HitDef's `ground.velocity.y` parameter, even if the player was not hit on the ground. (float)

### <a name="changed_gethitvar_guard_velocity_x">guard.velocity.x</a> (nightly build only)

Returns the first value of the last HitDef's `guard.velocity` parameter, even if the player did not guard. (float)  
Note: Hitdefs currently do not accept a Y component for `guard.velocity`, so this trigger only uses `x` for consistency.

### <a name="changed_gethitvar_guardpoints">guardpoints</a>

Returns last HitDef `guardpoints` value. (int)

### <a name="changed_gethitvar_guardcount">guardcount</a> (nightly build only)

Returns how many hits the player has guarded without a chance to fight back. (int)

### <a name="changed_gethitvar_guarddamage">guarddamage</a>

Returns the second value of the last HitDef's `damage` parameter. (int)

### <a name="changed_gethitvar_guardpower">guardpower</a>

Returns the second value of the last HitDef's `givepower` parameter. In other words, the power received when guarding. (int)

### <a name="changed_gethitvar_hitpower">hitpower</a>

Returns the first value of the last HitDef's `givepower` parameter. In other words, the power received when getting hit. (int)

### <a name="changed_gethitvar_hitdamage">hitdamage</a>

Returns the first value of the last HitDef's `damage` parameter. (int)

### <a name="changed_gethitvar_id">id</a>

Returns ID of the last attacker that applied HitDef. (int)

### <a name="changed_gethitvar_kill">kill</a>

Returns the kill flag of the last hit or LifeAdd the character suffered. (int)

### <a name="changed_gethitvar_playerno">playerno</a>

Returns [PlayerNo](Triggers-(new)/#new_playerno) of the last attacker that applied HitDef. (int)

### <a name="changed_gethitvar_power">power</a> (nightly build only)

Returns how much power the player received from the last hit, regardless of getting hit or guarding. (int)

### <a name="changed_gethitvar_priority">priority</a> (nightly build only)

Returns the numerical value of the attack priority of the last HitDef. (int)

### <a name="changed_gethitvar_redlife">redlife</a>

Returns last HitDef `redlife` value. (int)

### <a name="changed_gethitvar_score">score</a>

Returns last HitDef `score` value. (float)

### <a name="changed_gethitvar_type">type</a>

Returns the value of either groundtype or airtype, depending on the character's StateType upon being hit. Such a trigger was documented in Mugen but did not work.


### <a name="changed_gethitvar_xaccel">xaccel</a> (nightly build only)

Returns the acceleration set by the hit. (float)  
This value is not used in the default configuration of Ikemen GO, but can be called by the players.  


## <a name="changed_p2bodydist">P2BodyDist</a> (nightly build only)

### <a name="changed_p2bodydist_y">Y</a> (nightly build only)

In Mugen, this trigger merely does the same as `P2Dist Y`. If a character has `ikemenversion`, it will instead return the distance between the size boxes of the two players.

### <a name="changed_p2bodydist_y">Z</a> (nightly build only)

P2BodyDist now also accepts a Z argument. When there is overlap between the players' Z width, it returns 0, otherwise returns the distance between their theoretical width boxes.  


## <a name="changed_p2dist_z">P2Dist Z</a> (nightly build only)

The `P2Dist` trigger now also accepts a `Z` argument. Returns the distance between the players in the Z axis.


## <a name="changed_parentdist_z">ParentDist Z</a> (nightly build only)

The `ParentDist` trigger now also accepts a `Z` argument. Returns the distance between the helper and its parent in the Z axis.


## <a name="changed_rootdist_z">RootDist Z</a> (nightly build only)

The `RootDist` trigger now also accepts a `Z` argument. Returns the distance between the helper and its root in the Z axis.


## <a name="changed_roundstate">RoundState = -1</a>

RoundState returns -1 during victory, win/results and continue screens.


## <a name="changed_stagevar">StageVar</a>

StageVar now accepts all stage parameters that [ModifyStageVar](State-controllers-(new)/#new_modifystagevar) state controller can change. In addition it accepts the following parameters (nightly build only):

>stageinfo.localcoord.x = *width* (int)  
>stageinfo.localcoord.y = *height* (int)  


## <a name="changed_teammode">TeamMode = Tag</a>

Now TeamMode can also return "Tag".

Note that TeamMode returns "Turns" during Ratio mode.

```ini
trigger1 = TeamMode = Tag
```