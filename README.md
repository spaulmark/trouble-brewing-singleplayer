Single player "social deduction". 

Give it a try here: https://spaulmark.github.io/trouble-brewing-singleplayer/


## Scripts fork (tb-sim-scripts)

Pick a script from the dropdown next to the player count:

- **Trouble Brewing** – the original game.
- **Bad Moon Rising** – Grandmother, Gossip, Sailor, Chambermaid, Exorcist, Innkeeper, Gambler, Courtier, Professor,
  Minstrel, Tea Lady, Pacifist, Fool, Goon, Tinker, Moonchild, Godfather, Devil's Advocate, Assassin, Mastermind,
  Zombuul, Pukka, Shabaloth, Po (+ Mutant in place of Lunatic).
- **Sects & Violets (puzzle cut)** – Clockmaker, Dreamer, Seamstress, Oracle, Sage, Sweetheart, Klutz,
  No Dashii, Vortox, Fang Gu (+ TB/experimental padding).
- Experimental padding roles: Noble, Knight, Steward, Shugenja.

Skipped roles (nominations/voting/madness/character-changing) are listed on the in-game script sheet.

New UI bits: script sheet with ability text, a Town Log (deaths, executions that didn't kill, Klutz/Moonchild picks),
❓ choosers for Dreamer/Exorcist/Innkeeper, a one-shot chooser for Seamstress, and a forced pick when a
Klutz/Moonchild dies. Gameover tags: 🍺 = drunk, 🧪 = poisoned, 🌀 = Vortox made it false; hover a token at the reveal to see what made them drunk or poisoned.

Character art is the official icon set from [ThePandemoniumInstitute/botc-release](https://github.com/ThePandemoniumInstitute/botc-release),
resized into `icons/` (`<id>_g.webp` good, `<id>_e.webp` evil). Click a Courtier or Gambler to get a character picker.

The look is modelled on [clocktower.live](https://clocktower.live/): round parchment tokens with curved role names,
name banners, shrouds on the dead, and hover tooltips with each character's ability. It's all CSS, with none of
that site's image or font files.

**Gossip:** click a Gossip during the day to build a public statement from clauses (characters, alignment, types,
drunk/poisoned, counts, neighbours, distance to the Demon, how someone died, who the Demon chose or who woke last
night...), with NOT and AND/OR (AND binds tighter). It's judged against the real game state. If it's true and the
Gossip is a sober, living, real Gossip, someone dies tonight.
