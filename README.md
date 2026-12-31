# TRIAL: LINEAGE - Narrative & Systems Design Case Study

**Play in Browser:** https://norrisbrendan.itch.io/trial-lineage

**Design Document**: [View Case Study (PDF)](./TRIAL_LINEAGE_Case_Study.pdf)

**Branching Dialogue Sample**: [View State Sample (Markdown)](./branching-dialogue-sample.md)

**Game Jam**: Arcjam 2026 (Solo 72 Hour Submission), #3 Ranked in Gameplay  
**Engine**: Arcweave (HTML5)

## Overview
TRIAL: LINEAGE is a 10-15 minute social deduction and strategy visual novel. Four heirs from elite families compete in a three-round token allocation game. Players talk with other heirs, figure out their strategies, and influence NPC behavior to avoid placing last.

## Core Systems & Architecture
- **Game Theory Economy**: In each round, each player distributes three tokens (in any combination) across the four players. A twist in game design awards the player with the most tokens 0 points instead, weaponizing greed.
- **Multi-Faceted NPC State Logic**: Decision trees for **Felix**, **Celeste**, and **Terra** dynamically shift token allocation depending on the current state of the game, as well as adjusting to Player influence.
- **State-Reactive Dialogue**: Branching logic during conversations adapt to Player choices and NPC behaviors across four distinct endings.

## Scoring Matrix
Players are initially ranked on the number of tokens that they receive. Ties for first and last are allowed.

| Placement | Points | Notes |
| --- | --- | --- |
| 1st Place | 0 Points | Greedy outcome, considered a "bust" |
| 2nd/3rd Place | 1 Point per Token | Safety for landing in the middle |
| 4th Place | 1 Point per Token | 1 Point → Penalized for placing last |
| *Final Tiebreaker* | | "Busted" fewer times, higher final round token count |


## Character Archetypes/Motivations Per Round
| Player | Archetype | Round 1 (Before Twist) & Baseline | Round 2 (Twist Revealed) | Round 3 (Tiebreaker Revealed) |
| --- | --- | --- | --- | --- |
| **Felix** | *Hothead, Cocky* | Keeps all 3 tokens for himself, likely initiating greed | Tilts if in last place. Gives 3 tokens to second-to-last place/tied for last | Retains his previous round behavior. Can be influenced if in last to split his tokens → 2 for himself, 1 for last place |
| **Celeste** | *Altruistic, Shy* | Gives 1 token to Felix, Terra, and the Player | Retains her baseline 1/1/1 split. Afraid to place first and activate greed. | Panics if in last place, keeping all 3 tokens. If not in last, can be influenced to target Felix (easy) or Terra (hard) |
| **Terra** | *Analytical, Cold* | Keeps 2 tokens for herself, gifting 1 to the Player | Adjusts her baseline strategy. Keeps 2 tokens, gifts 1 to the player in first place. Switches to the Player if they interact. | Breaks down if in last and targets second-to-last. If not in last, can be persuaded to target Felix or gift spare token to Player. |  

## Arcweave Node Diagram
![TRIAL: LINEAGE Arcweave Node Graph](assets/Arcweave_Diagram.png)
