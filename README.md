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

![TRIAL: LINEAGE Arcweave Node Graph](assets/Arcweave_Diagram.png)
