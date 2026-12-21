## <a name="new_dialogue">Dialogue</a>

Sets up a dialogue between characters, shown in dialogue boxes defined by the screenpack. The dialogue starts right before the fight is called in round 1 (last frame of RoundState = 1), or after the final round ends (RoundState = 4, before the screen fades out). If more than one player has set up a dialogue, one of them is chosen at random.

Each time the controller runs, it replaces the dialogue set up before by the same player.

**Required parameters:**

**textX = "*text*" (string)**
One text of the dialogue, typed out letter by letter. The texts are shown in order of *X*, starting from `text1`. The text can contain [tokens](#new_dialogue_tokens) that control the dialogue boxes. It's a string expression, so names and other values can be joined into it.

**Optional parameters:**

**speakerX = *player_id* (int)** (nightly build only)
PlayerID of a player who takes part in the dialogue, for example `speaker1 = enemyNear, ID`. A text starting with `<speaker:X>` is said by that player. Texts without it are said by the player who ran the controller.

**hidebars = *bars_flag* (int)**
Set to nonzero to hide the lifebars as soon as the controller runs. By default they are hidden only when the dialogue starts.

**force = *force_flag* (int)**
Set to nonzero to start the dialogue right away, instead of waiting for round 1 or the end of the match.

The look and timing of the dialogue come from the screenpack's `[Dialogue Info]` group. The dialogue has two sides, p1 and p2, using the `p1.` and `p2.` screenpack parameters. A text is shown on the p1 side if its speaker is on the team of the player who ran the controller, and on the p2 side otherwise, unless it starts with `<side:X>`. Each side shows the face and displayname of its latest speaker. Before anyone speaks, the p1 side shows the player who ran the controller, and the p2 side shows its first speaker, or else that player's first enemy. When the next text is on the same side, it replaces the previous text. When it's on the other side, the previous text stays shown.

### <a name="new_dialogue_tokens">Text tokens</a>

**Nightly build only:**
Tokens use `:` instead of `=`, and the tokens that acted on players were removed. See [Updating to 1.1](Updating-to-1.1.md#char_sctrl_dialogue).

Tokens go inside the text in `<>` brackets. `<speaker>` and `<side>` apply to the whole text, so they go at the start of it, before any other token or letter, and once each. The other tokens take effect when the typing reaches them. In tokens starting with `pX`, X is the side (1 or 2). They are named after the `[Dialogue Info]` parameters they change. `<wait>`, `<clear>` and `<cue>` also work in [VictoryQuote](State-controllers-(changed).md#changed_victoryquote_text) texts.

| Token | Changes | Example |
| --- | --- | --- |
| `<speaker:X>` | The text is said by the player set with `speakerX`. | `<speaker:1>Two of you? Fine.` |
| `<side:X>` | Shows the text on side 1 or 2, instead of the speaker's team side. For example to put two teammates on opposite sides. | `<speaker:1><side:2>Right behind you.` |
| `<pX.name:text>` | `pX.name` text. Defaults to the speaker's displayname. | `<p2.name:Mysterious Stranger>` |
| `<pX.face.spr:group_no,sprite_no>` | `pX.face.spr`, from the side's speaker's sprites. | `<p1.face.spr:9100,1>` |
| `<pX.face.anim:anim_no>` | `pX.face.anim`, from the side's speaker's animations. -1 hides the face. | `<p1.face.anim:9100>` |
| `<pX.face.active.spr:group_no,sprite_no>` | `pX.face.active.spr`, the face shown while the side is talking. | `<p1.face.active.spr:9100,2>` |
| `<pX.face.active.anim:anim_no>` | `pX.face.active.anim`. -1 hides it, so the normal face is shown while talking. | `<p1.face.active.anim:9101>` |
| `<wait:ticks>` | Pauses the typing for *ticks* game ticks. | `Well...<wait:60> fine.` |
| `<clear>` | Clears the text typed so far. | `First.<wait:30><clear>Second.` |
| `<cue:name>` | Nothing on screen. [DialogueVar(cue)](Triggers-(new).md#new_dialoguevar) returns *name* for one frame. | `Have at you!<cue:attack>` |

Sounds, animations, state changes and maps belong in the character's code. Mark the moment in the text with `<cue:name>` and check it with [DialogueVar](Triggers-(new).md#new_dialoguevar), as in the examples below.

Both SotN examples recreate the (in)famous Symphony of the Night cutscene. Click on the image to watch the video.

[![Ikemen GO SotN cutscene](http://img.youtube.com/vi/BbUnJT9KnnU/0.jpg)](http://www.youtube.com/watch?v=BbUnJT9KnnU "Ikemen GO SotN cutscene")

**Example 1:**
Intro dialogue. `speaker1` is the enemy, and `<speaker:1>` gives them their lines. Faces change with tokens, and each voice line plays when the text reaches its cue.
```ini
[State 191, Dialogue]
type = Dialogue
trigger1 = enemy,Name="Demitri Maximoff"
hidebars = 1
speaker1 = enemy,ID
text1 = "<p1.face.spr:9100,0><p2.face.spr:9100,4><cue:voice1>Die monster.<wait:60> You don't belong in this world!"
text2 = "<speaker:1><cue:enemyvoice1>It was not by my hand that I am once again given flesh.<wait:120> I was called here by humans, who wish to pay me tribute.<wait:170>"
text3 = "<p1.face.spr:9100,1><cue:voice2>Tribute!?!<wait:30> You steal men's souls, and make them your slaves!<wait:90>"
text4 = "<speaker:1><p2.face.spr:9100,2><cue:enemyvoice2>Perhaps the same could be said of all religions...<wait:30>"
text5 = "<p1.face.spr:9100,7><cue:voice3>Your words are as empty as your soul!<wait:80><p1.face.spr:9100,4> Mankind ill needs a savior such as you!<wait:70>"
text6 = "<speaker:1><p2.face.spr:9100,5><cue:enemyvoice3>What is a man?<wait:75><p1.face.spr:9100,2> A miserable little pile of secrets!<wait:75> But enough talk...<wait:30> Have at you!"

[State 191, Voice 1]
type = PlaySnd
trigger1 = DialogueVar(cue) = "voice1"
value = 9100,0

[State 191, Voice 2]
type = PlaySnd
trigger1 = DialogueVar(cue) = "voice2"
value = 9100,1

[State 191, Voice 3]
type = PlaySnd
trigger1 = DialogueVar(cue) = "voice3"
value = 9100,2

[State 191, Enemy voice 1]
type = PlaySnd
trigger1 = DialogueVar(cue) = "enemyvoice1"
value = 9100,0
redirectid = enemy,ID

[State 191, Enemy voice 2]
type = PlaySnd
trigger1 = DialogueVar(cue) = "enemyvoice2"
value = 9100,1
redirectid = enemy,ID

[State 191, Enemy voice 3]
type = PlaySnd
trigger1 = DialogueVar(cue) = "enemyvoice3"
value = 9100,2
redirectid = enemy,ID
```
The same in ZSS:
```go
if enemy,Name = "Demitri Maximoff" {
	dialogue{
		hideBars: 1;
		speaker1: enemy,ID;
		text1: "<p1.face.spr:9100,0><p2.face.spr:9100,4><cue:voice1>Die monster.<wait:60> You don't belong in this world!";
		text2: "<speaker:1><cue:enemyvoice1>It was not by my hand that I am once again given flesh.<wait:120> I was called here by humans, who wish to pay me tribute.<wait:170>";
		text3: "<p1.face.spr:9100,1><cue:voice2>Tribute!?!<wait:30> You steal men's souls, and make them your slaves!<wait:90>";
		text4: "<speaker:1><p2.face.spr:9100,2><cue:enemyvoice2>Perhaps the same could be said of all religions...<wait:30>";
		text5: "<p1.face.spr:9100,7><cue:voice3>Your words are as empty as your soul!<wait:80><p1.face.spr:9100,4> Mankind ill needs a savior such as you!<wait:70>";
		text6: "<speaker:1><p2.face.spr:9100,5><cue:enemyvoice3>What is a man?<wait:75><p1.face.spr:9100,2> A miserable little pile of secrets!<wait:75> But enough talk...<wait:30> Have at you!"
	}
}
switch DialogueVar(cue) {
	case "voice1":
		playSnd{value: 9100,0}
	case "voice2":
		playSnd{value: 9100,1}
	case "voice3":
		playSnd{value: 9100,2}
	case "enemyvoice1":
		playSnd{value: 9100,0; redirectID: enemy,ID}
	case "enemyvoice2":
		playSnd{value: 9100,1; redirectID: enemy,ID}
	case "enemyvoice3":
		playSnd{value: 9100,2; redirectID: enemy,ID}
}
```

**Example 2:**
Win dialogue. The enemy's name is joined into the text, and cues change animations and states.
```ini
[State 180, Dialogue]
type = Dialogue
trigger1 = Win && enemy,Name="Demitri Maximoff"
speaker1 = enemy,ID
text1 = "<speaker:1><p1.face.spr:9100,6><p2.face.spr:9100,3><cue:defeated>How?<wait:120> How is that I have been so defeated?<wait:120>"
text2 = "<p1.face.spr:9100,3><cue:voice>" + (enemy,DisplayName) + ", you have been doomed ever since you lost the ability to love.<wait:20>"
text3 = "<speaker:1><p2.face.spr:9100,0><cue:enemyvoice>Ah...<wait:90> sarcasm.<p1.face.spr:9100,5><wait:40><cue:leave>"

[State 180, Enemy defeated voice]
type = PlaySnd
trigger1 = DialogueVar(cue) = "defeated"
value = 9200,0
redirectid = enemy,ID

[State 180, Stand]
type = ChangeAnim
trigger1 = DialogueVar(cue) = "defeated"
value = 0

[State 180, Enemy defeated state]
type = SelfState
trigger1 = DialogueVar(cue) = "defeated"
value = 5500
redirectid = enemy,ID

[State 180, Voice]
type = PlaySnd
trigger1 = DialogueVar(cue) = "voice"
value = 9200,0

[State 180, Enemy voice]
type = PlaySnd
trigger1 = DialogueVar(cue) = "enemyvoice"
value = 9200,1
redirectid = enemy,ID

[State 180, Leave]
type = ChangeState
trigger1 = DialogueVar(cue) = "leave"
value = 186
```
The same in ZSS:
```go
if win && enemy,Name = "Demitri Maximoff" {
	dialogue{
		speaker1: enemy,ID;
		text1: "<speaker:1><p1.face.spr:9100,6><p2.face.spr:9100,3><cue:defeated>How?<wait:120> How is that I have been so defeated?<wait:120>";
		text2: "<p1.face.spr:9100,3><cue:voice>" + (enemy,DisplayName) + ", you have been doomed ever since you lost the ability to love.<wait:20>";
		text3: "<speaker:1><p2.face.spr:9100,0><cue:enemyvoice>Ah...<wait:90> sarcasm.<p1.face.spr:9100,5><wait:40><cue:leave>"
	}
}
switch DialogueVar(cue) {
	case "defeated":
		playSnd{value: 9200,0; redirectID: enemy,ID}
		changeAnim{value: 0}
		selfState{value: 5500; redirectID: enemy,ID}
	case "voice":
		playSnd{value: 9200,0}
	case "enemyvoice":
		playSnd{value: 9200,1; redirectID: enemy,ID}
	case "leave":
		changeState{value: 186}
}
```

**Example 3:**
Team dialogue. The partner is on the same team, so their text would go on the p1 side. `<side:2>` moves it to the p2 side, so the two teammates face each other.
```ini
[State 191, Dialogue]
type = Dialogue
trigger1 = NumPartner > 0
speaker1 = partner,ID
speaker2 = enemyNear,ID
text1 = "We fight together."
text2 = "<speaker:1><side:2>Right behind you."
text3 = "<speaker:2>Two of you? Fine."
```
The same in ZSS:
```go
if numPartner > 0 {
	dialogue{
		speaker1: partner,ID;
		speaker2: enemyNear,ID;
		text1: "We fight together.";
		text2: "<speaker:1><side:2>Right behind you.";
		text3: "<speaker:2>Two of you? Fine."
	}
}
```
-------------------------
## <a name="changed_victoryquote">VictoryQuote parameters</a>

### <a name="changed_victoryquote_text">text</a> (nightly build only)

**text = "*quote*" (string)**
Sets the victory quote text directly instead of choosing one of the quotes from the character's `[Quotes]` group. Takes priority over `value`.

The text can contain the shared [text tokens](State-controllers-(new).md#new_dialogue_tokens) `<wait:ticks>`, `<clear>` and `<cue:name>`, plus `<winname:text>`, which changes the winner name shown on the victory screen. While a quote is typed, the speaking winner's portrait is replaced by its `pX.active` portrait, if the screenpack defines one.

### <a name="changed_victoryquote_team">team</a> (nightly build only)

**team = *team_flag* (int)**
Set to 1 to also show the quotes of winning teammates after this player's, if they ran VictoryQuote during the match. Set to 0 to show only the leader's quotes. A teammate's own `team` overrides the leader's, and the leader's overrides the screenpack's `winquote.team.enabled`, which defaults to 0.

**Example:**
```ini
[State Test]
type = VictoryQuote
trigger1 = RoundState = 4
text = "You fought well.<wait:30> But not well enough!<cue:laugh>"
team = 1
```

-------------------------
## <a name="new_dialoguevar">DialogueVar</a> (nightly build only)

Returns information about the text being typed out by the [Dialogue](State-controllers-(new).md#new_dialogue) state controller, or by [VictoryQuote](State-controllers-(changed).md#changed_victoryquote_text) on the victory screen.

**Format:**
DialogueVar(param_name)

**Arguments:**
param_name
The name of the parameter to check. Valid values are:
- `cue` (string): the name of the `<cue:name>` token reached by the text typing. It's returned for one frame, then "" until the next cue. Cues reached on the same frame are returned on consecutive frames. Cues in text skipped by the player are not returned.
- `line` (int): number of the text being shown, starting at 1. On the victory screen, the texts of all speaking teammates are counted one after another. 0 when no text is shown.
- `side` (int): dialogue side that is speaking, 1 or 2. 0 on the victory screen, or when no text is shown.
- `playerid` (int): PlayerID of the player who is speaking. -1 when no text is shown.
- `skipped` (boolean int): 1 for one frame after the player skipped the rest of a text. Its cues aren't returned, so code that waits for them can catch up here.

**Example:**
```ini
[State 191, Voice]
type = PlaySnd
trigger1 = DialogueVar(cue) = "voice1"
value = 9100,0
```