# TRIAL: LINEAGE - State Driven Dialogue Sample

* **Project**: [TRIAL: LINEAGE](https://norrisbrendan.itch.io/trial-lineage) (Arcjam 2026)
* **Role**: Solo Designer/Writer/Scripter
* **Engine**: Arcweave

## Design Context
During the course of the game, players score points, and after three rounds the person in last place is eliminated. This excerpt showcases how character motivation and the live board state dictate branching dialogue prior to the final round before elimination.

After the results of the second round are displayed, the player can speak with two of the three NPCs. Rather than static persuasion, each character's branch is determined by the state of the board (i.e. if they are in last place `last_place == true`). When the NPC Celeste is chosen for conversation, the player can influence her Round 3 token allocation - by framing it around risk-aversion due to the character's personality.

---

## Scene 1: Post-Round 2 Intermission - Celeste (Default State)
**Active State**: `celeste_last == false` | `r3_celeste` flag triggered  
**Design Goal**: Test the player's recognition of Celeste's personality triggers - anxiety around greed & betrayal. Rewards empathetic/protective framing with leverage in the upcoming round.

> *You walk over to Celeste. She's tapping her fingers on the table, eyes glued to the monitor.*  
> **CELESTE:** Oh, hey.  

* **[IF `player_last == true`]**  
  > **CELESTE:** There's one more round. We'll get you out of this, together.  
* **[ELSE]**  
  > **CELESTE:** We've just got to get through this last one.  

> **CELESTE:** I have no idea what Terra and Felix are even going to do this time around. Did you have a plan for this round?  

* **PLAYER CHOICE 1:** Yes.  
  > **CELESTE:** What were you thinking?  

  * **PLAYER SUB-CHOICE 1A:** It makes sense to target Felix.  
    *(Immediate successful influence. Celeste and Felix have opposing gameplay traits {Cooperative vs Greedy} and personality differences {Shy/Anxious vs Loud/Boisterous}.*  
  
    > **CELESTE:** Well he's not going to be happy about that, but I'm down. He's been eager to throw anyone under the bus all day.  
    > **CELESTE:** So it probably makes sense to try and make him bust. I'll throw my extra tokens on him this time.  
    > **CELESTE:** I trust you. Let's do this.
    
    `[STATE UPDATE: felix_tokens += 2]`
    
  * **PLAYER SUB-CHOICE 1B:** Let's blindside Terra.
    *(Requires secondary framing/influence check. Celeste has positive/neutral views of Terra and doesn't want to target unprovoked.)*
 
    > **CELESTE:** Wait, Terra? She hasn't seemed too bad so far. Why do you think we need to do this?

    * **PERSUASION CHECK A (Protective):** It's the safest way for us both to stay.
      > **CELESTE:** Oh, I didn't even think of that. If you think that's the best, I trust you.
      
      `[STATE UPDATE: terra_tokens += 2]`

    * **PERSUASION CHECK B (Aggressive):** She's too threatening.
      > **CELESTE:** Uh, maybe? But she hasn't really done anything for me to target her. Sorry...
      
      `[STATE UPDATE: Default back to 1/1/1 split on Player/Celeste/Terra]`

  * **PLAYER SUB-CHOICE 1C:** Actually, nevermind. I think it's safe to play it chill.
     > **CELESTE:** Makes sense. I'm probably just going to split my tokens up again. It's been working so far.
     
     `[STATE UPDATE: Default back to 1/1/1 split on Player/Celeste/Terra]`

* **PLAYER CHOICE 2:** Not really.
  > **CELESTE:** Makes sense. I'm probably just going to split my tokens up again. It's been working so far.

> **CELESTE:** Just one more round, then we can hopefully get more information on what's going on here.  
> **CELESTE:** I hope I can survive *one* round so my brothers stop making fun of me for failing at every venture I try.  
> **CELESTE:** Good luck!  
> *You leave Celeste to finish up her preparations.*

---

## Scene 2: Round 3 Elimination - Player Loss State
**Active State:** `player_last == true` after Round 3 Tiebreaker Score applied  
**Design Goal:** Deliver a tonal pivot that connects the protagonist's feelings of imposter syndrome (adopted heir of a noble family) to the horrors of the game.

> *You have been eliminated.*  
> *For a brief moment, you feel a sense of relief. The weight of your role has been lifted.*  
> *And then weightlessness sets in as the floor falls from beneath you.*  
> *Seconds later, you feel yourself collapse into the ground.*  
> *It's cold.*  
> *It's dark.*  

**`[TRIGGER: Ending - Game Over]`**
