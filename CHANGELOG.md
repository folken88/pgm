# PGM — Patch Notes

**Personal Game Master** ([pgm.folkengames.com](https://pgm.folkengames.com)) — a Pathfinder 1e
dungeon crawl you can play entirely by ear.

The version shown in the top-right of the app is the build you're playing. It's also in the
subject line of every patch-note email, so you can always tell which notes match your game.
Newest release first. The developer-facing one-liners live in `backend/src/version.js`.

## Credits

PGM is made by:

- **Tobias Merriman** — designer. The vision, the art, and the house rules the engine runs on.
- **Josh Morrison** — co-designer and quality assurance tester. A screen-reader user whose
  playtests and reports shaped the spoken menus, the repeatable guide, the repeat key, and the
  whole key-driven navigation model — PGM plays by ear because of him.
- **Claude Code** — development.

---

## v1.20.75 — 2026-12-01

- **Time Stop fix (poker v3.37.190 sync).** Time Stop gives you a few free castings this turn. If you did not
  use them all and ended your turn with a weapon attack, the leftovers were still free on a later turn. They
  now end with the turn you cast Time Stop in.

## v1.20.74 — 2026-12-01

- **Olbryn's bloodline spells (poker v3.37.189 sync).** Toby ruled that Olbryn's odd elemental bloodline spells
  should be lightning, time and teleport spells, and Josh picked them. Olbryn's bloodline now gives him Shocking
  Grasp, Scorching Ray, Haste, Dimension Door, Teleport, Chain Lightning, Elemental Body, Stormbolts and Time
  Stop. Any other sorcerer with the elemental bloodline keeps the rulebook's list.
- **New spell: Stormbolts** (Advanced Player's Guide, 8th level). Lightning strikes up to 6 foes for 1d8 per
  caster level (max 20d8). Fortitude halves it; a foe that fails is also stunned for a round. Clerics, oracles,
  druids, wizards and sorcerers can take it.

## v1.20.73 — 2026-11-19

- **Bloodragers get their own bloodline powers (poker v3.37.188 sync).** A bloodrager used to borrow the
  sorcerer's bloodline powers. It now has the Advanced Class Guide ones: powers at levels 1, 4, 8, 12, 16
  and 20, and bonus spells at 7, 10, 13 and 16. As in the book they work only while you bloodrage; the
  level-20 powers are always on.
- **What is in:** claws you can use every round, resistances, natural armor, luck bonuses, wings, a breath
  weapon, Hellfire Strike and Elemental Strikes (a swift action, one round of extra energy on your hits),
  Destined Strike, riders on your critical hits, and the choices you make when the rage starts (Demonic
  Bulk, the Arcane Bloodrage spells, Fury of the Fey) as free-action buttons.
- **What is not yet:** 21 powers that lean on something this game lacks (a charge, a grid, attacks of
  opportunity against casters) are listed as 'not yet' on the bloodline's info entry.
- **Fix:** a bloodline's bonus spell that the engine only had inside a class's own list (Bless, Haste,
  Mage Armor and others) was reported as missing and never granted. Sorcerers were affected too.

## v1.20.72 — 2026-11-19

- **Bloodline claws are real claw attacks (poker v3.37.187 sync).** Abyssal and Draconic Claws used to be
  a small damage bonus for the room. They are the book's power now: each use is one round of two claw
  attacks at your full attack bonus, 1d4 plus Strength each. They count as magic from 5th level, deal
  1d6 from 7th, and carry 1d6 of energy from 11th. You have 3 plus your Charisma modifier rounds a room.
- **The Draconic bloodline picks a dragon.** All ten dragons of the core book. The dragon sets the energy
  of your claws, your resistance, your breath weapon and your level-20 immunity. A cone breath reaches up
  to four foes, a line breath two. A sorcerer's spells of that energy deal 1 more damage per die.
- **Dragon Resistances** stop at 10, as the book has it (they reached 20 at 15th level before).

## v1.20.71 — 2026-11-18

- **Enemies throw at a flying party (poker v3.37.185 sync).** A grounded melee foe that can see only
  flyers no longer claws at the air: it throws a javelin, a dagger, a sling stone, darts, or (giants) a
  boulder. Minus 4 to hit and a lighter hit than its melee. Beasts, vermin, oozes, constructs and
  claw-and-tooth fighters have nothing to throw.
- **Grapple follows the book.** A grab grapples: the foe is minus 2 to attacks and AC and cannot get
  away, but it still fights its holder or tries to break out. Grapple it again on your next turn to pin
  it; grapple a pinned foe to crush it. A hold that is not renewed ends. A hero's hold also really holds
  now: it used to slip the moment the foe's turn came.
- **Bloodlines.** Corrupting Touch and Grave Touch are touch attacks with no save. Heavenly Fire burns
  evil creatures fully, neutral ones for half, good ones not at all.

## v1.20.70 — 2026-11-17

- **Josh's fourth pass (poker v3.37.184 sync).** The six buffs that cover the whole party under a
  single-target name now end in "(Communal)": Protection from Cold / Acid / Electricity / Sonic / Fire and
  Greater Magic Weapon. One-ally spells (Resist Energy, Stoneskin, Protection from Arrows) keep their plain
  names. A self buff's line ends with its full stop.

## v1.20.69 — 2026-11-17

- **Josh's third pass (poker v3.37.183 sync).** Teleport and Dimension Door cast with no chosen passenger now
  send a melee ally and the caster last; before, a high-level caster headed the by-level sort and blinked
  himself. An area spell with no damage type no longer logs a dangling space ("(46 )").

## v1.20.68 — 2026-11-17

- **Josh's second pass.** A carver (barbarian, fighter from level 9) who stays on the same foe makes a full
  attack with iteratives instead of a single cleave swing; a new target is still the sweep. A bot's metamagic
  rides its cast line ("casts an INTENSIFIED EMPOWERED Chain Lightning") instead of a line of its own.

## v1.20.67 — 2026-11-17

- **Josh's caster pass.** A multi-target spell's picks lead and the rest of the field fills its reach
  (Mass Hold Person/Monster, Confusion, Fear, Scare); a mind-immune pick no longer wastes a mass spell.
  Bots summon in boss rooms only unless they are summoner-style.

## v1.20.66 — 2026-10-07

- **Credits.** Josh Morrison is co-developer: package.json contributors and the version header.

## v1.20.65 — 2026-10-06

- **The unseen foe says what it is.** The invisibility line states the PF1 50% concealment rule
  instead of "you cannot strike it"; a full-attack concealment miss reads "unseen".

## v1.20.64 — 2026-10-04

- **The imports reach the table.** Unlisted kit spells fall back by tier (attack/control, buffs,
  then the situational copies), and a bot caster draws one random wildcard spell per spell level
  per run from what its default loadout left out. Slots still cap the casts.

## v1.20.63 — 2026-10-04

- **Stunning Fist says its save.** The line always names the Fort save: slain outright (no save
  needed), immune, fails and stunned, or shakes it off.

## v1.20.62 — 2026-09-29

- **APG/UM batch A1.** Ear-Piercing Scream, Frigid Touch, Stone Call, Sirocco and Cleanse on their
  PF1 class lists. Engine riders: no-save/no-SR area spells, fatigue and grounding riders, the
  staggering touch, the cleansing heal; a flyer torn from the sky re-flies when it stands.

## v1.20.61 — 2026-09-25

- **The roll goes quiet.** The caster bots' doctrine roll and the read-the-room call are
  log-only events now; nothing is narrated. Decisions unchanged.

## v1.20.60 — 2026-09-24

- **The squishy theurge and the second hook.** A theurge counts as squishy (Freedom of Movement
  goes to the hooked flyer; enemy grapple weighting). A second chain-hook on an already-held hero
  no longer snatches them out of the air again. "an Ikualo'a".

## v1.20.59 — 2026-09-24

- **The Iron Gods firearms.** Grit (Wis mod a room, +1 on a gun kill or crit) and three gunslinger
  deeds: Up Close & Deadly, Dead Shot, Gunslinger's Dodge. Every foe with a firearm shoots at touch AC.
  Three Numerian shooters (Silverhawk Shooter, Torch City Guard, Drone 8.0 Myrmidon) join the bestiary.

## v1.20.58 — 2026-09-23

- **The doctrine roll.** Each turn a bot with more than one intent rolls buff / control / dispel /
  attack by role (support 40/30/0/30, arcane 15/35/10/40, theurge 35/30/20/15, magus and inquisitor
  20/0/10/70, four-level casters 25/0/0/75, everyone else 100% attack), takes the best action of that
  kind, and falls through by weight when the roll has nothing worth doing. Heals, revives, wards and
  free features ignore the roll; the first decision of a room is the best buff; the roll is spoken.

## v1.20.57 — 2026-09-23

- **Toby's rulings (poker v3.37.170).** Holy Smite (vs evil) and Unholy Blight (vs good) follow the
  PF1 alignment table; paladin / antipaladin / ranger / bloodrager cast 1st-level spells from level 1
  (the rest of the ladder stays slow); the bloodrager list grows to the ACG list; bloodragers pick
  bloodlines (bonus spells once a room; a picked bloodline replaces the generic Bloodline Surge).

## v1.20.56 — 2026-09-23

- **Sorcerer bloodlines (CRB), part 1.** pf1data/bloodlines.js carries all ten bloodlines with
  their bonus spells (always known; they replace the old +1 free pick) and their 1/3/9/15/20 powers:
  rays, shaken touches, claws, level-d6 blasts, wings, Fleeting Glance, the Luck reroll, New Arcana
  and every passive (resistances, immunities, natural armor, Fated luck, SR, DR, flight). A member
  carries `m.bloodline` (default none — PGM has no lobby picker); the natural-armor / luck folds into
  AC and saves live in poker's host only.

## v1.20.55 — 2026-09-23

- **Bots read the room.** When no living foe can reach any hero (the party airborne, no foe that
  flies, shoots, casts, shouts, hooks, summons or hurls hellfire), a bot skips every buff, ward,
  Haste/Fervor and lockdown and spends the turn on damage. One line per room says so.

## v1.20.54 — 2026-09-23

- **Bloodline Surge is a swift action.** It lands and you keep the turn; one swift action a turn,
  shared with Quicken / Curator. Bots chain a free or swift feature (Rage, Surge, Judgement) into a
  real action the same turn.
- **No wasted stat buffs.** A casting-stat buff (Eagle's / Fox's / Owl's, single or Mass) is cast
  only when a primary caster of that stat would gain; at equal level a mass to-hit / AC / HP buff
  outranks it; the single ones aim at a caster of that stat. The theurge counts as an Int and a
  Wis caster.

## v1.20.53 — 2026-09-22

- **Self buffs speak.** A self-only buff says what it did ("+1 to hit, +3 damage, +2 AC, on yourself
  only"); the extra-strike line names Haste vs Blessing of Fervor.

## v1.20.52 — 2026-09-21

- **Caster-table audit.** Inquisitor and magus castings now follow the bard's spells-per-day table
  (they had drifted one to two over the book at every level); paladin, ranger and antipaladin levels
  14-20 follow the book. Mirror Image counts images by caster level and a miss by 5 or less pops a
  figment; bots never summon ground-bound creatures at an all-airborne field; racial spell-likes
  refill every fifth room. (The hit-side image roll lives in poker's host.)

## v1.20.51 — 2026-09-18

- **Spells known are a hard limit.** Spontaneous casters (sorcerer, oracle, bard, inquisitor) now
  know only as many spells per level as the PF1 tables allow; default known lists obey the cap.

## v1.20.50 — 2026-09-15

- **Races that matter.** Lesser Darkness no longer shrouds foes that see in the dark (undead,
  outsiders, constructs, giants, goblins, kobolds, orcs, dwarves, drow…) and the cast names who sees
  through it; Deeper Darkness still blinds them. Racial spell-like abilities once a dungeon: drow
  Darkness + Faerie Fire, tiefling Darkness, aasimar Daylight, ifrit Burning Hands. Drow are dazzled
  (−1 to hit) under a Daylight. (The hero-side racial-darkvision targeting rule and the race picker
  live in poker's host and lobby.)

## v1.20.49 — 2026-09-15

- **CRB batch 12 — offense, the last sweep.** Color Spray, Scintillating Pattern and Eyebite (HD
  ladders), Crushing Despair, Mind Fog, Ghoul Touch, Halt Undead, Resilient Sphere, Circle of Death,
  Song of Discord, Mage's Sword, Flaming Sphere, Produce Flame, Wall of Thorns, Spike Stones,
  Prismatic Wall, Mage's Disjunction, Poison, Rusting Grasp, Shatter, Telekinesis, Whirlwind, Break
  Enchantment, Animate Dead, Control Undead. The Core Rulebook spell import is complete: every CRB
  spell is on its class lists or documented as impractical in poker's ledger. (Poison's per-turn tick
  lives in poker's host turn loop; the party-run host carries the condition.)

## v1.20.48 — 2026-09-15

- **CRB batch 11 — wards.** Blur, Entropic Shield, Protection from Arrows, Wind Wall, Sanctuary,
  True Strike, Keen Edge, Bless Weapon, Resist Energy ×5, Protection from Energy ×4, Shield Other,
  Spell Turning, the four 8th-level auras, Transformation (bots never cast it), Antilife Shell.
  One energy soak now serves every damage type. (Blur, True Strike, Keen Edge, Bless Weapon,
  Sanctuary's targeting and Shield Other's share live in poker's host; the party-run host carries
  the flags, the enemy-side gates and the soak.)

## v1.20.47 — 2026-09-15

- **CRB batch 10 — clones & staples.** 43 spells riding effects the engine already had: the
  Inflict line and Mass Inflict, Magic Weapon, Greater Magic Fang, Charm Monster (+Mass), Deep
  Slumber, Suggestion, Dismissal, Greater Command, Lesser Confusion, Greater Shout, True
  Resurrection, Regenerate, Fog Cloud, Faerie Fire, the fascinate patterns, party invisibility,
  the Mass stat buffs, Eagle's/Fox's/Owl's (+2 spell DC for casters of that stat), Energy Drain,
  Chaos Hammer / Order's Wrath (the PF1 alignment table), Bane, Aid, Rage, Limited Wish. RAW
  fix: Charm Person reaches humanoids only.

## v1.20.46 — 2026-09-15

- **CRB batch 9 — cages & words.** Forcecage, Holy Word, Blasphemy, Dictum, Word of Chaos and
  Earthquake on the PF1 lists; the words judge by alignment and HD vs caster level (no save, SR
  applies), a caged foe is sealed from the fight for 1 round/level. (Forcecage's untargetable gate
  lives in poker's host; the party-run host carries the cast and the enemy-turn skip.)

## v1.20.45 — 2026-09-15

- **CRB batch 8 — tricks & save-or-suffer.** Blink, Repulsion, Insanity and Baleful Polymorph on
  the PF1 lists; melee-only foes cannot close through a Repulsion, a polymorphed foe is a harmless
  rabbit for the room, an enemy Dispel can rip Blink. Chips for the batch-5 wards and Blink. (Blink's
  miss chances live in poker's host attack math; the party-run host carries the flag and the rip.)

## v1.20.44 — 2026-09-15

- **CRB batch 7 — the summon ladder.** Summon Monster I–IX and Summon Nature's Ally I–IX on
  every list (bard I–VI, ranger I–IV), pool data from the shared bestiary; SM IV/VI/VIII gain a
  hound archon, a bralani azata and an erelim angel.

## v1.20.43 — 2026-09-15

- **CRB batch 6 — clouds & phantasms.** Acid Fog, Incendiary Cloud, Phantasmal Killer, Weird
  and Contagion on the PF1 lists; the clouds bite every round they stand, the phantasms kill
  by fright (Will to disbelieve, then Fort or die), Contagion leaves a foe diseased for the room.

## v1.20.42 — 2026-09-15

- **CRB batch 5 — condition removal & wards.** Remove Curse, Remove Fear, Spell Resistance,
  Lesser Globe / Globe of Invulnerability and Death Ward on the PF1 lists; enemy casters bestow
  curses (Will negates, −4 to hit until Remove Curse); Hold Person tests SR; bots pick the wards
  that answer the field. (The curse's −4 on saves and Remove Fear's +4 vs fear live in poker's
  host save math; the party-run host carries the to-hit penalty and the wards.)

## v1.20.41 — 2026-09-15

- **CRB batch 4 — divine staples.** Deeper Darkness (darkvision does not pierce it), Daylight
  (lifts magical darkness, blocks lesser darkness for the room), Remove Blindness/Deafness,
  Harm (the undead are healed by it), and the paladin's Remove Paralysis. Bots pick the cleanse
  that matches the affliction.

## v1.20.40 — 2026-09-15

- **CRB batch 3 — fear and the mind.** Cause Fear, Scare, Fear, Confusion and Feeblemind on
  the PF1 lists. Frightened / panicked foes flee and lose their turns (shaken with it);
  confused foes roll the book's d100 table each turn; feebleminded casters cannot cast.

## v1.20.39 — 2026-09-09

- **Semantics.** A metamagic spell is announced as shaped, never channeled — channeling belongs
  to the clerics.

## v1.20.38 — 2026-09-07

- **The metamagic calculus.** A spontaneous bot prices every affordable Intensify / Empower /
  Maximize combination by expected damage (PF1, stacking included) instead of grabbing
  Maximize by reflex.
- **Quicken, both sides.** A bot with the feat quickens a blast and acts again; a CL17+ enemy
  caster quickens a 5th-or-lower blast once per room and keeps its turn.
- The guardian style heals at 60%.

## v1.20.37 — 2026-09-07

- **Overland Flight is a spell.** It costs like any other 5th-level spell (slot / room casting)
  instead of once per dungeon, so a grounded caster re-flies with it instead of falling back
  to 3rd-level Fly every room.

## v1.20.36 — 2026-09-06

- **The knife in the dark.** An arcane caster wraps the party's sneak-attacker in Greater
  Invisibility once per rogue per room.
- **The storm caller.** A caster with a lightning staff weighs electricity blasts 1.5x.
- **The PF1 list audit.** 37 missing class entries added to the spell lists (Burning Hands,
  Displacement, Fire Shield, Greater Heroism on the arcanists; Darkness, Banishment, Storm of
  Vengeance on the cleric; Flame Strike, Stoneskin, Heal on the druid; the bard's
  Invisibility pair, Dimension Door, Freedom of Movement, and more).
- Play styles (summoner / guardian / storm) apply when the host ships characterBuilds; PGM
  runs the generic doctrine.

## v1.20.35 — 2026-09-06

- **Rays obey illusions.** Disintegrate, the ray spells and the touch spells now burst
  mirror images 1-in-(N+1) and miss unseen foes 50% (True Seeing / blindsense pierce).
- **The caster brain.** Bot casters cast True Seeing on the party's striker when foes are
  imaged or invisible, Freedom of Movement on a grappled ally, re-fly before a dispel
  duel; a divine melee caster casts Divine Power then a spirit spell before the summon
  opener, which fires once per room; every foe-dispel counts toward the per-foe cap.
- **Greater Dispel Magic** joins cleric, wizard, sorcerer and bard (PF1).

## v1.20.34 — 2026-09-04

- **Walls and zones (CRB batch 2).** Wall of Fire, Wall of Ice, Wall of Force, Web and
  Solid Fog. While one stands, melee foes can reach at most two per target each round
  (Force: one), the party cannot be flanked or sneak-attacked, and the foes that press
  through pay the wall's rider. One wall per room; bots raise one against a melee-heavy
  field after the speed race.

## v1.20.33 — 2026-09-03

- **The fatigue tiers.** Exhausted = Str/Dex -6 (-3 to hit, damage, AC and Reflex, plus
  staggered standing in for half speed); fatigued = -2 (-1 each). Ray of Exhaustion is
  Fortitude-partial; Waves of Fatigue (CRB 5th) joins wizard and sorcerer.
- **Turn-start lines.** Storm bolts and spirit strikes carry a turnStart log flag and sound
  on their own channel (poker's blind narrator folds them into the turn prompt).

## v1.20.32 — 2026-09-03

- **Blind swings.** A blinded attacker now has PF1's 50% total-concealment miss chance on
  every attack (was a flat -4); blindsense creatures (dragons, oozes) ignore it, and
  blindness wearing off is announced.
- **One sky per caster.** A lesser Call Lightning can no longer overwrite a greater storm -
  bigger stands, equal renews, greater replaces, all spoken; idle storm rounds are narrated.
- **The bestiary lands.** The synced bestiary now carries the good-alignment flags for the
  first time (poker had been shipping them to an orphan file since v3.37.139).

## v1.20.31 — 2026-09-01

- **The storms linger.** Call Lightning and Call Lightning Storm stay overhead for
  the room — a free bolt (3d6 / 5d6, Reflex half) fires at the start of each of the
  caster's turns, hunting with the caster's senses like the spirit spells.
- **True daylight.** Sunbeam and Sunburst run the PF1 undead table per target —
  1d6 per level vs undead, 1d8 per level vs light-vulnerable vampires.

## v1.20.30 — 2026-09-01

- **The ghost in the spellbook.** A saved loadout could hold another character's
  signature spells — invisible in the menu but still eating prepared slots, and the
  overflow trim then deleted legitimate spells to make room. The rebucket now drops
  every key its member cannot actually cast; one toggle heals a corrupted save.

## v1.20.29 — 2026-08-31

- **The invoker set.** Dedicated buff sounds from the media library: Divine Favor
  invokes, Divine Power surges with alacrity, Greater Invisibility ghost-walks.
- **Paladin home rules stamped.** Blessing of Fervor and Shield of Faith stay by
  explicit home rule; the speed race gets a 4-in-5 weighting for bot variety.

## v1.20.28 — 2026-08-31

- **The speed race.** Against a big or caster-heavy enemy field, bot casters now put
  party Haste / Blessing of Fervor up FIRST — before summons, wards and dispel duels.
- **The book's paladin.** Holy Sword ships (paladin 4th: +2/+2 and +2d6 holy vs evil
  foes on every hit); Bear's Endurance leaves the list (not in the book).

## v1.20.27 — 2026-08-31

- **The dark mirror.** Antipaladins get Smite Good and Detect Good — the honest-scan
  mirror of the paladin's pair, biting only good-aligned foes.
- **The Heavenly Host radiates good at last.** No monster ever carried the good flag,
  so the antipaladin's unholy weapon rider had never fired. Fixed via the synced
  bestiary; the swing and enemy builder carry the mirror flags.

## v1.20.26 — 2026-08-31

- **The martial range audit.** Magic Fang and Displacement are range touch in PF1 —
  both were locked to self; now ally-castable everywhere (the investigator's drunk
  extract stays personal).
- **Buff spells sound like buffs.** Divine Favor and Divine Power traded their attack
  sounds (mjolnir / warhammer) for buff-family sounds.

## v1.20.25 — 2026-08-30

- **Spirit doctrine.** A Spiritual Weapon or Ally that outlives its mark now favors
  the caster's current target, then foes the caster can't reach (flyers), then the
  biggest threat — and it hunts with the caster's senses: invisible or
  darkness-shrouded foes need the caster's own magical sight to acquire.

## v1.20.24 — 2026-08-30

- **The martial casters.** Paladin, antipaladin, ranger and bloodrager get their PF1
  spell lists on the PF1 four-level ladder (1st at level 4, 2nd at 7, 3rd at 10,
  4th at 13). Rangers finally cast; bloodragers get Haste and Mirror Image.
- **Spiritual Ally.** A guardian angel with a blazing longsword fights beside your
  Spiritual Weapon — and the turn loop now fires BOTH spirits every round (they
  previously only struck when cast here).
- **Stoneskin (Communal) is room-only** per PF1 (the communal cast divides the
  duration); solo Stoneskin still lasts the dungeon.
- **The extracts fire a hypo-stim** (Toby's Tarkov asset — Josh's idea).

## v1.20.23 — 2026-08-30

- **The luck channel.** Divine Favor scales +1 per 3 caster levels (max +3) and shares
  one luck channel with Divine Power (max +6) — same-type bonuses never stack (PF1),
  so the bigger stands and the refusal is spoken. Divine Power keeps its temp HP and
  extra full-attack swing regardless.

## v1.20.22 — 2026-08-29

- **Five buffs surface in the readouts.** Divine Power, Righteous Might, Enlarge Person,
  Greater Heroism and Bloodline Surge had no chip entry and were silently invisible.
- **Divine Power goes full PF1.** +1 luck per 3 caster levels (max +6) to hit and damage,
  temp HP equal to caster level, and an extra full-attack swing that yields to Haste.
  Greater Magic Weapon is a 4th-level prayer on the divine lists now, per the book.
- **Enemy Dispel v2.** A Greater Dispel now truly reverses numeric dungeon-long buffs
  (Magic Vestment, GMW, Heroism, False Life, Bless...) — and a dispelled buff can be
  re-cast the same room instead of claiming it's still up.
- **Sound round 2.** Righteous Might, See Invisibility, Divine Favor, Shield of Faith and
  Protection from Evil each get their own sonic identity.

## v1.20.21 — 2026-08-28

- **Cleric companions discover Air Walk.** The divine answer to flying enemies was in their
  kit but never in their prepared list — promoted, so they cast it now.
- **Sharper sound design.** Divine Power, the channel's undead-searing burst, and the
  investigator's extracts each get their own distinct sound instead of sharing tags.

## v1.20.20 — 2026-08-28

- **Parity of arms.** Your wizards, sorcerers and bards finally get Mirror Image — the same
  decoys enemy casters have always used. In return, enemy priests now channel healing over
  their wounded flocks, and capable enemy casters cast Dispel Magic at your shiniest hero —
  stripping haste, images, flight, stoneskin and wards, exactly as you do to them.

## v1.20.19 — 2026-08-28

- **The bard casts from the bard's own table.** A progression audit found bards using the
  sorcerer's nine-level spell-slot table — far too many slots, far too early. They now follow
  the Core Rulebook bard table exactly: 6th-level spells at 16, as written.

## v1.20.18 — 2026-08-26

- **Every caster gets what the book gives them.** A coverage audit against the Pathfinder
  class lists delivered ten owed spells: inquisitors gain Silence and Command, oracles gain
  Obscuring Mist, wizards and sorcerers gain Heroism and Irresistible Dance, druids gain True
  Seeing, Freedom of Movement and Mass Cure Moderate, and bards gain Hold Person and Mass
  Cure Moderate — all at their book levels.

## v1.20.17 — 2026-08-26

- **Five more Core Rulebook spells** — the first batch on the road to full CRB parity:
  Silence (mute an enemy caster and it falls back on its weapons), Bestow Curse (−4 on all
  its attacks), Command ("Fall!" — prone and a lost turn), Ray of Exhaustion, and Obscuring
  Mist (a blinding fog over the enemy line).

## v1.20.16 — 2026-08-26

- **The investigator follows the book.** Studied Combat now grants half your level to hit and
  damage against the studied foe (much sharper than before), and from level 4 every hit on the
  mark carries Studied Strike dice — the rogue half of the class. Companions study on their
  own, and the kit sheds the fighter feats it never should have had.

## v1.20.15 — 2026-08-26

- **Channels wait for real wounds.** A cleric companion no longer burns channels topping off
  a nearly-full party — healing now waits for someone under three-quarters health or a real
  party-wide dent (proactive topping under heavy fire still happens).
- **The investigator is a real class.** Studied Combat (a swift-action mark for bonus hit and
  damage) plus six alchemical extracts — healing, shield, see invisibility, heroism,
  displacement and stoneskin brews on the alchemist's spell track.

## v1.20.14 — 2026-08-25

- **Death effects teach their rule.** Casting Destruction or another death effect at an
  undead or construct now refuses up front and keeps your spell slot, explaining why.
- **One Stoneskin ward.** Stoneskin and Stoneskin (Communal) no longer double-cast on the
  same target — the protection never stacked, so the second slot was pure waste.
- **Steadier archers.** A ranged companion no longer flips Fight Defensively on and off
  every round — the stance only rises when they're genuinely badly hurt.
- **Enemy casters cast Haste.** A capable enemy caster with a crew now speeds its whole
  side up once a fight — faster, more dangerous, exactly as it should be.

## v1.20.13 — 2026-08-24

- **Time Stop.** The 9th-level capstone: the cast costs no action and grants 1d4+1 free
  castings this turn — buffs, healing, summons. Aiming at a foe crashes time back.
- **Wish and Miracle.** The magic reads your need: raises every fallen ally, or mends a
  battered party, or unmakes a chosen foe unless it saves.
- **Summon Monster and Summon Nature's Ally (IV/VI/VIII).** Call the bestiary's own beasts —
  dire apes, boars, blood caimans, lionesses, dire bears, winter wolves — to your side.
- **Four new druid forms.** Lion, Dire Ape, Dire Boar and Crocodile join Tiger, Bear and Hawk.

## v1.20.12 — 2026-08-24

- **Twenty-one new high-level spells** from the Pathfinder Core Rulebook and Ultimate Magic,
  with the book's numbers kept: Power Word Blind/Stun/Kill (no save, HP-capped), Maze, Hold
  Monster and both Mass Holds, Mind Blank, Foresight, Flesh to Stone, Undeath to Death,
  Destruction, Chains of Light, the whole Mass Cure line, Firebrand, Plague Storm, Sunbeam,
  Irresistible Dance, and the druid's 8th-level Finger of Death.

## v1.20.11 — 2026-08-24

- **Enemies stay in your league.** No spawn — elite and boss advancement included — ever
  exceeds your best hero's level plus two. Deeper rooms bring more enemies, not gods.
- **Long blessings last the delve.** Ten-minute-per-level-and-longer buffs — Stoneskin,
  Heroism, Barkskin, Air Walk, See Invisibility, fire wards, Greater Magic Weapon and kin —
  now persist for the whole dungeon once cast. (This also fixes Magic Vestment's +3 armor,
  which was being announced but never actually applied.)
- **Dimension Door is a rescue line.** It tears a grappled ally straight out of the hold,
  and Teleport shelters its passenger for two full rounds. Companions now use it to free
  pinned allies. Blinked allies also properly return to the fight on their caster's turn.
- **Grappled shooters fight smart.** A bow-user caught in a grapple draws a boot dagger and
  fights the grappler in close instead of firing from inside the scrum.

## v1.20.10 — 2026-08-24

- **True Seeing works on any ally.** It's a touch-range spell, so you can now cast it on
  yourself or on the fighter who actually needs to see through mirror images and invisibility.
  Wizards and sorcerers also finally get it on their lists (it had been missing entirely).
- **Casters cast, rogues stab.** Enemy shamans and other spellcasters no longer grapple or
  bull rush, and sneak-attacking rogues stick to their knives — only actual beasts like
  spiders and centipedes keep their grabs.

## v1.20.9 — 2026-08-24

- **Enemy casters cast at their own power.** A minor enemy spellcaster no longer throws
  archmage-grade artillery just because the dungeon is deep — its spells now scale with the
  creature itself. No more maximized chain lightning from a deckhand against a level-two party.
- **Righteous Might makes you hard to tackle.** Growing to Large size now raises your combat
  maneuver defense — grapples, trips and bull rushes find you anchored like the giant you are.

## v1.20.8 — 2026-08-24

- **Invisible heroes keep their cover.** The automatic Haste bonus strike no longer fires while
  you're hidden under normal Invisibility — no more blowing the spell without your say-so.
- **Archers shoot, they don't wrestle.** A bow- or gun-wielding companion never picks a melee
  maneuver like trip or bull rush anymore.
- **Magic Vestment lasts the dungeon.** It's an hour-per-level blessing like Mage Armor, and now
  behaves like one — castable at the door, lasting the whole run.

## v1.20.7 — 2026-08-23

- **Spiritual Weapon fights longer.** It now lasts one round per caster level, as the spell is
  written — it had been quietly running at half that.
- **The Tactician drills once.** A cavalier's teamwork-feat share happens exactly once per room;
  no more repeated drilling announcements wasting turns.
- **True Seeing for divine casters.** Clerics can prepare it and oracles can learn it at 5th
  level — the clean answer to enemy Mirror Image, Displacement, and invisibility.

## v1.20.6 — 2026-08-20

- **The Boali cursed crew joins the bestiary.** Six undead pirates imported straight from
  Toby's own Skull & Shackles campaign: a scythe-swinging reaper, a raging sworn soldier, a
  storm-calling sorcerer, and the cursed ship's crew from able seaman to swashbuckling captain.
  They sail with the other restless dead — expect themed drowned-crew rooms.

## v1.20.5 — 2026-08-20

- **The druid sounds like a druid.** Tiger form roars, bear form growls — the goat-bleat
  placeholder is gone from wild shape, both when you shift and when you strike.
- **Hawks fight with talons.** Hawk form now has real talon attacks (two strikes) and can melee
  airborne enemies — no more impossibly winding a crossbow mid-flight.
- **Summons obey the sky.** A summoned creature that can't fly no longer melees flying enemies;
  it tells you the survivors are airborne and out of reach, same as everyone else.
- **Polearms reach.** The glaive and longspear can strike low-flying enemies, like the fauchard
  always could.

## v1.20.4 — 2026-08-16

- **Vampires are properly undead.** One bestiary vampire was missing its undead typing (making
  it inconsistently charm-able); all thirteen now match. And when a mind-affecting spell fails,
  the refusal names the real reason — "it is UNDEAD, the mind behind those eyes is dead" —
  instead of a one-size line that could teach the wrong monster category by ear.

## v1.20.3 — 2026-08-13

- **Oracles are truly spontaneous.** Hold Person — and every leveled prayer on an oracle's
  list — now casts from spell slots, as often as slots remain, instead of a once-per-room
  ration accidentally inherited from the cleric's prepared-style list.
- **Teleport-delivered heroes keep their promise.** When a caster Dimension-Doors a melee ally
  at a flying enemy, their next strike now always works with their real weapon — and the
  announcement names the airborne target they were sent to reach.

## v1.20.2 — 2026-08-12

- **Trick shots aim smarter.** A low-level shooter's aimed shot (Bullseye, Rapid Shot) now picks
  its target the same way a plain attack does — prioritizing flying enemies nobody else can
  reach — instead of always shooting the weakest thing on the field.

## v1.20.1 — 2026-08-08

**Follow-up to the brain transplant.** Three sharpenings from poker's latest playtests:

- **Hired shooters really do empty the magazine now.** The v1.20.0 volley fix quietly missed
  helpers you recruit (a bookkeeping gap); every shooter of level 6 or higher now full-attacks.
- **Casters stop playing taxi.** A caster would spend round after round teleporting melee allies
  up at a flying enemy. Now each ally gets one lift per room — then the caster goes back to
  casting.
- **Ranged helpers hunt the airborne.** If something is flying, your bow- and gun-wielding
  companions make it their priority — they're the only ones who can reach it.

## v1.20.0 — 2026-08-06

**Your party got smarter.** PGM's helpers and foes run the same combat brains as the poker
dungeon, and this release brings over everything poker learned in the last two weeks of
playtesting:

- **Casters save themselves.** A helper caster near death now heals themselves, shields
  themselves, or falls back on total defense — no more standing in a monster's face casting
  cantrips until they die.
- **Shooters fire full volleys.** Gun and bow helpers were quietly firing one aimed shot a
  round; now they empty the magazine like a real full attack. Expect roughly triple the damage
  from your ranged companions.
- **No more stubborn spell-spam.** Enemy and ally casters both stop re-casting save-or-lose
  spells on targets that have already proven they shrug them off, and they find something
  useful to do instead — healing a friend, raising a defense, or switching tactics.
- **Paladins trust their senses.** One Detect Evil sweep answers the question for the whole
  room; only fresh reinforcements earn another look.
- **Cavalier fixes.** Glorious Challenge follows the mark-then-kill-it-yourself loop, the
  Tactician drill is a move action, and Blaze of Glory is a swift — your turn stays yours.
- **Damage tags.** Hits on a challenged or studied foe now say so right in the line, like
  sneak-attack damage always has.
- Plus the newest bestiary and combat sound effects from poker.

## v1.19.0 — 2026-07-28

**PGM now plays like the poker dungeon.** The four spoken menus poker's blind players live by
are real here, plus the brand-new numpad manager — all backed by the same engine code poker runs:

- **K — Prepare spells.** Press a level number, then a number toggles a spell (Tab browses one
  at a time, Enter toggles). Your prepared and known lists now SAVE per character and class.
- **V — Domains.** Clerics pick two, inquisitors one; numbers toggle, changes land next room.
- **G — Metamagic.** Spontaneous casters toggle Intensify/Empower/Maximize/Quicken; prepared
  casters get the honest answer — theirs is baked into their spell lists.
- **X — Class progression.** "What does my next level give me?" — feats, spells, slots, HP,
  saves, spoken for your next nine levels.
- **N — The numpad manager** (same-day port of Josh's design from poker): Tab through your nine
  numpad keys hearing what each does; press a key's number and choose what lives on it — any
  action, or Nothing to disable the key. Layouts save per class; untouched keys auto-fill.
- **Run codenames.** Every run announces a two-word name ("this run is nimble-otter") and every
  log line is recorded under it — so when you report a run, we can read exactly what happened.

Also: retreat/initiative/attack flows unchanged — these menus browse any time without costing
your turn, exactly like poker.

---

## v1.18.0 — 2026-07-28

**Teamwork feats, enemy crits, and the smarter tactics brain — the big poker parity sync.**
Everything the poker dungeon learned in the last week now runs here too:

- **TEAMWORK FEATS** — eight of them: Outflank, Precise Strike, Lookout, Shake It Off, Broken
  Wing Gambit, Coordinated Maneuvers, Shielded Caster, and Allied Spellcaster. The Pathfinder
  pairing rule applies: a teamwork feat only works while another living ally has it too —
  except inquisitors, whose Solo Tactics lets theirs work alone.
- **TACTICIAN** — a cavalier drills the party and SHARES one of his teamwork feats with every
  ally for the rest of the room. Cavalier companions open fights with it on their own.
- **Lord Gweyir fights by the book** — Order of the Flame doctrine: build glorious-challenge
  kill streaks on lesser foes, then turn the stacked fury on the hardest target (he even eases
  off Power Attack when his streak is hot, to land the hit that matters).
- **Enemies can CRIT now** — a natural 20 followed by a confirmation roll, just like yours.
  Elemental bodies remain immune. Keep your healer close.
- **Foes and allies both learned to quit wasting turns** — a monster whose hold keeps getting
  resisted moves on; your casters stop burning dispels and hold spells on foes that have
  proven immune.
- **Detect Evil stopped lying** — only actual evil detects as evil.
- **New spells from the poker batch** — Freedom of Movement, See Invisibility, and the rest of
  the Core Rulebook / Ultimate Magic additions, plus the magus spellbook and theurge kit fixes.
- **Found upstream while testing this sync:** a shared Shake It Off displayed as active but paid
  +0 on saves. Fixed in poker v3.37.94 and synced here — the share now pays real save bonuses.

Verified end to end: all 500 harness abilities resolve, and 8 of 8 simulated fights finish clean.

---

## v1.17.0 — 2026-07-16

**The Quiet Room.** Until now, a room full of hidden enemies always warned you that "something
lurks here." No more. If **every** foe is stealthed and **nobody** in the party perceives a thing,
the GM simply tells you the room seems empty — and you have a choice to make:

- **Search the room** — one deliberate sweep (easier than a passive glance). Spot the hiders and
  the ambush springs as a real fight, on your terms. Find nothing and you still turn up the
  treasure the room was hiding — pocket it and move on.
- **Make camp** — rest as usual. Risky, if you guessed wrong about "empty."
- **Press on** — open the next door. But anything you never found **follows you**: the next
  room's fight may include the stalker from the last one, right alongside the new foes.

Rooms where you spot *some* of the enemies still give the old "something lurks — be ready"
warning. Blind players hear the quiet-room prompt and the Search option like every other action.

**Also: your summons no longer appear in the enemy target list.** Same bug Josh found in
poker-dungeon (fixed there in v3.37.64) — PGM had the identical hole, now closed: a summoned
ally can't be accidentally targeted as if it were a foe.

---

## v1.16.2 — 2026-07-16

**Hotfix: the new battle board broke the combat layout.** In v1.16.0 the action bar, combat log and
choices were pushed into the right column and the loot panel fell off the screen — the fight was
effectively unplayable. The board now sits properly in the middle column with the action bar and log
beneath it and the loot panel back on the right. Re-tested by actually fighting through rooms:
clicking an enemy attacks it, the bar works, the log colors work.

(Two things from the broken screenshot that were **not** bugs: a "quiet" room with a warning that
something lurks is the **stealth** mechanic — Hold your action and the ambusher reveals itself; and
the numbered choice buttons are deliberately invisible to sighted players — the action bar is the
sighted surface, the numbered list is the screen-reader one.)

---

## v1.16.1 — 2026-07-16

**Enemy archers and gunners actually behave like archers now.** A missing one-line copy meant
no foe ever counted as "ranged" in live play: their shots were silent on a miss, the narrator
said "hits" instead of "shoots," archers happily grappled people, and a grounded gunner
couldn't even aim at a flying hero. All fixed — they sound off on every shot, shoot at flyers,
and keep their distance. (Found by Josh on the poker side: "never heard a gunshot the entire
battle.")

## v1.16.0 — 2026-07-16

**The battle screen is now poker-dungeon's board.**

The combat UI is a straight transplant of poker's dungeon stage:

- A **dungeon-map backdrop** under a dark scrim frames the whole fight.
- **Enemy cards** across the top — round portraits, red HP bars, an ember glow on whoever's acting.
  Slain foes **collapse into little grayscale corpse chips**, and a crowded room automatically
  shrinks the cards so everything fits.
- **Hero cards** beneath — your character art fills the whole card, with the buff icons top-left
  (green rings), debuff icons top-right (red rings, poker's condition art), a green HP bar and blue
  XP bar, the "HP · Lv" line, and the 🛡 armor-class badge. Your card glows gold on your turn; the
  dying pulse red; the dead shrink to slim chips.
- Cards **slide** into their new initiative order instead of snapping, exactly like poker.

Same play underneath — clicking a foe still targets it, and blind play is completely unchanged.

---

## v1.15.2 — 2026-07-16

**Fly can be cast on allies now — for real.** The earlier fix made Fly a touch spell, but a
baked copy inside each caster kit still said "self only," so wizards, sorcerers and magi could
never actually share their wings — and the AI never flew a teammate up after airborne enemies.
The kit copies are now normalized at load, with a test so a data regen can't bring the bug back.
(Found by Josh on the poker side, playing Draymus.)

---

## v1.15.1 — 2026-07-15

The buff chips now wear **poker-dungeon's painted icons**: Rage, Power Attack, Deadly Aim, Bless,
Inspire Courage, Prayer, Divine Favor, Heroism, Mage Armor, Shield, Shield of Faith, Stoneskin,
Haste, Smite, Invisibility, Fly, and the rest of poker's art set — on hero and enemy cards alike.
Buffs without a matching painting keep their emoji.

---

## v1.15.0 — 2026-07-15

**A big feedback batch from live play.**

- **Blind speech is far terser.** Combat flavor compresses hard: *"Farrus Richton flies into a
  RAGE!"* is spoken as **"Farrus: rage."** — same for casts, blessings, smites, taunts and channels.
  The screen keeps the full flavor; the voice stops wasting your time. Also: **BAB** is now spoken as
  the word "bab" and **HP** as "H-P".
- **Enemy forces scale with your party.** Two heroes meet a small force; a table of eight meets a
  proper one — the encounter builder now sizes the *number* of foes to the party, never just their
  strength, and pads small showings with same-gang fodder.
- **Wards are icons now.** No more "warded: shieldoffaith" text — enemy pre-cast wards show as buff
  chips (🛡️ Shield of Faith, 🔷 Mage Armor…), and blessed enemies get an ✨ Enchanted chip. Heroes
  and monsters alike.
- **The combat log is color-coded, subtly.** Damage and failed saves in red, saves made *exactly* in
  yellow, successful saves in green, healing in blue, deaths in strong red.
- **Farrus roars properly again** — his taunt uses the barbarian predator yell like everyone else.
- **No more phantom spells.** Spells above your level no longer appear as buttons — a level-2
  sorcerer won't see Overland Flight just to be told "needs level 10." The Spellbook keeps its locks.

---

## v1.14.0 — 2026-07-15

**The narrator talks faster — short names for everyone.**

Every companion and monster now has a **spoken nickname**, so the voice stops spending your time on
full titles: it says **"Duristan"** instead of "Duristan Silvio", **"Farrus"** instead of "Farrus
Richton", **"Gweyir"** instead of "Lord Gweyir", **"Champion A"** instead of "Skeletal Champion A",
**"Harvester"** instead of "Gearsman 6.0 Thought Harvester". Both the screen-reader voice and the
GM's ElevenLabs voice use them; the **screen still shows full names**. Names that are already snappy
— or that would blur together when shortened (Hill Giant vs Stone Giant) — stay as they are. Your
own character's name is spoken exactly as you typed it.

---

## v1.13.3 — 2026-07-15

Blind-mode polish: turning blind mode on used to mention the **question-mark help key twice** — once
right away, and again in the welcome that follows. Now it's just *"Blind mode on,"* then a single
welcome ending in the help hint.

---

## v1.13.2 — 2026-07-15

Polish: the landing page no longer says the game's name twice — the **banner art carries the title**
on its own, and the header's text title now appears only on the other screens. (Screen readers still
get the page heading everywhere.)

---

## v1.13.1 — 2026-07-15

A small touch: a **slain hero now cries out** instead of dying in silence — the death sound is picked
at random from a small pool, so it's not the same note every time.

---

## v1.13.0 — 2026-07-15

**The last two Cavalier orders — and all six are now playable.**

**Order of the Cockatrice — the lone glory-hog.** Deadliest with no one in your way:
- **Challenge** — bonus damage against your challenged foe **while you fight it alone**.
- **Braggart** (L2) — a swaggering display that leaves **every foe in the room shaken**, and your blows
  land **+2 against shaken foes**.
- **Steal Glory** (L8) — whenever an **ally lands a critical hit**, you dart in for a **free strike**.
- **Rally** (L15) — the blow that would drop you leaves you at **1 HP** instead, once per fight.

**Order of the Shield — the protector of the weak.** Punish those who harm the helpless:
- **Challenge** — **+to-hit** against a challenged foe **once it has struck an ally**.
- **Resolute** (L2) — passive **damage reduction** that grows as you level.
- **Stem the Tide** (L8) — when a foe strikes an ally, you **interrupt with a free strike** of your own.
- **Protect the Meek** (L15) — throw a strong protective ward over a comrade.

With Flame, Lion, Dragon, and Star, that's **all six cavalier orders live**. (Order of the Sword waits
on mounted combat.)

---

## v1.12.0 — 2026-07-15

**Order of the Star — the faithful.**

The fourth playable Cavalier order (after Flame, Lion, and Dragon). Where the Lion guards and the
Dragon leads, the Star **endures and blesses**:

- **Challenge** — a steady bonus to **all your saving throws** while you hold a challenge (+1, more
  as you level). Hard to shake, hard to charm, hard to burn.
- **Calling** (level 2) — a whispered prayer steels you: **+your level (up to +5) to your attacks and
  all your saves** for the fight, twice per room.
- **For the Faith** (level 8) — a battle-cry: the **whole party** fights in your light, gaining your
  **Charisma to hit**.
- **Retribution** (level 15) — call down **holy answering fire**: any foe that strikes you or an ally
  is seared in return, for the rest of the fight.

Pick it on the Leveling screen. Two orders remain — **Cockatrice** and **Shield**.

---

## v1.11.0 — 2026-07-15

**Order of the Dragon — the tactician.**

The second of the new Cavalier orders is live. Where the Lion guards, the Dragon **leads** — a Dragon
cavalier makes the whole party fight better:

- **Challenge** — your **allies** gain a to-hit bonus (+1, and more as you level) against the foe
  **you** have challenged. Point at the threat and the party piles on.
- **Aid Allies** (level 2) — bark an opening to a comrade: **+3 to hit and AC** for the room (more at
  higher levels), for up to three allies.
- **Strategy** (level 8) — call a battle plan: the **whole party** gets +1 to hit and +2 AC.
- **Act as One** (level 15) — the party moves and strikes **as one**: a party-wide haste surge (an
  extra attack each turn) for the rest of the fight.

Pick it on the Leveling screen. **Cockatrice, Shield, and Star** are still to come.

---

## v1.10.0 — 2026-07-15

**Rest and make camp.**

Cleared a room but the party's battered? You can now **make camp** before opening the next door.
A night's sleep heals everyone, and if you've a **healer** along — cleric, druid, paladin, bard,
and the like — they pour out the day's remaining healing over the wounded and the party wakes
**fully restored**. Your spell prayers renew by morning.

The catch: a fire in the dark **draws notice**. The next room comes **one step deadlier (+1 CR)**.
So it's a real choice — patch up and face a harder fight, or press on while you still have surprise.
You can camp **once** per cleared room. Fully playable by ear: Rest is on the action bar, in the
numbered choice list, and in the Escape menu.

---

## v1.9.0 — 2026-07-15

**Buff icons on the cards.**

Every buff and stance you have running now shows as its own little chip on your card — **Rage,
Power Attack, Bless, Haste, Shield, Prayer, Divine Favor**, your **cavalier order** buffs, and more.
A quick glance tells you everything that's active, and hovering a chip explains what it does. A
toggled-off stance (like Deadly Aim) correctly disappears.

For blind players, the **B** key now reads the full named list ("Rage, Power Attack, Bless…")
instead of a single vague "blessed."

---

## v1.8.1 — 2026-07-15

Small fix on top of the new look: the banner and social card now serve with the correct image
type, so link previews render reliably when you share a PGM link.

---

## v1.8.0 — 2026-07-15

**A new look — and PGM's banner art.**

PGM now greets you with its **key art**: a party of adventurers stepping toward a glowing crimson
doorway. It's the **hero image on the landing page**, and it's also the **link-preview card** — share
a PGM link and that banner is what shows up.

The whole theme has shifted to match it. The old darkwood look is now **"emberwood"**: the same warm
wood and polished brass, but plunged into the banner's firelit dark, with **blood-crimson and
ember-orange** glowing through. The main buttons now glow like that doorway, and a faint ember light
sits behind the header. Nothing about how the game plays or reads aloud changed — it's purely a
warmer, more dramatic coat of paint.

---

## v1.7.0 — 2026-07-15

**Order of the Lion — the first of the new Cavalier orders.**

Pick a **Cavalier**, choose the **Order of the Lion** on the Leveling screen, and you become the
party's guardian. Its full order is live:

- **Challenge** — while you hold an active challenge, you gain a **dodge bonus** to your armor
  class (+1, and another every four levels).
- **Lion's Call** (level 2) — a rallying roar: the **whole party** shrugs off fear and fights
  with **+1 to hit and +2 to all saves** for the rest of the fight (twice per room).
- **For the King!** (level 8) — a battle-cry that lends the party your conviction: **+Charisma to
  hit and damage** for everyone, for the room (once per room).
- **Shield the Liege** (level 15) — throw your guard over a comrade for **+4 AC** (and +2
  deflection); and while you stand, a steadfast **aura gives every ally +2 AC**.

**Order of the Flame** remains fully playable. The other orders — Cockatrice, Dragon, Shield, and
Star — are coming one at a time, each with its complete set of abilities.

---

## v1.6.0 — 2026-07-15

**A Leveling screen — and Cavaliers now choose their Order.**

Some classes make a choice that defines them, and now there's a place to make it. Create a
**Cavalier** and you'll be prompted to choose your **Order** before you set out — **Order of the
Flame** is live, and a cavalier who takes it gets the full order: Glorious Challenge, Blaze of
Glory, and its passives, right on the action bar.

The Leveling screen works like the shop: **you can take your time.** While it's open your turns
pass automatically, and if the rest of the party opens the next door, they press on without you —
you catch up when you're done. The battle goes **quiet and muffled** while you're choosing (more
so than in the shop) so your screen reader can read the options clearly. It's fully key-driven for
blind players: **Escape** opens the leveling menu with each option numbered and described aloud.

Lord Gweyir, the recruitable Order-of-the-Flame companion, is unchanged.

*(Five more Orders — Cockatrice, Dragon, Lion, Shield, Star — are designed and coming; each turns
on once its full set of abilities is built, so you'll never pick an order that doesn't work yet.
Order of the Sword waits for mounted combat.)*

---

## v1.5.0 — 2026-07-14

**The Cavalier (and the Gunslinger) are playable now.** Both classes were fully built but just
weren't listed on the character-creation screen. Pick one and go.

Fixing that turned up a real bug and fixed it too: a Cavalier's **Challenge** — and any class
feature that gets added when you actually enter the fight — wasn't showing up on your action bar.
It does now; what you see is what you can actually use.

**Order of the Flame** belongs to **Lord Gweyir**, who's still recruitable as a companion — so you
can adventure *with* a flame cavalier. A cavalier you make yourself gets the base Challenge oath.
(Toby: if you want your own cavalier to *be* Order of the Flame, that's a quick change — say the
word.)

---

## v1.4.0 — 2026-07-14

**Quieter, clearer, and a few fixes.**

- **Your character wears its own name.** If you name your fighter "Lien," the board says Lien — not
  your account name. There's a proper character-name field when you build a character now.
- **Blind mode stops repeating itself.** It no longer reads out every enemy's health percentage on
  *every* one of your turns — it reads the lineup once, and again only when it actually changes (a
  foe drops, a new one shows up). Otherwise it just says "Your turn." Press **F** any time to hear
  the foes again. It also stopped narrating a couple of things it never should have (a developer
  bookkeeping line, and a stray "you have N skill points" that leaked into combat).
- **Toggles just make a sound.** Turning on Power Attack, Deadly Aim, or a stance plays a quick blip
  to tell you it's active, instead of a spoken line.
- **The main page doesn't lecture you.** It says one short line and points you at **?**. Pressing
  **?** now walks you through the help one piece at a time, instead of dumping it all at once.
- **Skeletal champions can be disarmed.** They swing a real battleaxe or longsword, so now you can
  knock it out of their bony hands.

*(Still coming: buff icons on the character cards, and a Rest system — heal and recover spells
between rooms at the cost of a tougher next room.)*

---

## v1.3.1 — 2026-07-14

**The GM has a voice again in blind mode.** When v1.3.0 brought the dungeon's controls over, it
accidentally muted the ElevenLabs voices in blind mode — everything came through the plain
screen-reader voice. Fixed. Now the three voices share one queue and take turns, so nothing talks
over anything:

- **The GM** (the Ultron voice) reads the room descriptions and the big moments.
- **Your companions** speak their quips in their own voices.
- **The blow-by-blow of combat** — hits, misses, whose turn — stays on the fast screen-reader
  voice, so it never lags behind the fight.

---

## v1.3.0 — 2026-07-14

**The dungeon controls are the real thing now — not an imitation of them.**

Josh, this one's for you. Playing a delve felt wrong because the keys and the spoken play-by-play
were *different* from the poker dungeon you know — A did the wrong thing, your options only read
out once and wouldn't repeat, and every action came with visual clutter ("a bunch of sparkles,
then the spell"). The reason was simple and it was our fault: PGM had its *own* hand-built blind
mode that only tried to copy the dungeon. It was never going to match.

So we stopped copying it and **brought the dungeon's actual controls over, whole.** The keyboard
and the narration in a PGM delve are now literally the poker dungeon's — the same code, so they
behave the same, down to the letter:

- **1** attacks, **2 and up** are your abilities, and casters get the **Spellbook** — pick a
  level, then a number to cast, exactly as you're used to.
- **E** inspects the enemies, **F** re-reads the foe list, **L** is your life, **H** the party's
  health, **M** your gold, **B** buffs, **D** debuffs, **C** cycles your cantrip, **0** opens the
  next door, **Escape** is the session menu.
- **A** still repeats the last thing said and **S** still stops the talking — the same global keys
  as everywhere else.
- The narration is the dungeon's: the three-tone chime when your turn comes up, "Your turn,"
  then the enemies deadliest-first, the clean hit-and-miss lines with the symbols stripped out,
  and "Room clear — open the next door, or bail with your gold."

If a key or a line sounds different from the dungeon now, that's a bug — tell us, because it's
meant to be identical.

*(One thing stays a PGM choice on purpose: enemy health reads as a percentage in quarters, not an
exact number.)*

**Still on the list:** the part *before* the delve — making your character, the lobby, the pub —
is still PGM's own, and we know you get lost there too. That's next.

---

## v1.2.1 — 2026-07-14

**The named weapons are priced from the books now, not from my guesswork.**

Yesterday's prices were partly invented — I'd bolted a "lethality premium" onto the Pathfinder
enchantment curve to stop a sniper rifle costing less than a dagger. That's gone. Every named
weapon is now priced the way Pathfinder actually prices weapons:

> the real cost of the weapon it's built from, plus masterwork, plus its enchantment

The base costs come straight from the Pathfinder rulebook data (the same tables Foundry uses).
That fixes the guns by itself, without any fudging: a rifle costs 5,000gp in the rules and a
scimitar costs 15gp, so the Longue Carabine was never going to be a bargain once the real numbers
were in.

It also caught a rules mistake I'd made. In Pathfinder a weapon has to be **+1 before it can hold
any special ability at all**, and the abilities stack on top of that. I'd been flooring it, which
meant **keen, holy and flaming were effectively costing nothing** — a keen blade priced the same
as a plain one. Fixed.

What that means at the stall:

- A plain named weapon (Fauchard, Force Pike, Kagero Sansetsukon) — about **2,300g**, the same as
  a generic +1 longsword.
- A keen or elemental one (Lammas Aeternum, Raison d'Acier, Stormcaller) — about **8,300g**.
- The guns carry their real price: **Longue Carabine and the DVL-10 at 7,300g**, the Chainsaw at
  11,000g.
- The monsters: **Ton Bokiri 32,314g**, **Rovadra 37,300g**, and **Redeemer at 50,350g** — the
  end-of-campaign prize it always should have been.

---

## v1.2.0 — 2026-07-14

**The merchant got interesting, and there are named weapons in the world now.**

**Signature weapons.** The 28 named weapons from the poker dungeon — Redeemer, Ton Bokiri, the
Longue Carabine, Voidshard, HAMMERTIME and the rest — exist in PGM. In poker they belong to
specific characters and you can never pick one up. Here they're **loot**.

- Their magic is **built into the weapon**, not bought. Redeemer burns and sears the wicked even
  at +0; Ton Bokiri is keen, unholy, and reaches far enough to pull things out of the air.
  Enchanting one with a +1, +2 and so on stacks *on top* of what it already is.
- **Find them in the deep.** Nothing above the third room down. Below that, the chance climbs the
  further you go — the reward for pressing on rather than for clearing one more room.
- **Or buy one**, if the party purse can stand it (see below).

**A real shop.** The merchant always has the boring, necessary things: cure potions, alchemist's
fire and acid, spell components, plain and masterwork steel, and +1/+2 gear. On top of that he
lays out **three rare pieces on the good cloth — and they change every ten minutes.** There's a
countdown on the stall. If you can't afford the thing you want, you can come back, but it won't
be there.

The shopfront itself is new: search it, filter it by kind, and every item tells you what it does
and whether you can actually afford it.

**You can hear the fight while you shop.** You only stepped aside — the dungeon didn't stop for
you, and your turns are still passing. Now you *hear* that: the combat carries on, muffled,
through the wall. (It's the same effect the poker table uses to hear the dungeon below.)

**For blind players**, the shop is fully playable without touching the screen: press **Escape**
for the shop's own menu — buy any of the three rare pieces by number, have the rest of the stock
read out, ask how long until the stall changes, check the purse, or leave. Weapon stats are read
out in words ("two d ten, crit twenty, times four") rather than as symbols.

**A note on pricing.** Poker gives these weapons away free to the characters who own them, so it
never had to price them. Putting them in a shop exposed that: priced by enchantment alone, the
Longue Carabine — a 2d10 sniper rifle with no magic on it at all — came out at 315 gold, making
it the cheapest *and* the deadliest thing on the shelf. Raw lethality now costs. The humblest
named weapon runs about 3,800 gold; Redeemer and Rovadra are end-of-campaign prizes at nearly
40,000.

---

## v1.1.1 — 2026-07-14

**Black Tentacles stopped following you around.** A grasping-tentacle field is supposed to fill
*the room you cast it in*. Because of a bug it was never cleared when you took the next door, so
once anyone cast it, the tentacles kept grabbing for the rest of the delve — in every room after.
The field now dies with its room, the same as every other room-long effect.

Also: the new seeing/invisibility spells now have a **test suite** behind them, so the fiddly part
— See Invisibility letting you hit an invisible foe while *still* being fooled by a mirror image,
and only True Seeing piercing both — can't quietly break in a future change.

---

## v1.1.0 — 2026-07-14

**Going invisible finally means something.** It turns out PGM had never really implemented the
unseen: you could turn invisible and enemies would still walk right up and hit you, and they
could vanish and you'd still target them without trouble. That whole layer was missing. It's in
now, and it cuts both ways.

- **Vanish and they lose you.** An invisible hero can't be targeted at all — unless a foe can
  genuinely see the unseen.
- **The Erinyes can.** Those fallen-angel archers have TRUE SEEING. They'll pick you out of the
  air while you're invisible, and their arrows find the real you straight through Mirror Image
  and Displacement. Hiding is not a plan against them.
- **Invisible enemies now actually hide.** You can't target a foe that's gone unseen unless
  somebody in the party can pierce it — darkvision, blindsense, See Invisibility or True Seeing.

**Two new spells to answer it:**

- **See Invisibility** (2nd level — wizard 3, sorcerer/magus/inquisitor 4, bard 7). You can find,
  target and hit invisible foes with no miss chance. It does *not* see through Mirror Image or a
  displaced blur — that still takes True Seeing.
- **Invisibility Purge** (3rd level — cleric 5, inquisitor 7). A blaze of revealing light that
  **does not discriminate.** It drags *every* invisible creature in the room into view — **your
  own allies included** — and nothing on either side can turn invisible again that room. Purge
  while your rogue is lying in wait for a Sneak Attack and you burn him too. That's the cost.

(**True Seeing** already existed at higher level and still does everything: sees the invisible
*and* pierces illusions.)

---

## v1.0.0 — 2026-07-14

**Playable by ear, properly.** Josh reported that PGM was "not at all close" to poker-dungeon
for ease of play. He was right, and the reason was structural: PGM expected you to *Tab through
the page* to find things, but the screen redraws constantly during a delve — every redraw threw
his cursor somewhere else. Poker never asks you to do that; it gives you **stable keys** and
talks to you. PGM now works the same way.

- **Escape is now your menu, anywhere in the game.** Press it and you hear a numbered list of
  exactly what you can do on this screen — press the number to do it. No hunting, no Tabbing.
  - On the **main screen**: start your own delve, or join/rejoin any delve in progress.
  - In the **lobby**: "Start the adventure" is item 1 (the button that used to be unfindable),
    plus add an AI companion, plus back to the main menu.
  - In the **pub**: set out again, or back to the main menu.
  - In the **dungeon**: open the next door, shop, retreat, or back to the main menu.
- **`A` repeats the last thing you were told** — same key as poker, for when a report goes by
  too fast.
- **Every screen has a spoken guide, and it repeats.** You get a short "here's what this screen
  is" instead of a one-time flood of key names you'd have to memorize.
- **The narrator stopped reading emoji.** Icons no longer come through as garbage in the middle
  of a sentence, and `12/20` now reads as "12 of 20".
- **Help mode is no longer a trap.** Josh: "once you go into help mode you can't get out — `?`
  only tells you about help mode, Escape only tells you about the escape menu." `?` now toggles
  help off again, and Escape is a second way out.
- **The spacebar belongs to your screen reader again.** PGM was swallowing every Space for
  push-to-talk, which broke VoiceOver's own click (VO+Space) and Space on a focused button.
  Push-to-talk now only takes a bare Space when you aren't on a control.
- **`H` in the lobby reads the party roster** — who's in, and what they are.
- **Character creation announces your choices.** Cycling an icon speaks its name; changing race
  or class confirms the new pick out loud; pressing Enter in the avatar search filters the list
  instead of skipping you ahead to skills.
- **You can join a delve again.** That was broken.

**Also new in this build:** a version number, this changelog, and a `/api/version` endpoint —
so a bug report can say *which* PGM it happened on.

---

## Before v1.0.0

PGM had no version numbers before this, so these are grouped by the week they landed,
reconstructed from the commit history.

### 2026-07-13 — the big feature batch

- **A shop, inside the dungeon.** Buy gear mid-delve. You show up as **Shopping** and your
  turns auto-skip — the dungeon doesn't politely wait for you.
- **Sell anything** — art objects, gear, even spell components — for 50% into the party purse.
- **AI companions claim loot** that's relevant to them if no human takes it by the next round.
- **Enemy and companion turns now take a beat** (1–2 seconds) instead of resolving in an
  instant blur, and stream in as they happen.
- **Rooms got interesting**: 14 room archetypes, varied phrasing, sensory detail, scaled by depth.
- **Health and XP bars** on every hero card. Enemies show a health bar only — in quarters, with
  no numbers. You don't get to read a monster's exact hit points.
- **Click an item in your pack to use it.**
- **Pick your hero's art** from a large token gallery.
- **Raise Dead** moved onto the dead character's own card, with the price on it, and plays the
  Breath of Life sound when it lands.
- **Companions talk during combat** again.
- **Delete a delve you host** (with a confirmation).
- Fixed: the pub screen showed no services and no way to leave; rejoining after a reload;
  panels overlapping the header on the main screen; cantrip cycling not changing the spell you
  actually cast.

### 2026-07-12 — progression

- Fair encounters, proper PF1 leveling, and XP for clearing rooms, using skills, and treasure.
- **Free actions are free**: Rage, Power Attack, Mage Armor and Overland Flight no longer eat
  your turn.
- The poker action bar came over: Melee/Ranged, ability buttons, spellbook.
- Queue an action while it isn't your turn.

### 2026-07-11 — the foundation

- **Player accounts** — sign in once, be remembered, and your delves follow you.
- **Delves you can save, leave, and resume.**
- **Death, PF1-style**: dying down to negative Constitution, negative levels, TPK graves, and
  recovering your party's corpses.
- **The Swashgoblin**, the pub between delves.
- **Real PF1 treasure tables** — CR-scaled hoards of coins, gems, art and vetted magic — and a
  party loot pile you divide.
- **You roll your own initiative.**

### Up to 2026-07-10 — bring-up

The poker-dungeon rules engine transplanted into PGM behind a compatibility shim, the
blind-first frontend, live updates, and the first delves.

## Poker-sync 2026-07-25 (v-bump)
Synced poker v3.37.87 combat brain: invisibility = real 50% concealment,
archetype hit sounds per foe type (undead/construct/beast/blade pools +
16 new clips), boss anti-Hold-bot futility, ally-caster futility memory +
self-preservation (defensive self-casts under 45% HP), Elemental Body
immunity enforcement, _foeSwing/_foeTargetAC chokepoints. PGM-side:
sounds.js gained the archetype pools; sync script's SOUNDS list extended.
