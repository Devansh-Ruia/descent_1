# Design grid

## 2026-11-27

### Decisions

- Snare is merged into Bluff: "fake a commitment or a mistake, then punish the punish."
- Bluff's cancel has recovery above zero.
- A canceled commitment sets Opportunistic's whiff flag when cancel recovery ends, not when the cancel starts.
- A Bluff feint counts as an Adaptive timing sample. Assumed: an adapted bucket makes the enemy ignore feints at that timing.
- Build checks: cancel recovery must be longer than Impatient's lull detection plus its buffed travel, and shorter than Proud's heavy from windup to impact.
- Cross-tool note: feints and swings share Adaptive buckets. A feint makes a later swing at the same timing whiff, and a feint can evict an older adaptation (watch for overlap with Pivot).
- Building Bluff requires amending the AGENTS.md rule 'Adaptive reads only accepted J presses, never counters' to include Bluff feints, and updating design-guard to match. Counters stay excluded. Do not amend either until Bluff is built.

### Bluff column

| Enemy | Bluff | Reason |
| --- | --- | --- |
| Vengeful + Impatient | Backfire | The cancel is a lull, and Impatient's buffed entry lands during cancel recovery. |
| Vengeful + Methodical | Weak | The string ignores the feint, and the feint spends time while the string keeps coming. |
| Vengeful + Proud | Strong | Draws Proud's heavy answer and punishes the whiff; the punish arms Vengeful, so it wants to be a short-arming hit such as Needle (see Needle decisions). |
| Vengeful + Opportunistic | Strong | Fakes the mistake Opportunistic punishes, with the whiff flag at the end of cancel recovery; same Vengeful cost on the payoff. |
| Adaptive + Impatient | Backfire (repeat: Backfire) | The cancel is a lull, and Impatient's buffed entry lands during cancel recovery. |
| Adaptive + Methodical | Weak (repeat: Weak) | The string ignores the feint either way; the feint only samples a bucket. |
| Adaptive + Proud | Strong (repeat: Weak; assumes an adapted bucket ignores feints, Backfire if it punishes them) | The first feint draws the heavy answer; at an adapted timing Proud stops biting. |
| Adaptive + Opportunistic | Strong (repeat: Weak; assumes an adapted bucket ignores feints, Backfire if it punishes them) | The first fake mistake draws the punish; at an adapted timing Opportunistic ignores it. |

## 2026-11-27, Needle

### Decisions

- Needle is safe against Vengeful by trade, not by recovering faster. A landed Needle arms Vengeful for a shorter window than a landed J. Store the arm duration per move as tuning data.
- Current code arms the full 2.5 s window on any landed J regardless of damage, so this needs a code change when Needle is built.
- Build check: Needle's whiff recovery must last until Opportunistic's advance lands. If Needle recovers first, both Opportunistic cells drop to Weak.

### Needle column

| Enemy | Needle | Reason |
| --- | --- | --- |
| Vengeful + Impatient | Strong | Needle is the cheap punish for Impatient's forced entry, and its short arm window is what Vengeful lets you afford. |
| Vengeful + Methodical | Strong | Fast enough to interrupt the reset; arms Vengeful for less than a J. |
| Vengeful + Proud | Neutral | Needle isn't power or a symmetric clash, so Proud's bonus never fires, and nothing in Needle exploits Proud. Bluff answers this row. |
| Vengeful + Opportunistic | Backfire | Opportunistic sits just outside Needle's range, so Needle whiffs or steps into bad spacing, and it punishes both. A landed Needle arms Vengeful on top. |
| Adaptive + Impatient | Strong (repeat: Weak) | The first punish of the entry lands. At a learned timing it whiffs and the buffed entry lands. |
| Adaptive + Methodical | Strong (repeat: Weak) | Interrupts the reset once. The reset is the guard beat, so every reset interrupt samples GUARD (main.gd:595-599), and changing buckets means giving up the interrupt that answers Methodical. |
| Adaptive + Proud | Neutral (repeat: Weak) | Same reasoning as Vengeful + Proud. Repeats whiff. |
| Adaptive + Opportunistic | Backfire (repeat: Backfire) | Whiffs at Opportunistic's spacing. An adapted bucket makes the whiff certain. |
