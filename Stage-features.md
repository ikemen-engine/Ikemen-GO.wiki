- [Changes to background parameters](Stage-features/#parameters)
  * [SinY, SinX of BGctrl](Stage-features/#parameters_sinxy)
  * [Skipped zoomout processing of boundhigh](Stage-features/#parameters_boundhigh)
  * [zoomdelta](Stage-features/#parameters_zoomdelta)
- [Background controllers](Stage-features/#bgctrl)
  * [sctrlid](Stage-features/#bgctrl_sctrlid)
- [Background definition](Stage-features/#background)
  * [AutoResizeParallax](Stage-features/#background_autoresizeparallax)
  * [ZoomScaleDelta](Stage-features/#background_zoomscaledelta)
  * [XBottomZoomDelta](Stage-features/#background_xbottomzoomdelta)
- [[Constants]](Stage-features/#constants)
- [[Info]](Stage-features/#info)
  * [AttachedChar](Stage-features/#info_attachedchar)
  * [RoundXDef](Stage-features/#info_roundxdef)
  * [RoundLoop](Stage-features/#info_roundloop)
- [[Music]](Stage-features/#music)
  * [bgmusic.roundX](Stage-features/#music_bgmusicroundX)
  * [bgmusic.life](Stage-features/#music_bgmusiclife)
  * [bgmusic.victory](Stage-features/#music_bgmusicvictory)
- [[PlayerInfo]](Stage-features/#playerinfo)
  * [p1p3dist](Stage-features/#playerinfo_p1p3dist)
- [[StageInfo]](Stage-features/#stageinfo)
  * [PortraitScale](Stage-features/#stageinfo_portraitscale)

# <a name="parameters">Changes to background parameters</a>

## <a name="parameters_sinxy">SinY, SinX of BGctrl</a>

MUGEN 1.1 has a bug that SinY and SinX of BGctrl ignore BGCtrlDef's looptime. Therefore, in Ikemen GO, the movement of SinY and SinX of the stage created with MUGEN 1.1 in mind may look strange. This can be solved by matching the looptime of BGCtrlDef and the two items (period) of the value of SinY or SinX.

## <a name="parameters_boundhigh">Skipped zoomout processing of boundhigh</a>

Reason for not including processing of boundhigh due to Zoomout:

In MUGEN 1.1, boundright and boundleft change according to the value of zoomout, so in Ikemen GO, processing to correspond to this is also included.

Similarly, boundhigh also changes according to the value of zoomout, but the value to be corrected is not constant depending on the stage, so no correction processing is included. The reason why this value to be corrected is not constant is because the zoomdelta of the background layer that determines the boundhigh of the stage is different for each stage. For boundright and boundleft, there is almost always a background layer with a reference zoomdelta of 1, so the value that is shifted due to the influence of zoomout is constant regardless of the stage. On the other hand, for boundhigh, the zoomdelta of the layer corresponding to the upper limit of the background is set to 0.2 so that it does not scroll much, or 1 in the case of a single picture stage. In this case, the correction value is smaller for the stage with zoomdelta 0.2 than for the stage with zoomdelta 1. Furthermore, it cannot be determined just by reading the def which layer determines the boundhigh (the layer with the smallest zoomdelta is not necessarily the one). Therefore, it is not possible to automatically correct the shift of boundhigh.

The reason why this is not a problem in MUGEN 1.1 is because there is a bug that the stage does not reach the display limit unless it is in the maximum zoomout state. And in some cases, boundhigh is set according to this, so the value to be corrected is not constant depending on the stage. Also, there are a few creators who set boundhigh ignoring the zoomout bug of 1.1. In this case, the lack of correction is the intended behavior of the creator.

## <a name="parameters_zoomdelta">zoomdelta</a>

>zoomdelta = *dzoom_x*, *dzoom_y* (float, float)  
>Specifies the amount that the camera zoom affects the scale of the element. Defaults to 1,1.  

The second item of Zoomdelta is not read in MUGEN 1.1, but here it is processed as Y direction Zoomdelta. If omitted, the same value as the first item is entered and the same processing as MUGEN 1.1 is performed.

# <a name="bgctrl">Background controllers</a>

## <a name="bgctrl_sctrlid">sctrlid</a>

>sctrlid = *ID* (int)  
>Specifies an ID number to refer to this background controller element by. This is used to allow [ModifyBGCtrl](State-controllers#new_modifybgctrl) state controller to specify which background controller should be affected. Different background controller elements can share the same ID number if necessary.  

# <a name="background">Background definition</a>

## <a name="background_autoresizeparallax">AutoResizeParallax</a>

>AutoResizeParallax = resize_flag (boolean)  
>Set to 1 to auto correct the parallax size when zooming out. Defaults to 0.  

A parameter for the BG layer. Specifies whether to automatically adjust the size of the parallax when zooming out. Omitted by default. By setting this to 0 and specifying *ZoomDelta*, you can reproduce the same behavior as when the parallax zooms out in MUGEN 1.1.

## <a name="background_zoomscaledelta">ZoomScaleDelta</a>

>ZoomScaleDelta = zscale_dx, zscale_dy (float, float)  
>Reverse-correction of ZoomDelta. Defaults to 0,0.  

A parameter for the BG layer. Can apply an inverse correction to Zoomdelta. Mainly used to correct the distortion of the image ratio when zooming out. Reads two values for x and y, and it is also possible to apply the inverse correction only to one side by omitting one.

## <a name="background_xbottomzoomdelta">XBottomZoomDelta</a>

>XBottomZoomDelta = xzoom (float)  
>Specifies the X scale reduction rate of the bottom edge of the image when zooming out. Omitted by default.  

This BG layer parameter is meant to be used as a counter measure against phenomenon where the X scale on the bottom surface becomes abnormally small and freezes when it is severely zoomed out on a stage using 3D parallax (this behavior is according to specification, not a bug). The parameter works only if [AutoResizeParallax](Stage-features/#background_autoresizeparallax) is set to 1.

# <a name="constants">[Constants]</a>

Stages in Ikemen GO can have float type constant variables set under stage's DEF *[Constants]* section. In-game these constant variables are detectable by all characters via [StageConst](Triggers/#new_stageconst) trigger. Constant variable names should not have spaces and brackets.

```ini
[Constants]
WaterGround = 1
```

# <a name="info">[Info]</a>

## <a name="info_attachedchar">AttachedChar</a>

The character with the specified path appears as the character on the stage side. The main use is to allow stages to realize functions that cannot be implemented with stage DEF file alone.

This extra character is not taken into account for anything match related (not rendering lifebar, doesn't have to be beaten to finish the round, is not killable, is not part of P1 or P2 team). `TeamSide` trigger returns 0 for this character.

Hint: Use `AssertSpecial` sctrl in order to turn the attached character invisible and/or make it not affecting the camera/pushboxes. [RedirectID](State-controllers/#changed_all_redirectid) may be useful for creating stage interactions.

*Example:*

```ini
AttachedChar = stages/myStage/stageInteraction.def
```

## <a name="info_roundxdef">RoundXDef</a>

`RoundXDef` parameters can be used to preload more than 1 stage before match and swap to it at particular round. *X* in parameter name refers to round number and the parameter points to stage DEF file. Data read from `RoundXDef`, `AttachedChar` and music parameters are not read again in stages preloaded via `RoundXDef` parameter - they use parameter values from the main stage instead. Last loaded stage remains if next round doesn't have `RoundXDef` parameter assigned. Specified path can be relative to the main stage DEF file, *data* directory, or top ikemen directory.

Hint: The main stage itself can be either normal stage (in such case assigning `round1def` parameter doesn't make much sense) or a shell for example only with *[Info]* and *[Music]* sections, if it's meant to be used just to load particular `RoundXDef` parameters combination.

*Example:*

```ini
round1def = stages/kfm.def
round2def = stages/kfm_evenning.def
round3def = stages/kfm_night.def
```

## <a name="info_roundloop">RoundLoop</a>

If set to 1, main stage, as well as stages loaded via [RoundXDef](Stage-features/#info_roundxdef) parameters, will show up in ascending order (regardless of round numbers assigned in `RoundXDef` parameters), looped over if needed.

# <a name="music">[Music]</a>

## <a name="music_bgmusicroundX">bgmusic.roundX</a>

Behaves like bgmusic, but refers to a track that should play on the round specified in the parameter's name (e.g. bgmusic.round2 would play on the second round).

Optional adjustments:
* `bgmloopstart.roundX`
* `bgmloopend.roundX`
* `bgmvolume.roundX`

## <a name="music_bgmusiclife">bgmusic.life</a>

Like bgmusic but refers to track that should trigger when the character's life reaches certain percentage value. This feature can be expanded via select.def musiclife character and stage parameters.

Optional adjustments:
* `bgmratio.life`: percentage of life that should trigger bgmusic.life track (30% by default)
* `bgmtrigger.life`: 0 = music triggers only when character is at risk of being eliminated (there won't be next round when he/she lose), 1 = music triggers in all rounds
* `bgmloopstart.life`
* `bgmloopend.life`
* `bgmvolume.life`

## <a name="music_bgmusicvictory">bgmusic.victory</a>

Like bgmusic but refers to track that should trigger right after the final round K.O. and continue throughout the victory screen. This feature can be expanded via select.def musicvictory character and stage parameters.

Optional adjustments:
* `bgmloopstart.victory`
* `bgmloopend.victory`
* `bgmvolume.victory`

# <a name="playerinfo">[PlayerInfo]</a>

## <a name="playerinfo_p1p3dist">p1p3dist</a>

* `p1p3dist`: specifies amount of pixels between team members at the round start (the value automatically takes stage localcoord into account) (default: 25)

# <a name="stageinfo">[StageInfo]</a>

## <a name="stageinfo_portraitscale">PortraitScale</a>

Specifies the display scale of the portrait for screenpack rendering. This value overwrites localcoord-compliant display scale.

```ini
portraitscale = 1.0
```
