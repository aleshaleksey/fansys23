# Base Rules

1. [Foreword](#foreword)
2. [Purpose of the system](#purpose-of-the-system)
3. [Rolling Dice](#rolling-dice)
    - [Rounding up and down](#rounding-up-and-down)
    - [Core Rolls](#core-rolls)
    - [The 2d12 roll](#the-2d12-roll)
    - [Taking 24, taking 13, auto-failure and voluntary failure](#taking-24-taking-12-auto-failure-and-voluntary-failure)
    - [Opposing Rolls vs Thresholds](#opposing-rolls-vs-thresholds)
    - [Precedence of Rolls: Thresholds (DC), and opposing rolls](#precedence-of-rolls-thresholds-dc-and-opposing-rolls)
    - [Difficulties and recommended thresholds](#difficulties-and-recommended-thresholds)
    - [Advantage and Disadvantage](#advantage-and-disadvantage)
    - [Modifiers vs Advantage/Disadvantage](#modifiers-vs-advantagedisadvantage)
    - [Sources of Modifiers](#sources-of-modifiers)
4. [Time](#time)
5. [Character Basics and Descriptors](#character-basics-and-descriptors)
    - [Descriptive Attributes](#descriptive-attributes)
    - [Intrinsic Attributes](#intrinsic-attributes)
        - [Entity Type](#entity-type)
        - [Size category](#size-category)
        - [Movement modalities](#movement-modalities)
        - [Template/Race](#templaterace)
    - [Character level and Base](#character-level-and-base)
        - [Levelling up](#levelling-up)
        - [Level points and abilities](#level-points-and-abilities)
        - [Base](#base)
        - [Homeland](#homeland)
    - [Stats](#stats)
        - [Stat assignment](#stat-assignment)
        - [Alternative stat assignment systems](#alternative-stat-assignment-systems)
    - [Resource pools](#resource-pools)
        - [HP pool](#hp-pool)
        - [MP dice pool](#mp-dice-pool)
        - [Mana pool](#mana-pool)
        - [SP dice pool](#sp-dice-pool)
        - [Stamina pool](#stamina-pool)
        - [Losing MP, SP and Rebalancing](#losing-mp-sp-and-rebalancing)
    - [Nat and Sup: Attack of the three letter words](#nat-and-sup-attack-of-the-three-letter-words)
    - [NAP and SAP, NAT and SAT: Attack of the three letter words II](#nap-and-sap-nat-and-sat-attack-of-the-three-letter-words-ii)
    - [Saving throws](#saving-throws)
    - [Hit Threshold (HiT)](#hit-threshold-hit)
      - [Components of HiT](#components-of-hit)
      - [Sources of Hit](#sources-of-hit)
      - [HiT and Dropping Defences](#hit-and-dropping-defences)
    - [Initiative](#initiative)
    - [Skills and Proficiencies](#skills-and-proficiencies)
    - [Abilities](#abilities)
    - [Size](#size)
    - [Senses](#senses)
6. [Tables](#tables)
    - [Level parameters](#level-parameters)
    - [Nat vs SP dice and Sup vs MP dice](#nat-vs-sp-dice-and-sup-vs-mp-dice)
    - [NAP from Base and Nat](#nap-from-base-and-nat)
    - [Size rules](#size-rules-table)
7. [Version](#version)

___
## Foreword

This chapter contains base rules which form the foundations of the whole system. While it is not necessary to memorise, or even systematically read through this section, it is desirable that players at least look over it. In the worst case scenario it remains as a useful reference. The general rules contained in this chapter are over-ruled by more specific rules that pertain to certain creatures and situations. Some rules are prefaced by an ALWAYS or NEVER directive. In these cases they are absolute and apply in all situations.

___
## Purpose of the system

Building on the experience of earlier games, this system codifies the rules for a fantasy role-playing game that focuses on combat and exploration. The system aims to help gaming groups, both players and arbiters play a game where the possibilities are vast and the rules clear. Whatever situation occurs in a fantasy world, be it in combat, while exploring, when dealing with monsters or with magic - there should be a rule to cover it. It is then up to you, the gaming group, to decide whether you want to use that rule, or without your game will be more fun without it.

___
## Rolling Dice

Rolling dice introduces uncertainty into what is otherwise a deterministic numbers game. The outcome of a dice roll should be rolled when the outcome of an action is uncertain, because of hidden variables or otherwise. Thus if an action is sure to fail ("I jump to the moon"), or sure to succeed ("I take a breath of air"), a roll should not be made.
It is possible to play this kind of game without ever rolling dice (using average values), however this is generally considered boring, which is why we use dice.

___
#### Rounding up and down

Whenever a roll (or other number) is divided (eg half damage, jump distances, bonuses, etc) and the result is not a whole number, the principle of "round up, except for damage" is applied.

___
#### Core Rolls

There are three (and a half) types of base roll.

- An ability/skill roll.
- A save.
- An targeted attack.

___
#### The 2d12 roll

The main die used is the 12 sided dice, also known as a "d12". The core roll for ability checks/tests, saves and attacks is two 12 sided dice (2d12). You roll 2d12 and add a static modifier. If the result equals or exceeds a target value, you succeed. Otherwise you fail.

- In addition, for every 12 you roll on a d12, add +2 to the result. For every 1, subtract 2 from the result.
- **Saves and Attacks**: Snake eyes (1,1) always fails (also known as a "critical fail"). Double twelve (12,12) always succeeds (also known as a "critical success").
- **Saves**: For every 1 rolled on a save, if failure results in damage, the target takes an additional 1 point of damage directly to HP.
- **Attacks**: Also, for each 12 is rolled, if the attack deals any damage, the target takes an additional 1 point of damage directly to HP.

___
#### Taking 24, taking 12, auto-failure and voluntary failure
Sometimes rolls of the core dice can be skipped.

**Taking 24:** Add 24 to the modifier and take this as the result. This represents trying something until you get the best possible result. You can do this is if:

 1. You are in a safe environment.
 2. You have 100 times more time and material resources available available (which are consumed).

This relies on the property of statistics that if you roll 2d12 enough times, you will eventually roll a 24. Statistically speaking, you have a 50% chance of doing so after 100 rolls. In this case you do NOT add +4 as one would if they actually rolled (12, 12).

**OPTIONAL rule**: As an alternative to "take 24" a character may take 20, which takes 20 times the time and resources (instead of 100), but adds 20 instead of 24 to their modifier.

**Taking care:** Also referred to as "take 12". Add 12 to the modifier and take this as the result. this represents using a systematic, familiar approach to solve a problem. It explains why for example a craftsman doesn't destroy 25% of the shoes he makes despite having only +5 as his modifier while making a shoe having a threshold of 10, or why we don't fall down the stairs every few weeks. One can "take care" if:

 1. You are in a relatively safe environment, free of distractions and threats.
 2. You are performing a routine, autonomous or habitual task (eg biological functions, general movement, performing a profession or skill in which you have at least one skill point).

This works because the average of 2d12 is 13, but to discourage playing it safe, we 'round' down to 12.

**Auto-failing:** An entity automatically fails if it cannot perform the roll. For example a paralysed entity cannot succeed on a jump roll.

**Voluntary failure:** An entity can choose to fail any check that requires some voluntary action. One cannot usually voluntarily fail checks and saves for autonomous functions. For example a humanoid cannot volunteer to fail a Con save vs poison, since you cannot switch off your liver at will, but you can voluntarily fail a Dex save vs a runaway cart, because you can consciously decide not to move out of the way.

___
#### Opposing Rolls vs Thresholds

A threshold is a number that a roll (with bonuses or maluses) must meet or beat for success. Static thresholds are always preferred over opposed rolls in combat. This increases the speed of combat as we do not need to wait for other side to make a roll. This means that hit thresholds, save threshold and skill thresholds based on average rolls ("take care") are used for the defending side.
Outside of combat it is up to the group whether opposed rolls or thresholds are used. Opposed rolls make the game more interactive in non time critical sections.
For many skill rolls the threshold is written as "Opposed vs [skill name]". It is perfectly acceptable to calculate an average ("take care") threshold instead of doing the opposed roll.

___
#### Turning an opposed roll into a Threshold.

An opposed roll can be converted into a threshold by taking the bonus or malus and adding 12 instead of rolling (usually 2d12).

___
#### Precedence of Rolls: Thresholds (DC), and opposing rolls

Meeting (equalling) the target number of a roll beats it. The target number can be static or dynamic. Static thresholds are when a dice is rolled and the result compared to a predefined number. Dynamic thresholds are what you get when you have two or more opposing rolls.

- eg **static**: "HiT" (Hit Threshold) of a monster, eg 18. Save threshold for a spell. Ability threshold for jumping over a gap of 15 feet.
- eg **dynamic**: Perceiving a monster in hiding (which rolled 2d12+4).

For dynamic thresholds, it can be difficult to tell, which of the opposing rolls becomes the threshold, and which is the opposing roll. In this case the roll that is trying to preserve the status quo becomes the threshold, and the one that is trying to change it is the opposed roll. Eg:

- A hidden entity is trying to stay hidden: It's stealth roll is the threshold, and the perception roll is the opposing roll. NB: The hidden creature is always preserving the status quo because you cannot hide when being observed.
- An observed entity is trying create a distraction so it can hide: The perception roll becomes the threshold, and the distraction/deception roll becomes the opposing roll.
- Anne tries to throw Bob onto his back. Bob wishes to stay on his feet. Bob's grapple roll is the threshold, and Anne's roll is the opposing roll.

This rule is a refinement and codification of "meets it beats it". It is chosen as the method for resolving rolls as it is most similar to "meets it beats it", while being systematic and consistent. The "meets it beats it" approach favours the character attempting to change the status quo, which is important since we wish to avoid long, stagnant encounters.

___
#### Difficulties and recommended thresholds

The numbers on thresholds and rolls are abstractions of how difficult a task is to accomplish and how well it was performed respectively. As a rough guide, assuming that an average person is a level 1 character with 11 in most base stats and hence a +1 in skills they are not familiar with and + 3 in skills that they are familiar in, the table is as follows:

- 4: Almost impossible to fail. (An infant can do better.)
- 8: Quite easy. (Amateurish)
- 12: Fairly tough, your average person will fail half the time, if they're not careful. (Average well done)
- 16: Quite tough, a trained person will fail half the time if they're not careful. (Pretty good)
- 24: Very difficult. (Impressive)
- 30: Hard, even for a pro. (Olympic)
- 36: Hard, for a legendary hero. (Legendary!)
- 50+: Actually impossible. With maxed out stats, rolling 24 should not hit above 50. (God)

___
#### Advantage and Disadvantage

Sometimes circumstances are very favourable or particularly unfavourable.

- **Advantage**: When they are very favourable you roll 3d12 and use the two highest results ("three d12 drop lowest" or simple 3d12dl).
- **Disadvantage**: Sometimes circumstances are particularly unfavourable. Then you roll 3d12, and use the two lowest results ("three d12 drop highest" or 3d12dh).
- Advantage and disadvantage, no matter from how many sources, always cancel each other out.

___
#### Modifiers vs Advantage/Disadvantage

A mix of game balance and simulationism guide our understanding of what they represent and how they should be applied.

Advantage represents factors that mitigate some potential of failure, but do not improve the best result. For example a sharp knife makes it easier to gut a rabbit, but does not increase the amount of meat one can harvest (a rabbit only has a rabbit worth of meat).

Disadvantage represents factors that negate some potential for success, but do not make the worst result any more catastrophic. For example trying to run with shoes tied together increases a character's chance of falling (disadvantage on acrobatics perhaps), but the worst possible fall is no more dramatic than normal.

A positive modifier (bonus) represents factors that make a task easier and have a potential to improve the best result. For example, a tailwind will give a bonus when trying to travel further in a day's sailing. This is because the speed is actually increased, making it possible to travel further.

A negative modifier (penalty) represents factors that both reduce the best result and make a negative output more likely and worse. A storm gives a penalty to camping (fortify) rolls: Not only do you have to contend with the wind and rain, but your tent might get blown away. That's definitely worse unless you were trying to lose the tent!

Advantage and disadvantage always cancel each other out. Advantage and disadvantage never stack.

Modifiers from "natural" sources stack (add up) if they come from a different KIND of source. For example the threshold to "fortify" your camp can be modified by severe precipitation, severe wind and severe temperature. These modifiers will stack. However if there is severe precipitation (ash) and extreme precipitation (snow), only the worst one (extreme) will count, since both modifiers come from precipitation. Thus, for modifiers of the same type, take the largest modifier, or the sum of the largest bonus and largest penalty if both are present.

Modifiers from "supernatural" sources never stack with modifiers from other supernatural sources. To simplify mechanics a group can decide that the only types are "natural" and "supernatural" for minimum viable mechanics.

___
#### Sources of Modifiers

Because stacking modifiers can easily "break" a game or lead to situations where the outcome is decided early on in a scenario, it is desirable to avoid this. As a result the following rule is used with modifiers:

- Modifiers can come from circumstances or equipment.
- Modifiers can come from passive abilities.
- Modifiers from templates and size ALWAYS stack with other modifiers.
- Modifiers cannot usually come from conditions.
- Modifiers cannot, as a rule, come directly from active martial or supernatural (spells) abilities (although use of such abilities can induce conditions, which might provide penalties).

___
## Time

- 1 day is 24 hours. It should be noted that when an activity's duration is measured in days, this generally assumes that 10 hours are spent on the activity, and the rest are used for maintaining vital activities and rest.
- 1 hour (abbreviated to "h") is 60 minutes.
- 1 minute (abbreviated to "min") is 60 seconds.
- 1 round is 6 seconds (5 works as well but we're more used to the decimal system).

___
## Character Basics and Descriptors

For a character to function within the game system it has a number of mechanistic parameters. In addition, a character has descriptive attributes that need not influence mechanics (within reason).

Mechanistic parameters are:

- A character has an entity type, race, size category, movement modalities and speed. These have mechanistic effects.
  1. **Entity type**
  2. **Race**/**Template**
  3. **Size category**
  4. **Movement modalities**
- "**Character Level**": A representation of overall experience and power.
- "**Base**": A bonus that is applied to a lot of rolls, derived from level.
- **Stats** (Str, Dex, Con, Int, Wis, Cha): Represent basic attributes.
- **Resource Pools**: A character has 3 primary resource pools (HP, SP dice pool, MP dice pool) and two secondary resource pools (SP and MP).
- **Nat**: A bonus that is applied to a lot of "natural"/"mundane" rolls. It is derived from SP dice pool.
- **Sup**: A bonus that is applied to a lot of "supernatural" rolls. It is derived from MP dice pool.
- **Natural Attack Potential (NAP)**: A character's attack potential with non-supernatural abilities.
- **Supernatural Attack Potential (SAP)**: A character's attack potential with supernatural abilities.
- **Hit Threshold (HiT)**: A measure of how difficult it is to harm a character with targeted attacks.
- **Saving throws:** (Str, Dex, Con, Int, Wis, Cha): Represent characters defences against indirect attacks and dangers.
- **Skills**: A character has skills (eg Stealth skill).
- **Proficiencies**: A character has proficiencies (eg heavy armour proficiency).
- **Abilities**: A character has abilities (eg spellcasting, multi-attack).

These are all covered in detail further in the base rules.

___
### Descriptive Attributes

In real life most of a person's attributes have some kind of tangible affect. For example, someone with dark hair would heat up a little more on a sunny day. However, this kind of thing is not reflected in the game. There are two reasons for this. Firstly, the effect is so small and situational that it is not worth modelling. Secondly it would discourages create descriptiveness. Thus in this system many attributes, such as hair/eye colour, exact height (eg 5'5" vs 6'3"), tone of voice do not affect mechanics directly. As with always, "within reason" applies, and no descriptive attribute should break suspension of disbelief within the group.

___
### Intrinsic Attributes

A character has certain attributes that are inherent to it and are not easily changed. These include: entity type, race, size category, movement modalities and speed. These have mechanistic effects.

___
#### Entity Type

This defines the base possibilities of a character (a plant does not require sleep, but usually requires water, air and "sustenance", it does "see" things. A spirit does not have a corporeal form and cannot be "touched" normally, a humanoid has a movement speed, and a corporeal form, usually with one head, one torso, two arms and two legs, requires air, water, sustenance, sleep and ages). It also defines base resistances, vulnerabilities and resistances. More information can be found in the ["Entity Types"](10-conditions-types.md#entity-types) chapter.

Most player characters will be "Mortal: humanoid", or "Mortal: monster".

___
#### Size category

Size categories [diminutive, tiny, small, medium, large, huge, gargantuan, colossal] affect how much space an entity takes up on (and off) a battlefield, its reach, its [HiT](#hit-threshold-hit), and potentially other things. Size rules are described in the ["Size Rules"](#size-rules-table) section below.

___
#### Movement modalities

A movement modality is the ability to traverse a given terrain, in a certain manner. Certain terrains require a skill roll to traverse. Trying to move over a terrain which one does not have the modality for is either impossible, or incurs a heavy penalty. A character with no movement modalities can usually still crawl at 5ft per round. See the ["movement"](03-movement-exploration.md#local-and-global-movement) rules for more details:

- [**walk speed**](03-movement-exploration.md#walking): ground movement over horizontal-ish terrain.
- [**climb speed**](03-movement-exploration.md#climb): ground movement over vertical-ish terrain.
- [**flight speed**](03-movement-exploration.md#flight): Areal movement. Movement through the air.
- [**swim speed**](03-movement-exploration.md#swimming): movement through a liquid medium (usually water).
- [**dig speed**](03-movement-exploration.md#digging): tunnelling movement.
- [**blink speed**](03-movement-exploration.md#blink): discrete movement within the same realm. An entity with a blink speed need not pass through the spaces between start and destination as long as it is in range. Very few entities have a "blink speed", most are powerful supernatural entities. Some spells bestow a limited blink speed.
- [**cosmic speed**](03-movement-exploration.md#cosmic) ethereal movement and travel between realms. Movement through vacuum, solids (without  interacting) or alternative realities. Very few beings have a "cosmic speed" and most are powerful supernatural entities. Some spells bestow a limited cosmic speed.

___
#### Template/Race

Template is a set of attributes, usually attributed to race or species, that is applied to characters on creation. It usually gives some penalties/bonuses to stats and skills, additional movement modalities, and abilities. In addition it can change the size category and appearance of a character. For example, an "orc" template gives a bonus to STR and CON, a penalty to INT, "heat sense, proficiency with "strikes" and "slings", as well as resistance to "percussive".

___
### Character level and Base

This is an abstract measure of experience and the power that is derived from it. Level ranges from 1 to 20, but can go above 20 for certain powerful monsters. For every additional level a character becomes tougher, as well as gaining skills and abilities.Dp

___
#### Levelling up

Every time a character levels up it gains:

+ 1 HP
+ 3 dice points to share between gaining SP dice and MP dice.
+ 3 level points, to be used for abilities.
  - 1 level point per level can be used to increase any stat by 1.
  - Level points can be expended for skill points (4 skill points per level point).
+ [4 + Int] skill points to put into skill ranks and proficiencies.
+ Every ODD level: 1 skill to add to background skills

A character must spend all points when it levels up. It cannot horde unspent points waiting for the next level. A character can assign skill points before level points to meet the prerequisites on an ability if needed.

At level one a character starts with:

+ 1 template
+ 1 + [Con] + [Cha] HP, with a minimum of 1
+ 3 dice points + 1 SP dice + 1 MP dice
+ 2 [proficiencies](05-skills.md#proficiency-lists)
+ 6 + [Int] skill points (these can also be used for additional [proficiencies](05-skills.md#proficiency-lists))
+ 1 background skill
+ 3 level points
+ Any benefits and properties it inherits from its type and race.
+ 1 good save.
+ A homeland (see ["terrains"](03-movement-exploration.md#terrains)).

In addition at level 8 and level 16 a character gets a "race boon" from its race.

___
#### Level points and abilities

Every character gets 3 level points at level 1 and at each subsequent level up. These can be spent as follows.

+ Exchanged for skill points at the rate of 1 level points = 4 skill points.
+ Used to increase any stat at the rate of 1 level point = +1 to a single stat. No stat may exceed 24 for player characters. A character can only add one level point to stats per level.
+ Exchanged for abilities and boons.

___
#### Base

A character's **Base** is a measure of global experience that permeates into most of a character's actions, be they day to day activities or extraordinary feats. It is a small bonus that is added to most rolls. Base is calculated as:

**Base = [LEVEL / 5]** (rounded up)

The values can also be found in the ["Level parameters"](#level-parameters) table.

___
#### Homeland

Thirdly, a character also gets to choose a homeland  (see ["terrain"](03-movement-exploration.md#terrains)). This reflects the landscape of the character's homeland, and can be anything from "town" or "plains" to "ruins" or "subterranean". The character has a +2 bonus to [fortify](05-skills.md#fortify) and [navigation](05-skills.md#navigate) in that terrain.

___
### Stats

A character has six **base attributes**. Each one represents how "strong" some aspect of the character is. In general the higher the value, the stronger that aspect of the character.

1. **Str**: Physical strength. Upstream of most weapon attack, damage. Upstream of abilities linked to affecting the surroundings by physical force. 
    - An entity with zero Str cannot physically affect the outside world, or move itself.
    - An entity without a material form has no Str.
2. **Dex**: Physical agility. Upstream to some weapon attack, damage (usually ranged). Upstream to evasive abilities. Upstream to abilities linked to affecting the surroundings by delicate manipulation.
    - An entity with zero Dex cannot move its physical form.
    - Entities with no physical form can still have Dex.
3. **Con**: Physical resilience. Upstream of HP, SP, aspects of physical interactions
    - The physical form of an entity with zero Con has no integrity. Corporeal entities with 0 Con are dead.
    - An entity with no physical form has no Con, such entities can only be damaged by "supernatural" means and "spiritual" weapons.
4. **Int**: Mental agility. Ability to memorise, deduce, analyse, IQ. Upstream to skill points, some aspects of supernatural abilities.
    - An entity with zero Int is not capable of reason or learning. It is mindless.
5. **Wis**: Faculty of judgement, discernment, sense, EQ. Upstream of supernatural abilities, abilities devoted to detection, some aspects of social interactions.
    - An entity with zero Wis has no awareness of internal or external realities. It is essentially unconscious.
6. **Cha**: Force of Personality, pluck, mental resilience. Upstream of HP, MP, aspects of social interactions.
    - An entity with zeo Cha has no will, drive or "spirit". It is generally catatonic. If not, it might obey any instructions it receives to the letter. Such entities are not affected by "spiritual" weapons.

When an ability is written *without* square brackets, for example "Con" or "CON", we are referring to the raw stat, which is likely to be between 5 and 24+. If it is written *with* square brackets, for example "[Con]" or "[CON]", it is referring to the modifier, which is typically between -4 and 8+.

___
#### Stat assignment

The bases value for stats of a character is 10. When a character is created, this value is modified. Stats can be assigned either with dice rolls, or with a "point buy" system. The usual rule for rolling up stats is (there are other methods which produce other results):

1. Roll 4d6, count the total of the highest 3 dice (4d6dl1).
2. Repeat this for each stat.
3. These 6 totals, in any order are your character's stats.
4. Apply racial/template modifiers.
5. If any stat is below 8, add 1 to the value.

The rules for point buy are:

1. Start with a blank sheet and 23 points (see below for alternatives).
2. Assign points in accordance with the cost table until all 6 stats are assigned and the remaining points are 0. If you end with unassigned points, those points are lost.

The point cost for point buy is as follows.

|Value|Bonus|Total Cost|
|-|-|-|
|8|-1|-2|
|9|-1|-1|
|10|0|0|
|11|0|1|
|12|+1|2|
|13|+1|3|
|14|+2|4|
|15|+2|6|
|16|+3|8|
|17|+3|11|
|18|+4|14|

____
#### Alternative stat assignment systems

Above we have two systems of stat assignment. One rolled (4d6 drop lowest) and one point buy. These are generic systems that are suitable for most games, and they are best suited for genres similar to "heroic fantasy". Different variants of stat generation may work better for different genres and game styles.

For point buy systems, the following common variants exist.

- **6 point point buy**: This is a harsh system. Your characters are no better than the average representative of their race on starting. At most your character will be good at one or two abilities, but only at the cost of lowering others below 10. Combat is more difficult and dangerous. Equipment plays a greater role in the outcome of encounters. Every fight might be your last. Suitable for darker, grittier and horror related adventures. Here the focus is not so much "how do we win?" to "how do we survive?" or "how do we remain human?". Interestingly, it is also suitable for games focusing on everyday challenges, rather than dangerous adventures.
- **13 point point buy**: This is also harsh. Your characters are stronger and more able than the average folk, but only just. They are not the destined heroes of legend, and they will need all the help they can get, if they're thrust into this role. They might be good at a couple of things, or excel in one at the expense of all others. Combat is still dangerous and difficult, but it is an uphill battle. It is best suited for gritty adventures where the ingenuity and persistence of characters is not eclipsed by pure ability.
- **23 point point buy**: This is the usual heroic fantasy level of power. The characters are far more powerful than ordinary folk, even at the same level. They have 4 stats which are well above average, or up to 2 that they truly excel at. These are the mightiest of warriors and greatest of mages. This point buy is the standard for heroic fantasy.
- **30 point point buy**: This is a ludicrous level of power. Characters build with this point buy are like Hector or Achilles, Odysseus or Heracles. Use this point buy for epic fantasy. One should be conscious that at this level of power, the game can quickly become stale and boring and the focus often shifts from "how do we win?" to "how do we win without losing anyone precious to us?".

For roll-up systems, the following common variants exist.

- **3d6**: Roll 3d6, sum the dice. The average is 10-11, with a minimum of 3 and a maximum of 18. On average this is equivalent to 6 point point buy, but can occasionally produce much stronger (or even weaker) characters. The distribution is symmetrical, so you're as likely to get something that's weaker or stronger than average.
- **4d6 drop lowest**: This is the standard roll-up system, described above. The most common rolls are between 12-13, but the distribution is asymmetric, so there is a high chance of rolls between 9-16, which should be equivalent to 15 point point buy, but due to the high chance of rolls above 13, makes it closer to ~21 point point buy (which is not a standard point buy).
- **4d4 + 2**: This is a true representation of 15 point point buy. The average is between 12-13, but you are just as likely to get higher and lower rolls. Thus, this method gives stronger characters than 3d6, but weaker characters than 4d6 drop lowest, on average.

___
### Resource pools

Everything that a character can use, and thus expend, is a resource. Resources and resource pools are a critical part of the game and are explained below.

- The "SP dice pool" represents stamina, physical resilience and affinity for physical (natural) activity. It is important for martial characters.
- The "MP dice pool" represents spirit, pluck, mental resilience and affinity for the supernatural. It is important for casters, healers and generally "magical" characters.
- HP represents overall life force. As soon as a character starts taking HP damage, they are in trouble. Having lots of HP is important, but even more so for characters who will be putting themselves in harm's way often.

___
#### HP pool
 
This represents your health or life force. Loss of HP represents physical/spiritual damage/degradation.

- A character has maximum HP = [CON+CHA+LEVEL].
- When a character loses 2 or more HP it risk gaining a condition (see ["Damage types"](10-conditions-types.md#damage-types) and [The 2d12 roll](#the-2d12-roll)).
- An entity at 0 HP is disabled and cannot act.
- An entity whose HP equals the negative of either their CON or HP total (whichever is greater) is destroyed.
- A character regains a single point of HP per long rest (usually a day). If a character receives long term medical care this becomes 2HP. (see ["Rest and Recuperation"](04-combat.md#rest-and-recuperation))
- When a character with no SP takes natural damage, it loses HP equal to the damage taken.
- When a character with no MP takes supernatural damage, it loses HP equal to the damage taken.

___
#### MP dice pool

This is the determinant of "Mana pool".

- A character has a capacity of up to [3 MP dice / level] + 1 (min 1).
- A character uses MP dice to fuel powerful mental/spiritual abilities.
- A character can expend a single MP die to add 1d6 to any roll governed by INT, WIS or CHA (must be declared before the roll is made).
- A character with 0 MP dice cannot use the more powerful supernatural abilities that require MP.
- A character regains 1/2 of all MP dice on any "rest" [whatever that may be in duration], and as a result of this 2 MP per dice (see "Mana Pool" below).

___
#### Mana pool

This is a measure of an entities' mental/spiritual energy.

- A character has maximum **MP = CHA x LEVEL + [MP dice count] x 2**.
- When a character uses an MP dice, it loses 2 MP.
- When a character regains an MP dice, it regains 2 MP.
- When a character takes supernatural damage it loses 1 MP per point of damage.
- If a character takes more than **[CHA + 2 x MP dice total]** damage from a single supernatural/mental attack, the remainder is subtracted from HP.
- When a character rests, it regains **[CHA x Base]** MP. (see ["Rest and Recuperation"](04-combat.md#rest-and-recuperation))
  - This is in addition to the MP regained due to regained MP dice. So in total a character regains **[CHA x Base + Total MP dice count]** MP.

___
#### SP dice pool

This is the determinant of "Stamina pool".

- A character has a capacity of up to [3 SP dice / level] + 1 (min 1).
- A character uses SP dice to fuel powerful physical/natural abilities.
- A character can expend a single SP die to add 1d6 to any roll governed by STR, DEX or CON (must be declared before the roll is made).
- A character with 0 SP dice cannot use the more powerful supernatural abilities that require SP.
- A character regains 1/2 of all SP dice on any "rest" [whatever that may be in duration].

___
#### Stamina pool

This is a measure of an entity's physical energy, stamina.

- A character has maximum **SP = CON x LEVEL + [SP dice count] x 2**.
- When a character uses an SP dice, it loses 2 SP.
- When a character regains an SP dice, it regains 2 SP.
- When a character takes natural damage it loses 1 SP per point of damage.
- If a character takes more than **[CON + 2 x SP dice total]** damage from a single natural/physical attack, the remainder is subtracted from HP.
- When a character rests, it regains **[CON x Base]** SP. (see ["Rest and Recuperation"](04-combat.md#rest-and-recuperation))
  - This is in addition to the SP regained due to regained SP dice. So in total a character regains **[CON x Base + Total SP dice count]** SP.

___
#### Losing MP, SP and Rebalancing

MP is lost when MP dice are used, or when supernatural attacks damage a character. SP is lost when SP dice are used or when natural attacks damage a character. In some cases this means that a character can end up running out of MP (or SP), while they still have SP (or MP). However, mental and physical energy is partially interconvertible. The conversion works as follows:

- **Rebalance**: As a main action, convert SP into MP or MP into SP, at the cost of 2 to 1. So 2 MP would become 1 SP, or 2 SP would become 1 MP.
- **Replace SP dice**: If they run out of SP dice, can use MP dice instead, expending 2 MP dice for every SP die they would normally use. This also costs a secondary action (so it does not work for abilities that require a ["full round action" or "secondary action"](04-combat.md#types-of-actions-in-combat)).
- **Replace MP dice**: If they run out of MP dice, they can use SP dice, expending 2 SP dice for every MP die they would normally use. This also costs a secondary action (so it does not work for abilities that require a ["full round action" or "secondary action"](04-combat.md#types-of-actions-in-combat)).

___
### Nat and Sup: Attack of the three letter words

This is the "natural" (Nat) and "supernatural" (Sup) component of many bonuses. They represent the mastery/affinity that a character has over/with "natural" and "supernatural" aspects of the world respectively. As a rule rolls, saves and attacks governed by Str, Dex or Con a character is proficient with use Nat. Rolls, saves and attacks governed by Int, Wis or Cha a character is proficient with use Sup. They are calculated as follows:

- **Nat = [SP / 6] rounded up**
  - So a character with 30 "SP dice" has a Nat = 5.

- **Sup = [MP / 6] rounded up**
  - So a character with 31 "MP dice" has a Sup = 6.

___
### NAP and SAP, NAT and SAT: Attack of the three letter words II

Attack Potentials and Attack Thresholds are used to determine the potency, or more accurately, the success rate of a character's offensive abilities. They are bonus added to all targeted attack rolls a character makes. NAP is used for natural attacks, SAP is used for supernatural attacks.

**Natural Attack Potential** (NAP) is the bonus used for all of a character's "natural" attacks.

- **NAP = [Base + Nat]**
- A total bonus for an "natural" attack = NAP + Str/Dex

**Supernatural Attack Potential** (SAP) is the bonus used for all of a character's "supernatural" attacks.

- **SAP = [Base + Sup]**
- A total bonus for a "supernatural" attack = SAP + Int/Wis

**Natural Attack Threshold** (NT) is **NAP + 13**. A target of a character's "natural" **abilities** rolls a save against the character's NT.

- The threshold for a character's "natural" abilities = NT + Str/Dex

**Supernatural Attack Threshold** (ST) is **Sup + 13**. A target of a character's "supernatural" **abilities** rolls a save against a character's ST. ST therefore tends to be a touch lower than NT.

- The threshold for a character's "supernatural" abilities = ST + Int/Wis

It should be noted that for *targetted attacks* (including [basic martial manoeuvres](04-combat.md#basic-martial-manoeuvres)), "Base" is included, while for *ability save thresholds* it is not. This is because improving defences against targetted attacks is easier than improving saves.

___
### Saving throws

Some harmful effects can be negated or mitigated with a "**save**". A character rolls [2d12 + save bonus] vs some threshold. If the save succeeds (meets it beats it), the brunt of a harmful effect can be avoided.

A character has six saving throws, one for each stat. Abilities and effects that force a save usually specify one or two valid save types:

  1. **Str**: Use of strength to resist or redirect an effect. This can be voluntarily failed. Examples:
      - Use STR to resist being knocked prone by a charging guinea pig.
      - Use STR hang on to a ship's mast when a storm wave washes over a ship.
  2. **Dex**: Use of agility to avoid or redirect an effect. This can be voluntarily failed. Examples:
      - Use DEX to avoid a charging guinea pig.
      - Defensively tuck in time to avoid the worst of a fireball's heat wave.
  3. **Con**: Use of physical resilience to shake off an effect. This cannot be voluntarily failed. Entities without a physical form ALWAYS succeed CON saves. Examples:
      - Immune system resisting a disease.
      - Resisting a poison.
      - Resisting the effect of a monsters ultrasonic blast.
      - Resisting some supernatural abilities that eat away at the body.
  4. **Int**: Use of analysis to negate a complex effect. This can be voluntarily failed. A mindless being is not affected by abilities that force INT saves. Examples:
      - Negate a confusion effect.
      - Escape a magical labyrinth.
  5. **Wis**: Use of senses to detect an insidious effect. This can be voluntarily failed. A mindless being is not affected by abilities that force WIS saves. Examples:
      - Defeat an illusion.
      - Defeat a charm/fear effect.
  6. **Cha**: Use of force of will/presence to negate an effect. Can sometimes be voluntarily failed.
      - Negate a devil's attempt to cast you into a another plane.
      - Negate a spirit's attempt to devour your essence.
      - Negate possession.

A save can either be "good" or "bad" for a character. The calculation for the save bonus is as follow:

- **Bad**: [Stat bonus + Base] + [outside factors]
- **Good** (Str, Dex, Con): [NAP + Stat bonus] + [outside factors]
- **Good** (Int, Wis, Cha): [SAP + Stat bonus] + [outside factors]

A character starts with one good save at level 1, and can gain more good saves with the ["Extra Save"](06-abilities.md#extra-save) ability.

[Conditions](10-conditions-types.md#conditions-in-detail) can give characters disadvantage of a saving throw, or prevent success completely. Likewise outside factors can also give bonus, penalties, advantage and disadvantage on saves.

When exactly a save should made is discussed in ["Combat: Damage and effects over time"](04-combat.md#damage-and-effects-over-time).

___
### Hit Threshold (HiT)

A character has an armour class/hit threshold. It can represent any combination of armour, shielding, evasive ability and additional blocking factors and is something of an abstract measure of how hard a character is to damage with a targeted attack: A targeted attack either penetrates defences, with the potential of doing damage (hit), or it does not (miss).

___
#### Components of HiT

HiT is the sum of a constant factor **[10 + Base]** and 4 variable components: armour, shield, evasion and deflection.

Each component has certain properties, conditions under which it adds to HiT, and those under which it doesn't. There are two main properties to a component of HiT, "active" and "contact". Furthermore each component can have several sources.

|Component |Active|Contact    |Sources|
|----------|------|-----------|-------|
|Armour    |No    |Yes        |Natural Armour, External Armour, Supernatural|
|Shield    |Yes   |Yes        |Shield, Weapon, Parry, Supernatural|
|Evasion   |Yes   |No         |Dodge, Insight, Supernatural|
|Deflection|No    |No         |Cover, Barrier, Supernatural|

Normally, **HiT = [10 + Base + Evasion + Deflection + Shield + Armour]**.

**Active** groups of HiT are included only against attacks when the target is aware of the attack and can do something about it. Thus an attack by an assassin, whose target is unaware of it bypasses "evasion" and "shield" groups. Active groups *do not* protect a character when it is:

- "surprised"
- "restrained"
- ["disabled"](10-conditions-types.md#disabled-states) ("immobilised", "stunned", "incapacitated", "paralysed", "helpless", "unconscious", "dying")

In these cases its **HIT = [10 + Base + Deflection + Armour]**. This is called the "Surprised HiT".

**Contact** groups of HiT are included only against attacks that need to contact the actual 'body'/'form' of a target to cause harm and generally do not pass through physical barriers. For example, a shade's touch or a sword made of pure entropic energies would both pass straight through armour and shields.

In these cases the **HiT = [10 + Base + Evasion + Deflection]**. This is called "Touch HiT".

___
#### Sources of HiT

While "components" explain *how and when* that part of a character's HiT works, a "source" explains *what* exactly that part of HiT is and how it is allowed to contribute to HiT.

There are 10 potential sources of HiT: natural armour, external armour, shield, weapon, parry, dodge, insight, cover, barrier and supernatural.

Bonus to HiT from the same source do not stack and only the greatest bonus and the greatest penalty apply for each source. Thus only one "supernatural" bonus to HiT can apply. Likewise, wearing padded armour (+2, natural) and full-plate armour (+9, natural) only grants the armour bonus from the full plate armour. It would also make most characters rather hot and sweaty. 

As a complete example, a level 3 duelist (11 constant) with a [DEX] of +3 (dodge), wearing a chain shirt (+2 outer armour) and wielding a buckler (+2 shield) and a rapier (+1 weapon) and using the "parry" ability (+2 parry, vs up to 3 attacks), could have a HiT of 21 (11+3+2+2+1+2).

*Natural Armour* represents the armour that a character's body intrinsically possesses, or any layers of armour that are internal to it, for example scaly or supernaturally hardened skin, or iron bones. This is seldom possessed by ordinary characters and is mostly the domain of monsters.

*Outer Armour* represents the armour that a character wears atop (or instead) of its clothes. This can include shining plate armour, hides, brigandine, etc. For reasons explained in [Chapter 11: Armour](11-weapons-armour.md#armour), one cannot wear two suits of armour and gain the benefit of both.

*Shield* represents using a shield, be it mundane or magical, to deflect an attack or blunt its impact. While it is physically possible to wield two or more shields, the utility of such an endeavour is dubious at best.

*Weapon* is like shield, but the source is a weapon. This stacks with shield, since often weapons are designed to be used with a shield, and can block attacks in ways that complement the shield.

*Parry* represents using a weapon or part of one's body to redirect an attack away from oneself. This is commonly seen in martial arts, and combat between those wielding melee weapons. Fencing is a classic example.

*Dodge* and *Insight* represent predicting the trajectory and timing of an incoming attack and not being there when it lands.

*Cover* represents placing an object or structure between yourself and the attack so that it cannot physically reach you. For example, an emplaced tower shield, low wall, or a tree, all count towards this component.

*Barrier* represents invisible, or almost invisible barriers which prevent an attack from reaching a target. Usually they make attacks impossible or cause damage reduction, but on occasion, they may contribute directly to HiT.

*Supernatural* bonuses represent supernatural forces that enhance existing protection, usually in ways that defy the laws of nature. Usually they do not contribute to HiT, and protect the character in other ways, but exceptions are possible.

___
#### HiT and Dropping Defences

An entity can voluntarily [drop defences](04-combat.md#dropping-defences-and-voluntary-hp-damage) as a reaction/minor interaction. In this case it does not add "evasion" or "shield" to its HiT.

___
### Initiative

FanSys, like most TTRPG systems, is turn based, which means that all characters act one at a time. In sensitive situations, such as combat, the order in which they act in is determined by an "initiative roll". This is a *roll* with an "Initiative Bonus", which represents how quick a character is to act and react. The "Initiative Bonus" is determined as follows:

**Initiative Bonus** = [DEX]/2 + [INT]/2

Characters that roll a higher initiative roll act before those that roll a lower initiative.

___
### Skills and Proficiencies

A character has skills and proficiencies. They generally represent the mundane ability to carry out learned activities and use tools:

- **Skills:** are general abilities that cover a range of activities that a character can learn and improve in with time. A character not proficient with a skill lacks specialist knowledge and training associated with the activity and has the dice roll capped at 13 before bonuses and penalties.
- **Proficiencies:** A proficiency is the knowledge and ability in using a very specific set of tools or abilities. A character who is not proficient with a tool, kit or technique either cannot use it or takes a hefty penalty when they try.

The number of skill points a character can have in a single skill is capped to:

- **[LEVEL / 2]** (rounded up)
- A skill bonus for a given skill is: **[Base + 1 (optional)] + [ranks] + [ability bonus]** (see ["Skills"](05-skills.md#skills) chapter)

___
### Abilities

These are additional abilities that a character has, like throwing fire balls, healing otherwise lethal wounds, or being able to chop a giant rock in half (or carry said rock). In short extra "things" that a character can do that it might not be able to do, or the ability to withstand things it might not be able to withstand otherwise. A character can gain abilities in exchange for level points. Abilities are covered in the ["Abilities"](06-abilities.md#abilities-and-boons) chapter.

___
### Size

Entities can have different physical sizes. These are categorised into 8 categories:

- diminutive (smallest),
- tiny,
- small,
- medium (human sized),
- large,
- huge,
- gargantuan,
- colossal (largest).

With "medium" being roughly human sized, and each size category up being approximately twice the size in length/height of the previous one (x8 in volume and weight). We do not deal with size categories below "diminutive" although smaller entities certainly exist (they're just treated as "diminutive" for the sake of mechanics).

While as a human centric game the mechanics are fine tuned to medium sized characters, the size rules mean that they will also work for larger and smaller characters, although there will be certain very obvious (and some less obvious) advantages and disadvantages for characters of those size categories.

___
#### Weapon Damage and Reach

As a rule, larger entities have limbs that reach further and use larger weapons, which deal more damage, while the converse is true for smaller entities. This is detailed in the ["Dice size rules"](#dice-size-rules) section at the end of the chapter.

Likewise reach increases with size. While small, medium and large entities have a reach of 5ft, larger entities usually reach further, making it harder for smaller entities to approach close enough to attack them in melee. Similarly tiny and diminutive entities must enter the space of a larger entity to engage it in melee. See the ["Size rules tables"](#size-rules-table) near the end of the chapter for details.

Likewise, there are more details on the effects of size in combat in the ["Combat: Space in combat"](04-combat.md#space-in-combat) section.

___
#### Space and Weight

A medium sized entity takes up a 5ft square/hex. For the every size category up the side length of this space, is doubled, so a large entity takes up a 10ft square (4 x 5ft squares), and a huge entity takes up a 20ft square (16 x 5ft squares). Likewise, a small entity does not fully take up its 5ft square, and you can fit 4 small entities in a 5ft without. Thus small characters may be able to explore areas that a larger character cannot reach and escape from situations which a larger character may find inescapable. (Again this is found in the ["Combat: Space in combat"](04-combat.md#space-in-combat) section)

Likewise, weight increases proportionally to volume, so larger entities are a lot heavier, usually x8 for each size category. So if a dainty human waif might weigh 100lb, the pony/horse she rides (one size category larger) may easily be 800lb. This means that large entities should be weary of the structural integrity of the ground they tread.

___
#### HiT, strength, carrying capacity

Larger entities are bigger targets, and have more of themselves to move, so they do not dodge as easily. Thus they suffer a penalty to DEX saves and "evasion", but gain a bonus to STR saves and "armour". It should be noted that the penalty from small size never reduces the "armour" bonus below 0.

Likewise carrying capacity increases with size, but less(!) than the weight of equipment, arms and armour. (See the ["Size rules tables"](#size-rules-table)).

___
#### Environmental Effects

Entities larger than "medium" take more damage when flying in stormy weather (["Movement and Exploration: Local and Global Movement"](03-movement-exploration.md#local-and-global-movement-1)) or when hitting the ground at the end of a fall (["Movement and Exploration: Falling"](03-movement-exploration.md#falling)). This generally results from the fact that while a larger body is sturdier than a small one, it is usually *less sturdy for its size*.

___
### Senses

An entity is assumed by default to have the senses of sight and hearing. Other basic, natural senses include smell, touch and taste, but not all entities possess these senses. For example an incorporeal entity might not have touch, an undead skeleton might not have taste. In general [mortals](10-conditions-types.md#mortals) have all five senses unless stated otherwise.

In addition an entity might have the following "special" senses that act like sight in many ways but detect something other than normally visible light:

- [Blind Sight](06-abilities.md#blind-sight-i-vi)
- [Heat Sense](06-abilities.md#heat-sense-i-v)
- [Life Sense](06-abilities.md#life-sense-i-vi)
- [Truesight](06-abilities.md#truesight-i-vi)

[Tremor Sense](06-abilities.md#tremor-sense-i-vi) specifically detects vibrations, hence allowing an entity to detect movement, amongst other things, but not being sufficient for targeted attacks without penalties.

In addition the following ability specifically improves the sense of sight.

- [Low Light Vision](06-abilities.md#low-light-vision)

In addition the following ability improves hearing, sight or smell (optionally it may be used for taste or touch, but this is not considered to be of advantage in any normal game).

- [Keen Senses](06-abilities.md#keen-senses-i-iii)

___
#### Sight

Sight is the ability to see. An entity with sight can detect and distinguish shapes that it can draw a straight line to, that is not blocked by opaque objects (line of sight). In addition it can often distinguish considerable details such as colour (if it has colour vision) or texture. This ability can only be used if there is a considerable amount of light, eg outside in daytime, or in a well lit indoor space.

Entities with sight may then make an ["observe"](05-skills.md#observe) roll to gain additional visual information.

If light levels are too low to distinguish detail (eg too low to read words on a page), eg. on a starlit/moonlit night, in a candle-lit hideout, these rolls are made at disadvantage. Likewise, all targets of ranged "targeted attacks" and melee attacks beyond the entity's normal reach are considered to be "heavily obscured". In addition ["Prospect"](05-skills.md#investigateprospect), ["Navigate"](05-skills.md#navigate) and ["Track"](05-skills.md#track) rolls are made at disadvantage in low light conditions or darkness unless the entity making them is adapted to rely on other senses or has a special sense which is applicable in that situation. All of the drawbacks of low light levels (but not complete darkness) are negated by "low light vision". Furthermore a character with low-light vision treats the area within twice the "dim light" radius of a light source as if it were dim light (if it is not otherwise illuminated). Thus if the "dim light" radius of a torch ends within 40ft, a character with "low-light vision" would see within 40ft of the torch as if it were in bright light, and between 40-80ft as if it were in dim light.

In total or near total darkness, eg in an unlit cave or catacomb, or on a moonless, cloudy night (barring torchlight), an entity with ordinary sight or even "low light vision" is ["blind"](10-conditions-types.md#conditions-in-detail). Similarly an "invisible" entity cannot be detected by ordinary sight, but the tracks it leaves might be visually detectable with a ["track"](05-skills.md#track) roll, following the normal rules for the skill.

Normal "sight" and any special sense with the word "sight" in it is considered sight. Other senses are not.

["Heat sense"](06-abilities.md#heat-sense-i-v), ["Life sense"](06-abilities.md#life-sense-i-vi), ["tremor sense"](06-abilities.md#tremor-sense-i-vi) and ["blind sight"](06-abilities.md#blind-sight-i-vi) negate some aspects of blindness, each under specific circumstances (see the specific sections for details).

["Concealment"](04-combat.md#cover-and-concealment) gives entities a chance to hide from ordinary sight, but usually not a guarantee. Likewise, light concealment grants a 1/6 miss chance, while heavy concealment provides a 2/6 miss chance. Full concealment gives a 4/6 miss chance for close (melee) attacks and 5/6 miss chance for ranged attacks (blindness/invisibility gives full concealment).

Special senses may negate conventional concealment. For example, heat sense allows one to see in the dark, and "tremor sense" can even detect targets behind solid objects. However, they may suffer from strange forms of concealment. For example, "heat sense" might be useless if the ambient temperature is equal to the body temperature of that which one is looking for. Likewise, it may be possible to hide from "tremor sense" in locales with a lot of noise or other vibrations.

___
#### Hearing

Hearing is the ability to hear. An entity with hearing can detect certain vibrations (sound) and interpret them to gain information about the approximate of things and entities and gain some information about their properties. Hearing does not require a straight, unimpeded line between the entity and the source of the sound, however it does require the source to be located in contiguous gaseous, liquid or solid medium. Sound does not travel in a vacuum. 

Hearing can be used, with an ["observe"](skills#observe) roll, to locate the square where the source of the sound is located if it is within 100ft, otherwise, the direction can be determined, but the distance can only be determined to "less than 200ft", "less than 300ft", etc. 

Terrestrial and flying entities have disadvantage on hearing based ["Observe"](05-skills.md#observe) and ["Track"](05-skills.md#track) rolls in water. Aquatic entities have disadvantage on these rolls out of water. Likewise, an intervening solid barrier between the entity and source of sound, causes these rolls to be made at disadvantage.

___
#### Smell

Smell is the ability to detect scents. An entity with scent can detect and identify material emanations, such as aromatic oils, sweat, and so on. Scents are generally blocked if there is no path through air, space or water for the emanations to travel between their source and detecting entity.

Smell cannot be used to detect location of a target, but can be used to discern the presence/absence of otherwise concealed targets, to identify them and for tracking, investigating and prospecting.

___
## Tables

#### Level parameters

|Level|Base|Total SP/MP dice|Max Skill ranks|
|-|-|-|-|
|1|1|5|1|
|2|1|8|1|
|3|1|11|2|
|4|1|14|2|
|5|1|17|3|
|6|2|20|3|
|7|2|23|4|
|8|2|26|4|
|9|2|29|5|
|10|2|32|5|
|11|3|35|6|
|12|3|38|6|
|13|3|41|7|
|14|3|44|7|
|15|3|47|8|
|16|4|50|8|
|17|4|53|9|
|18|4|56|9|
|19|4|59|10|
|20|4|62|10|

___
#### Nat vs SP dice and Sup vs MP dice

Nat vs SP dice and Sup vs MP dice are exactly the same. Therefore only one table needs to be given. Here we give Nat vs SP dice, but the numbers for Sup vs MP dice is the same.

|SP dice| Nat|
|-|-|
|1-6|1|
|7-12|2|
|13-18|3|
|19-24|4|
|25-30|5|
|31-36|6|
|37-42|7|
|43-48|8|
|49-54|9|
|55-60|10|
|61-62|11|

___
#### NAP from Base and Nat

This table provides a quick lookup for Nat + Base. (Sup + Base is **exactly** the same)

||Base|1|2|3|4|
|-|-|-|-|-|-|
|Nat||||||
|1||2|3|4|5|
|2||3|4|5|6|
|3||4|5|6|7|
|4||5|6|7|8|
|5||6|7|8|9|
|6||7|8|9|10|
|7||8|9|10|11|
|8||9|10|11|12|
|9||10|11|12|13|
|10||11|12|13|14|
|11||12|13|14|15|

___
#### Size rules table

There are 8 size categories in the game: [diminutive, tiny, small, medium, large, huge, gargantuan, colossal].

As this is a human-centric game, probably designed by a human, "medium", the standard size, is about human sized. Size affects how much space an entity takes up, how much it can lift and carry, its reach, how well it dodges, how thick its defences are, and often how much it must consume to survive. The following table describes how size affects a character.

**NB**: Size modifier to evasion also applies to certain Dex based skills such as "stealth".
**NB2**: A Reach of 0ft means that the entity must occupy the same 5ft square/cube/hex as the target of its melee attack.

|Size|Space (ft)|Evasion|Armour|Dex Save|Str Save|Carrying capacity|Equipment Weight|Reach|
|-|-|-|-|-|-|-|-|-|
|Diminutive|5/8|+3|-3[2]|+3|-3|x1/8|x1/16|-|
|Tiny|5/4|+2|-2[2]|+2|-2|x1/4|x1/8|-|
|Small|5/2|+1|-1[2]|+1|-1|x1/2|x1/4|5ft|
|Medium|5|0|0|0|0|x1|1|5ft|
|Large|10|-1|+1|-1|+1|x2|x3|5ft(long[1])|
|Huge|20|-2|+2|-2|+2|x4|x16|10ft|
|Gargantuan|40|-3|+3|-3|+3|x8|x64|15ft|
|Colossal|80|-4|+4|-4|+4|x16|x256|20ft|

1. Applies the "long" property to all weapons of "large" size category it wields. All "large" size category that already have the "long" property lose it and instead add 5ft to their reach. (See ["Combat: Range and Reach"](04-combat.md#range-and-reach))
2. The armour penalty on entities of size "small" and smaller applies only the armour of entities that have armour. It can never take the natural armour bonus to HiT below zero.
3. Some basic combat manoeuvres also suffer bonuses or penalties based on size difference (see ["Basic Martial Manoeuvres"](04-combat.md#basic-martial-manoeuvres)).

___
#### Dice size rules
This applies mostly to weapon attacks, but may also apply to adjustments to poison based damage based on dose at the group's discretion. The increase in damage by larger weapons, and decrease in damage by smaller weapons is reflected by increase and decrease in the size/number of damage dice used.

There are two progressions of dice size/count with weapon size/dose, the D2 and the D3 progression. All standard size-dependant transitions can be found here. Dice combos not in these transitions do not change with weapon size. The transitions upwards look like this:

**D2:** 0 -> 1 -> 1d2 -> **1d4** -> **1d6** -> **1d10** -> **2d6** -> **2d10** -> 3d10 -> 4d12 -> 6d12  -> 8d12.

**D3:** 1d2[1] <- 1d3[2] -> 1d5[2] -> **1d8** -> **1d12** -> **2d8** -> **2d12** -> 3d12 -> 5d12 -> 7d12

1. This transition is only ever applied for the downwards size transition from D3 and never for the size upwards size transition from D2.
2. D3 and D5 are "virtual dice" obtained by dividing the result on a D6 or D10, respectively, by two.

Downwards size transitions are just upwards size transitions in reverse with the exception of 1d2 <- 1d3 transition, which is only ever applied downwards (decrease of weapon size). So if a "diminutive" entity deals 1d2 damage, if it is magically grown to "tiny", it will deal "1d4". However, if we know that the weapon it uses is a mace, which uses 1d8 at "medium", and 1d2 at "diminutive" then looking at the size chart, and using downwards size transitions, we can determine that at "tiny" size it should deal "1d3".

Typically we derive weapon damage for entities that are not medium from the dice of the medium sized weapon. For example, Bob the pixie is "tiny" and uses a greatsword (2d6 damage at medium). The first size transformation to small from 2d6 gives us 1d10, and then the second from 1d10 gives us 1d6. Thus Bob's greatsword deals 1d6 damage before applying modifiers.

Lastly, only damage from [basic combat manoeuvres](04-combat.md#basic-martial-manoeuvres) scales in this manner. Damage from abilities and spells is not affected by the size of the entity wielding it. Unarmed strikes count as a weapon.

__The Dice Size Rules Table:__ The first cell of each row shows the dice used by a weapon at "medium" size. Reading across the row then gives the damage the same weapon would do at each size category.

|Original|Diminutive|Tiny|Small|**Medium**|Large|Huge|Gargantuan|Colossal|
|--------|----------|----|-----|----------|-----|----|----------|--------|
|"1D1"   |0         |0   |0    |**1**     |1d2  |1d4 |1d6       |1d10    |
|"1D4"   |0         |1   |1d2  |**1d4**   |1d6  |1d10|2d6       |2d10    |
|"1D6"   |1         |1d2 |1d4  |**1d6**   |1d10 |2d6 |2d10      |3d10    |
|"1D8"   |1d2       |1d3 |1d5  |**1d8**   |1d12 |2d8 |2d12      |3d12    |
|"1D10"  |1d2       |1d4 |1d6  |**1d10**  |2d6  |2d10|3d10      |4d12    |
|"1D12"  |1d3       |1d5 |1d8  |**1d12**  |2d8  |2d12|3d12      |5d12    |
|"2D6"   |1d4       |1d6 |1d10 |**2d6**   |2d10 |3d10|4d12      |6d12    |
|"2D8"   |1d5       |1d8 |1d12 |**2d8**   |2d12 |3d12|5d12      |7d12    |
|"2D10"  |1d6       |1d10|2d6  |**2d10**  |3d10 |4d12|6d12      |8d12    |
|"2D12"  |1d8       |1d12|2d8  |**2d12**  |3d12 |5d12|7d12      |9d12    |

NB: There can never be multiple of dice sizes smaller than D6 rolled for weapon damage outside of critical hits.

___
## Version

0.0.21
