**Changes made since 0.98.2 (already commited)**

[ikemenVersion](Character-features/#def_info_ikemenversion)

- DefenceMulSet: Contrary to what the docs state, in all version of MUGEN, the value parameter for DefenceMulSet does not multiply the player's defense, but rather scales the amount of damage taken by that amount. Also mugen DefenceMulSet starts working only when character is already in hit state (typically from second hit onward). To maintain backward compatibility with this behaviour ikemen uses 2 new DefenceMulSet parameters ([mulType](State-controllers/#changed_defencemulset_multype) and [onHit](State-controllers/#changed_defencemulset_onhit)) which default values depends on ikemenversion. With ikemenversion > 0 the state controller works as advertised by default (defence is multiplied instead of divided, no delay before it kicks in), otherwise bugged mugen behaviour is replicated.

- Projectile chainid, nochainid: Contrary to MUGEN docs, Projectile sctrl does not support ChainID and NochainID parameters at all, which has been replicated by default. With ikemenversion > 0 the Projectile state controller takes those parameters into account.

--------------------
[DefenceMulSet parameters](State-controllers/#changed_defencemulset)

### <a name="changed_defencemulset_multype">MulType</a>
- **mulType** `int` `limit: >=0, <=1` `default: depending on ikemenversion`  
If 0, it multiplies all damage by mulType. (Mugen default behaviour)  
If 1, it multiplies the defence by mulType.  

**Note:** [ikemenVersion](Character-features/#def_info_ikemenversion) changes default value of this parameter.

### <a name="changed_defencemulset_onhit">OnHit</a>
- **onHit** `bool` `default: depending on ikemenversion`  
If false, defenceMulSet works without delay.   
If true, defenceMulSet effect is only active if the char is already in `moveType = H`. (Mugen default behaviour)  

**Note:** [ikemenVersion](Character-features/#def_info_ikemenversion) changes default value of this parameter.