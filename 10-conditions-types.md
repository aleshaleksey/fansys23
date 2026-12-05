# Conditions and Types

1. [Natural and supernatural origins](#natural-and-supernatural-origins)
    - [Natural and Supernatural damage and abilities](#natural-and-supernatural-damage-and-abilities)
    - [Mundane, magical and spiritual weapons](#mundane-magical-and-spiritual-weapons)
2. [Damage types](#damage-types)
    - [Damage type list](#damage-type-list)
    - [Physical damage](#physical-damage)
      - [Piercing](#piercing)
      - [Slashing](#slashing)
      - [Percussive](#percussive)
      - [Shear](#shear)
      - [Pressure](#pressure)
    - [Biological damage](#biological-damage)
      - [Poison](#poison)
      - [Necrotic](#necrotic)
    - [Energy/elemental damage](#energyelemental-damage)
      - [Heat (Fire)](#heat-fire)
      - [Cold (Ice)](#cold-ice)
      - [Electricity (Lightning)](#electricity-lightning)
      - [Light](#light)
    - [Esoteric damage](#esoteric-damage)
      - [Divine](#divine)
      - [Entropic](#entropic)
      - [Profane](#profane)
    - [Damage rankings](#damage-rankings)
3. [Entity types](#entity-types)
4. [Detailed entity descriptions](#detailed-entity-descriptions)
    - [Mortals](#mortals)
        - [Plants](#plants)
        - [Beasts](#beasts)
        - [Humanoids](#humanoids)
        - [Dragons](#dragons)
        - [Monsters](#monsters)
    - [Constructs](#constructs)
        - [Robots](#robots)
        - [Golems](#golems)
    - [Spiritual](#spiritual)
        - [Elementals](#elementals)
        - [Fey](#fey)
        - [Spirits](#spirits)
    - [Divine](#divine-1)
        - [Angels](#angels)
        - [Glitches](#glitches)
        - [Divinities](#divinities)
    - [Profane](#profane-1)
        - [Fiends](#fiends)
        - [Undead](#undead)
5. [Conditions and states](#conditions-and-states)
    - [Disabled States](#disabled-states)
    - [Condition Table](#condition-table)
    - [Conditions in detail](#conditions-in-detail)


___
## Natural and supernatural origins

Most entities and phenomena in the game are classified as **natural**/**mundane** (Nat) or **supernatural** (Sup). "Natural" implies that it generally obeys the laws of logic, mathematics, physics and other natural laws. "Supernatural" implies the fantastic, which might not obey those laws (although it must obey game mechanics, so it clearly obeys some form of logic). A normal house is "natural"/"mundane", but a house possessed by a hungry demon is most certainly "supernatural" (at least until someone gets rid of the demon). The "supernatural" includes gods, spirits, magic, most monsters and many other phenomena.

Often supernatural entities are not affected by "natural" attacks, or have a resistance to them and have abilities that defy reason and bypass mundane, "natural" defences.

Most characters are fundamentally "natural", but possesses some "supernatural" abilities and traits. This is an important factor both in building a character and playing it.

___
### Natural and Supernatural damage and abilities

Damage can be either "natural" or "supernatural". Natural damage first affects the target's SP, being at least partially absorbed, before affecting HP. It generally affects the physical form. Supernatural damage is first buffered, at least in part, by an entity's MP, before affecting HP. It affects an entity's essence or spirit. Thus if an entity takes 10 "fire"[Sup] damage, the first, say, 7 points may be absorbed by MP, with the remaining 3 points doing HP damage. The exact calculation for maximum natural damage absorbed by SP is [CON + 2 x SP dice total], and is symmetrical for MP and supernatural damage ([CHA + 2 x MP dice total]). See the ["Resource Pools"](02-base-rules.md#resource-pools) section for details.

Damage caused by mundane or martial abilities is "natural" damage in most cases, with the exception of ["spirit strike"](06-abilities.md#spirit-strike). Damage caused by magic, spells and other supernatural abilities is usually supernatural, but [physical damage](#physical-damage) from spells is still "natural".

["Estoric damage"](#esoteric-damage) bypasses both MP and SP, and attacks HP directly. Entities that possess abilities that inflict these types of damage are extremely dangerous.

Natural abilities are fuelled by SP dice. Supernatural damage is fuelled by MP dice.

___
### Resistance to damage and conditions

This is covered in depth in ["Combat: Damage and Death"](04-combat.md#damage-and-death). In short, resistance to a type of damage means that an entity takes half the damage from that type (rounded down). Damage vulnerability means it takes the full damage and then takes half the damage again (in short x1.5).

Resistance to a condition means the entity has advantage on the saves vs a condition. Vulnerability means it has disadvantage on the save. Resistance to a condition also means that ["crit condition roll"](#conditions-by-damage-type) is only applied on the roll of a 4 or higher.

Immunity to a damage type or condition means the entity is not affected by it.

___
### Damage over time

Damage over time is defined in the ["Combat: Damage and effects over time"](04-combat.md#damage-and-effects-over-time) section.

___

## HP damage and conditions

When an entity loses HP due to damage, it risks acquiring a condition. This rule is covered in [Chapter 4: HP damage and conditions](04-combat.md#hp-damage-and-conditions).

___
### Mundane, magical and spiritual weapons

Weapons can be mundane, magical or spiritual.

- A mundane weapon deals "physical"[Nat] damage, attacking SP and then HP.
- A magical weapon deals "physical"[Nat] damage, attacking SP and then HP. It might, on occasion, overcome resistance, but not immunity to physical damage. These weapons are useful for fighting monsters and dragons and should be rare and expensive in any sane setting.
- A spiritual weapon may (or may not) appear ordinary, but deals supernatural damage and therefore attacks MP instead of SP. As a result:
  - Spiritual weapons affect incorporeal entities.
  - Spiritual weapons overcome resistance to physical damage and deal damage to entities with immunity to physical damage as if they were instead resistant to physical damage.

___
## Damage types

Attacks and various harmful effects cause injury and death to combatants, or destruction of structures and equipment (amongst other things). Punches, cuts, punctures, burns, poisoning, frostbite, and electrocution are all damaging, but this damage affects different entities differently and has different side effects (conditions).

All damage types have associated conditions. If an entity takes HP damage, it risks acquiring such a condition (see above "HP damage and conditions").

___
### Damage type list

- **Physical** (Nat)
  - Slashing
  - Piercing
  - Percussive
  - Shear
  - Pressure
- **Biological** (Nat or Sup)
  - Poison
  - Necrotic
- **Corrosive** (Nat or Sup)
- **Energy** (Nat or Sup)
  - Heat (fire)
  - Cold (ice)
  - Electricity (lightning)
  - Light
- **Esoteric** (Sup)
  - Divine
  - Entropic
  - Profane

___
### Physical damage

Physical damage destroys the physical structure of a target by direct application of physical force. Weapon damage is almost always physical damage. Entities without a physical form are ALWAYS immune to physical damage. Entities with a supernatural form may also be immune to physical damage (eg spirits).

Physical damage, is generally considered "natural", even if it is caused by most [spells](07-magic-and-spellcasting.md#spells).

___
#### Piercing
Piercing damage is typically caused by sharp teeth, piercing weapons and projectiles. It involves the concentration of force at a small point (pressure), which results in deep penetration of the target along a line. Soft targets with and without a hard shell are typically susceptible to this kind of damage.

**Associated Conditions:** ["bleeding"](#bleedingwilting).

___
#### Slashing
Slashing damage is typically caused by bladed weapons or sharp claws. It involves the physical splitting of two parts of a target by application of concentrated force along a plane (a cut). Soft targets are particularly susceptible to slashing damage.

**Associated Conditions:** ["bleeding"](#bleedingwilting) ["crippled"](#crippled).

___
#### Percussive
Percussive damage is typically caused by heavy objects with a lot of momentum. It involves the rapid transfer of physical force over a large area, causing brittle materials to break, and pressure-sensitive materials to rupture. Targets of a brittle material are particularly susceptible to this damage type.

**Associated Conditions:** ["crippled"](#crippled), ["prone"](#prone).

___
#### Shear
Shear damage is caused when a target is torn apart, for example by a bear's claws. Targets of low tensile materials, such as humanoids and animals are particularly susceptible to this damage type.

**Associated Conditions:** ["crippled"](#crippled), ["bleeding"](#bleedingwilting).

___
#### Pressure
Pressure damaged is usually caused by shock waves and special techniques designed to transfer force deep into a target. Much like percussive damage it ruptures pressure sensitive internal structures and can fracture very brittle materials. Targets with internal organs are particularly susceptible to this form of damage.

**Associated Conditions:** ["stunned"](#stunned), ["frightened"](#frightened), ["prone"](#prone), ["incapacitated"](#incapacitated).

___
### Biological damage

Destroys the biological structure or physiological function of plants, animals, humanoids, monsters and dragons. Entities without a physical form, biological structure or functioning physiology are generally immune to this kind of damage (eg, skeletons, constructs).

___
#### Poison
Poison damage is caused by substances and energies that directly interfere with biological function, often with grizzly and devastating effects. Poisons always cause the "poisoned" condition, but can also cause any S class condition, and most other conditions. Outside of esoteric damage, it is the single most dangerous form of damage to humanoids and animals (just ask the giant scorpion).

**Associated Conditions:** ["Poisoned"](#poisoned).

___
#### Necrotic
Necrotic damage is caused by substances and energies that destroy biological structures, often causing grizzly conditions. This damage type can affect corporeal undead since they have a biological body.

**Associated Conditions:** ["bleeding"](#bleedingwilting), ["diseased"](#diseased), ["blinded"](#blinded), ["crippled"](#crippled)

___
### Energy/elemental damage

Energy damage is caused by various forms of energy and can affect anything with a physical form. Energies of a supernatural source can affect incorporeal entities.

___
#### Heat (fire)
Fire damage is caused by the heating of a material, and its subsequent oxidation, which causes it to become too frail to maintain its form and function (at least "natural" fire does). "Supernatural" fire burns away the essence. This damage is particularly effective against biological and flammable targets. Heat also tends to travel "upwards" and should not be underestimated! Being on fire and fire damage over time is detailed in ["Movement and Exploration: Fire damage and being on fire"](03-movement-exploration.md#fire-damage-and-being-on-fire).

**Associated Conditions:** ["incapacitated"](#incapacitated) (pain), ["blinded"](#blinded) (permanent).

**Special**: Flammable materials ignite[1] when dealt at least 2 damage dice of heat damage. Highly flammable materials ignite when dealt any heat damage

1. An entity that is on fire takes fire damage at the start of each of its turns unless it takes immediate measures to ameliorate its situation. Usually this is 1d8 damage per round, but can be more for larger entities (see ["Movement and Exploration: Being on fire"](03-movement-exploration.md#being-on-fire)).

___
#### Cold (ice)
Cold damage is caused by cooling (often rapid) of the target, often causing it to lose physical function, become brittle, freeze and potentially break. It is particularly dangerous to constructs and mortals, while being less damaging to structures than fire or lighting, thus being a favourite of mages in most civilisations.

**Associated Conditions:** ["immobilised"](#immobilised) (frozen), ["incapacitated"](#incapacitated) (hypothermia).

___
#### Electricity (lightning)
Lightning damage is caused by a rapid flow of charge through a target which generally causes internal heat-like damage and particularly damages nerves and control systems. Supernatural lightning is often used by divine beings. Lightning is particularly effective against mortals and constructs. Lightning can set fire to flammable materials.

**Associated Conditions:** ["paralysed"](#paralysed), ["immobilised"](#immobilised), ["incapacitated"](#incapacitated), ["stunned"](#stunned).


**Special**:

- Flammable materials ignite when dealt at least 3 damage dice of lightning damage. Highly flammable materials ignite when dealt any lightning damage.
- For every 2 dice of lightning damage taken, mortals and robots take one point of HP damage.

___
#### Light
Light damage can be caused by intense light, which can ablate both surface and deep layers of an entity. Natural light is often effective against monsters and undead. Supernatural light is particularly effective against spiritual and profane beings.

**Associated Conditions:** ["frightened"](#frightened), ["blinded"](#blinded), ["catatonic"](#catatonic), ["incapacitated"](#incapacitated).

**Special**: Profane beings and spirits take one point of HP damage for every 2 dice of light damage taken.

___
### Esoteric damage 

Esoteric damage is usually caused by supernatural beings of considerable power, usually divine beings. It typically affects either the spirit or essence of an entity. Esoteric damage cannot exist in a world without the "supernatural". These three damage types are particularly dangerous because they ignore the SP and MP of entities that are not divine.

___
#### Divine
Divine damage directly eliminates a target's spiritual essence. Profane beings and mortals are particularly vulnerable to it. Beware the wrath of the gods.

**Associated Conditions:** ["catatonic"](#catatonic), ["immobilised"](#immobilised), ["incapacitated"](#incapacitated), ["aphonia"](#aphonic), ["blinded"](#blinded), ["frightened"](#frightened).

**Special**:

- As with other Esoteric damage, divine damage ignores SP and MP of entities other than divine entities.
- Divine damage is caused only by high level abilities and powerful entities. Healing spells also cause divine damage, but only to undead.

___
#### Entropic
Entropic damage prevents the laws of creation from functioning, causing physical targets to disintegrate or mutate horribly, while spiritual targets are rendered down to pure chaos.

**Associated Conditions:** ["crippled"](#crippled), ["incapacitated"](#incapacitated), ["bleeding"](#bleedingwilting).

**Special**:

- Entropic damage ignores SP and MP of ALL entities.
- Entropic damage is caused only by high level abilities and powerful entities.

___
#### Profane
Profane damage is caused **exclusively** by profane entities. It is the destruction of goodness and vital energies, as well as the draining of spiritual energy.

**Associated Conditions:** ["bleeding""](#bleedingwilting), ["immobilised"](#immobilised), ["restrained"](#restrained), ["aphonia"](#aphonic), ["frightened"](#frightened), ["charmed"](#charmed).

**Special**: 

- Profane damage ignores SP and MP of all entities except profane entities.
- Profane damage is caused only by high level abilities and powerful entities.

___
### Damage rankings

Not all damage types were created equal. This is intentional. Easily "obtained" damage types have more counter measures than "rare", "dangerous" or "expensive" damage types. In return the lower class damage types are more easily available, cheaper, and generally have a greater "magnitude".

- Divine (S Class)
- Entropic (S Class)
- Profane (S Class)
- Corrosive (A Class)
- Electricity (A Class) 
- Light (A Class)
- Cold (B Class)
- Heat (B Class)
- Necrotic (B Class)
- Poison (B Class)
- Pressure (B Class)
- Percussive (C Class)
- Piercing (C Class)
- Shear (C Class)
- Slashing (C Class)

___
## Entity types

All entities fall into one of five types.

1. [**Mortals**](#mortals)
2. [**Constructs**](#constructs)
3. [**Spirits**](#spiritual)
4. [**Profane**](#profane-1)
5. [**Divine**](#divine-1)

Mortals and constructs might either be natural or supernatural, but spirits, profane and divine beings are always supernatural. The category that a being belongs to determines many of its traits, abilities and limitations. For example, all mortals breath (limitation). All, or almost all, spiritual beings are immune to physical damage. Profane beings do not breath or age.

In addition each category of entity has at least 2 subcategories. For example, a construct can be "natural", in which case it is a robot, or it can be "supernatural", in which case it is a golem. The exact properties are detailed below.

___
### Detailed entity descriptions

#### Mortals

Mortals are the most common entities in the material world. Mortals have a physical form, limited lifespan and age by necessity. They need to breathe, drink, eat. Mortals take 1 point of HP damage for every 2 dice of lightning damage they are dealt.

#### Plants
Plants are the the most common mortals. Plants are generally stationary (no movement speed) and generate organic mass by using water and minerals from the earth they grow in, and energy from sunlight. Some plants, however prey on other creatures.

- Plants do not sleep.
- Immunities: "frightened", "blinded", "stunned", "catatonic" and "paralysed".

#### Beasts
Beasts are mobile mortals with an INT below 5. They consume other mortals to live.

- Beasts need to sleep.

#### Humanoids
Humanoids are bipedal animals with an INT of 5 and above.

- Humanoids need to sleep.

#### Dragons
Dragons look like reptiles but are not. These are supernatural entities with 6 or more limbs (of which 2 or more typically wings) and scales. They have an INT of at least 10. Dragons typically have obscenely long lifespans and possess the following characteristic features:

- A dragon's eye can see through illusions.
- Dragons have an "elemental" organ, which allows them to exhale energy, typically fire.
- Dragons need sleep.
- Dragons are an apex lifeform and as such are immune to fear.
- Dragons are immune to one element.
- Dragons are resistant to "slashing", "shear" and "percussive" damage.

#### Monsters
Monsters are mortals that do not fit in other categories. Some resemble animals, but are far more intelligent. Some resemble humanoids, but are not. Many are supernatural. They have no unifying trait, but tend to be dangerous to humanoids.

___
### Constructs

Constructs are life-like devices that are capable of movement and are generally made of minerals or metals. They are sometimes called "living dolls", although this term is not strictly correct. Constructs do not reproduce, breathe, drink, eat, sleep or age (unless they are made from mortals).

#### Robots
Robots are "natural" constructs, typically made by mortals. In the worlds where they exist, they are the height of non-magical artifice. Since they are merely complex machines, robots lack a spirit and thus have no Cha. Robots that are capable of emulating emotion use INT for Cha rolls. A robot that gains a spirit becomes a golem.

- Robots are immune to: "Frightened", "charmed", "surprise", "diseased", "poisoned", "bleeding", "incapacitated" and "dying".
- Robots are resistant to "physical" damage.
- Robots take 1 point of HP damage for every 2 dice of lightning damage that is dealt to them.

#### Golems
Golems are "supernatural" constructs. Typically they are created for tasks which mortals cannot accomplish because of frailness or limited lifespan. Golems typically continue to carry out these tasks long after their creators pass on.

- Golems are immune to: "Frightened", "charmed", "surprise", "diseased", "poisoned", "bleeding", "stunned" "incapacitated", "catatonic" and "dying".
- Golems are at least resistant to "physical" damage and all "energy"[Nat] damage.

___
### Spiritual

Spiritual entities are those for which the spirit is the main form and the physical form is a decoration rather than a necessity. Spiritual entities do not sleep or age, although they may need to breathe, drink and eat.

- Spiritual entities are immune to "physical" damage, as their physical form is either unnecessary or not "real".
- Spiritual beings are immune to "stunned", "immobilised", "crippled", "bleeding", "poisoned", and "paralysed".

#### Elementals
Elementals are spirits of metaphysical elements of "air", "water", "fire", "earth" (although others might exist). Elementals attract the material of their element to them, giving the appearance of a physical form. However, the elemental does not require this  "body", and attacking it does not damage the elemental. In many worlds they are thought to be part of the mechanisms of creation. Elementals do not breathe, drink or eat.

- An elemental in its element regenerates a number of MP and SP equal to at least its "base" (and often more) at the start of its turn.
- An elemental is immune to "restrained", "surprised", "helpless" and "dying" in its element.

#### Fey
Fey are spirits paradoxically associated with the natural world. Most move between the material world and whatever immaterial realms may be adjacent to it.

- Fey are immune to "charm", "aphonia" and "deafened".
- All fey have at least one ability that causes "frightened" or "charmed".
- Most fey have a "blink" speed.

#### Spirits
Spirits are spiritual beings that do not fall into either of the above categories. A mortal's soul is said to become a spirit when it loses its body.

___
### Divine

Divine entities are those that are involved in some way in the creation or maintenance of creation, or are a manifestation of a law, concept or process of creation. Divine entities are typically incredibly powerful by the standards of mortals, and some are worshipped as gods. Divine entities do not need to breath, drink, eat, or sleep, but are often capable of doing so. They do not age.

- Divine entities are immune to all "natural" damage and resistant to "divine" damage.
- They are immune to "surprised", "charmed", "frightened", "stunned" and "dying".

#### Angels
Angels are the creations of gods, or manifestations of creation itself. They are generally created as messengers and observers, but also occasionally to enforce the will of their creator. Not all angels have free will (Cha). Not all angels align with the typical human understanding of "good" (especially the messengers of dark gods).

- All angels have ["Truesight"](06-abilities.md#truesight-i-vi), and can discern truth from lies.
- Angels takes 1HP damage whenever they lie. Some are incapable of lying.
- Angels are immune to "light" damage and vulnerable to "profane" damage.
- Angels have advantage on attacks against "Profanes".

#### Glitches
Glitches or aberrations, are flaws or inconsistencies in creation made manifest.

- Glitches are immune to "divine" damage and resistant to "profane" damage.
- Glitches heal 1HP when they are hit with an attack or ability that deals "divine" damage.
- Glitches have at least one ability that causes "entropic" damage.
- Glitches generally take on a form which is biologically, and often physically impossible.

#### Divinities
Other divines are often gods or manifestations of creation. Divines can only be destroyed by "entropic" damage. A divine that reaches minus its HP total from any other type of damage dissipates and reforms somewhere else at another time (possible "here" and "now" if it happens to be sufficiently powerful).

- All divines have "Truesight", and can discern truth from lies.
- Divines are immune to "divine" damage and vulnerable to "entropic" damage.
- Divines are immune to "prone", "stunned", "blinded", "deafened" and "aphonic".

___
### Profane

Profane beings are those that have been cursed by creation and whose nature drives them to destroy or oppose it. Profane beings do not breath or age, although some sleep, eat and drink.

- Profane entities have vulnerability to "divine" damage and immunity to "disease" and "poison".
- Profane entities have resistance to "physical" damage.
- They also have immunity to "dying".

#### Fiends
Fiends are entities opposed to creation or mortal-kind. In realms where they exist, devils and demons are fiends. Sometimes divine entities fall and become fiends. Fiends that do not reach minus their total HP from "divine" damage will be reborn elsewhere, at another time (hence cycles of dark lord and heroes).

- Fiends are resistant to "fire", "ice" and are vulnerable to supernatural light.

#### Undead
Undead are the bodies or souls of deceased mortals that refuse to rest.

- Undead are immune to "stunned", "charmed", "frightened" and "paralysed".
- Undead are vulnerable to supernatural light.

---
## Conditions and states
Entities can be affected by a number of conditions, most of them bad. Conditions are classified in S to C class based on how much trouble an entity is in if it is afflicted by it. This starts from deadly peril (S) to mildly inconvenient (C). Of course, this classification is, by definition, somewhat situational.

In addition a condition affects a being for a given duration, which is usually determined by the skill, ability, poison, disease, or phenomenon that causes it. If the rules do not explicitly state the duration of a condition, it is assumed to apply for the "usual" duration, which is defined in the table below.

___
### Disabled states
An entity afflicted by conditions that make it unable to engage in combat or other activities is considered **"disabled"**. This is a useful catch all. These conditions are: "dying", "helpless", "paralysed", "unconscious", "catatonic", "immobilised" or "stunned".

___
### Condition Table

|Condition    |Rank|Usual Duration           |
|-------------|----|-------------------------|
|Doomed       |S   |Until dead               |
|Dominated    |S   |1 hour                   |
|Dying        |S   |Until dead or stabilised |
|Helpless     |S   |Until changed            |
|Paralysed    |S   |1 month                  |
|Possessed    |S   |Permanent                |
|Catatonic    |A   |1 hour                   |
|Immobilised  |A   |Until freed              |
|Incapacitated|A   |1 hour                   |
|Stunned      |A   |1 round                  |
|Bleeding     |B   |1 hour                   |
|Blinded      |B   |1 day                    |
|Crippled     |B   |1 month                  |
|Charmed      |B   |1 hour                   |
|Restrained   |B   |Until freed              |
|Surprised    |B   |Until start of next round|
|Frightened   |B   |1 minute                 |
|Aphonic      |C   |1 day                    |
|Deafened     |C   |1 day                    |
|Glowing      |C   |1 minute                 |
|Grappled     |C   |Until freed              |
|Inaudible    |C   |1 minute                 |
|Invisible    |C   |1 minute                 |
|Prone        |C   |Until it stands          |
|Diseased     |C   |1 week                   |
|Poisoned     |C   |1 day                    |

Some conditions are curable using a ["heal"](05-skills.md#heal) roll (eg bleeding, poisoned, diseased). For certain other conditions (namely paralysed, catatonic, incapacitated, blinded, crippled and deafened) recovery may take half the time if a character is given long term care (see the heal skill) for the entire duration.

Most conditions are cured by the ["cure" spell](08-spell-list.md#cure) cast at the appropriate level.

___
### Conditions in detail
#### Doomed
This entity is doomed to die. It looses 1 HP per round and this cannot be prevented by ANY means. The following applies also applies:

- It has disadvantage on all skill and stat rolls.
- It has advantage to all saving throws.
- It has advantage to all attack rolls.
- Its base movement speed is halved.
- It cannot take reactions.
- Every time it takes a "move", "main" or "secondary" action it loses 1 HP.
- Every time it takes a "run", "sprint" or "full round action" it loses 2 HP.
- As a "dying" entity, a doomed entity dies when it reaches minus its total HP (or, if higher, CON score).

___
#### Dying
This entity cannot do anything other than make CON saves (threshold = 20) or lose 1 HP per round. It usually suffers from most of the detriments of "Unconscious". If they reach minus their HP total, or minus their CON (CHA for incorporeal beings) if it is higher than their HP, they die. If they succeed before that, or heal at least 1 HP, they stop losing HP and become "Unconscious".

- **Special**: When an entity gains the dying condition, it may choose to instead take the "**Doomed**" status, although this is usually ill advised.

#### Unconscious
An unconscious character can make CON and CHA saves, and communicate telepathically under certain circumstances. It can take no other actions. In addition it has the following problems:

- It it can fall prone, it falls prone.
- All melee attacks against it are at advantage.
- It loses "evasion" and "shield" bonus to HiT.
- All damage bypasses SP and MP.
- It cannot cast or concentrate on spells or take any actions.
- If it is unconscious because it is asleep, it has -10 on ["observe"](05-skills.md#observe) rolls. If it is unconscious for any other reason, then it cannot properly perceive the outside world or think rationally. 

#### Helpless
A helpless character is in a condition where they cannot protect themselves. Usually they are otherwise compromised.

  - If it can fall prone, it falls prone.
  - All melee attacks against it are made at advantage.
  - It loses "evasion" and "shield" bonus to HiT.
  - All damage bypasses SP and MP.
  - It cannot make saves other than CON, CHA and WIS.
  - It cannot move or take take actions other than WIS based skill checks.
  - If it can communicate, it cannot do so "loudly" enough to gain attention from afar without an observe roll from the recipient.

#### Paralysed
A paralysed character cannot take physical actions:

- It cannot move.
- Physical melee attacks against it have advantage.
- It loses "evasion" and "shield" bonus to HiT.
- It it can fall prone, it falls prone.
- Physical ranged attacks against it have advantage (if it is prone this cancels out).
- Natural damage bypasses SP.
- It cannot make STR or DEX saves.
- It cannot use skills, attacks or cast spells that require the use of its body (including "incantations" and "kinetic components").

#### Possessed
A possessed character has an indwelling spirit that is not its own, that may subsume control of their body.

- Only an entity  with a body can be possessed.
- A body can be possessed by any number of spirits, but if the total level of the spirits exceeds twice the entity's level, the entity loses one SP die per hour (and subsequently 1 HP per hour), until the body dies.
- A possessed body acts normally, but is entirely under control of the currently active spirit and uses only the skills, abilities and CHA score of the currently active spirit.
- When a possessing entity uses the possessed body to perform an action that is against the possessed entity's nature, the possessed entity gains a chance to roll a save. They also have a chance to roll a save when they receive "light"[supernatural], "divine" or "entropic" damage.

#### Dominated
The mind of a dominated character is wholly under the control of an external force.

- A dominated entity has disadvantage on all CHA rolls.
- While the dominating entity is not actively controlling their charge, the dominated entity is considered incapacitated.
- When the dominating entity is in active control, they may act through the dominated entity, using abilities, proficiencies, skills and stats of the dominated entity.
- When a dominated entity is commanded to perform a task that is against their nature, they gain a chance to save against the domination. They also have a chance to save when they receive "divine" or "entropic" damage.

___
#### Catatonic
A catatonic character loses the will to act and cannot take actions.

- It cannot make attacks, use physical abilities or cast spells.
- It loses "evasion" and "shield" bonus to HiT.
- It cannot use skills other than those that are involved in perceiving the world.
- It cannot make "move actions".
- It has disadvantage on all saves.

#### Crippled
This character cannot use one or more limbs.

- Entities with at least one crippled limb that is used for a given mode of movement cannot "run" or "sprint", and moves at half pace. DEX saves are made at disadvantage.
  - If more than half of the limbs used for a given mode of locomotion are crippled (usually 2 for bipeds and birds, and at least 3 for quadrupeds) it cannot use that movement modality, however, even if it loses all of its movement modalities it can still "crawl" at 5ft per round.
- A crippled prehensile limbs cannot be used to hold or manipulate tools, weapons or objects and cannot be used (eg for making an attack). DEX based skill and stat rolls are made at disadvantage.
  - An entity that has all of its prehensile limbs crippled cannot make DEX based skill and stat roles or complete "kinetic" components for spells.

#### Immobilised
An immobilised character is in trouble.

- It has a movement speed of 0ft.
- It cannot make DEX or STR saves, attacks.
- It loses "evasion" and "shield" bonus to HiT.
- It cannot cast spells with kinetic components.
- Attacks against it have advantage.
- It cannot use DEX and STR based skills or abilities except some escape related skills, and even then at disadvantage.
- If an entity is immobilised due to successive successful ["grapple"](04-combat.md#basic-martial-manoeuvres) manoeuvres, it may attempt to "grapple" at disadvantage to free itself and become "restrained" instead.

#### Incapacitated
This creature cannot take actions (other than movement or communication) or reactions in combat.

- Attacks against it have advantage.

#### Stunned
A stunned character briefly loses control of their body and mind. Stun is a short term effect and ALWAYS provides a [SAVE] every round.

- It does not gain "evasion" or "shield" bonus to HiT.
- If it can fall prone, it falls prone.
- Physical attacks against it have advantage (unless the attack is ranged and the character is prone).
- It cannot make STR, DEX or CHA saves.
- It cannot use skills, attacks or cast spells that require the use of its body (including "incantations" and "kinetic" components).

___
#### Bleeding/Wilting
A bleeding character loses HP every round. A CON save, or appropriate healing can stem this effect.

#### Blinded
A blinded character cannot perceive visual input:

- It cannot use WIS based skills based on sight.
- It has disadvantage on DEX based skills.
- All targets have full concealment (4/6 miss chance for close (melee) and 5/6 miss chance for ranged) from it for the sake of targeted attacks. Ranged attacks beyond 60ft are also at disadvantage.
- It has disadvantage on WIS and DEX based saves.

#### Charmed
A charmed character cannot attack the source of its charm. It has disadvantage on WIS, CHA, INT saves vs it. In theory the charmed entity perceives its words and actions in the most favourable manner. In practice players are players.

- Charmed entities have disadvantage on deception rolls vs their charmer.
- When a charmed character is requested/commanded to perform a task that is against their nature, they gain a chance to save against the charm. They also have a chance to save when they take "divine" or "entropic" damage.

#### Frightened
A frightened character has disadvantage on targeted attacks. It must use its movement to move away from the source of its fear if it can do so without provoking an attack of opportunity or risking damage from other hazards (eg falling). In either case it cannot approach the source of its fear.

#### Restrained
A restrained character has problems. It has a movement speed of 0ft and suffers from one or more of the following:

- It cannot perform kinetic components for spells.
- It has disadvantage on physical attacks and DEX saves.
- Attacks against it have advantage.

#### Surprised
A surprised character dropped the ball. It cannot take any actions. This condition seldom exists outside of the first round of combat.

- It does not gain "evasion" or "shield" bonus to HiT.
- It cannot take any actions except reactions and the communicate action.

___
#### Aphonic
An aphonic character cannot communicate vocally (or verbally).

- This means that skills and abilities requiring speech automatically fail.
- Spells with an incantation component ALWAYS fail.
- The character cannot scream, even if they must.

#### Deafened
A deafened character cannot perceive sound. It cannot hear. It can speak only stutteringly. In order to use an ability which requires clear speech (eg casting spells with an incantation component), it must succeed a threshold=16 INT save or fail to activate the ability, wasting its action but not its SP/MP dice.

- A character's speech is not affected by the "deafened" condition if it has been deaf for longer than a month.

#### Diseased
Afflicted by a disease. The effect varies with disease (see ["Diseases"](14-poisons-and-diseases.md#diseases)).

#### Glowing
An glowing character cannot be invisible. Furthermore, observe rolls to based on sight always succeed to detect a "glowing" entity unless it is in full concealment and the concealment is opaque.

- Attacks by entities whose main sense is sight against a glowing character have advantage.

#### Grappled
A grappled character has a movement speed of 0ft.

- A grappled character that is in full concealment is instead considered to have only heavy concealment vs the grappling creature.

#### Inaudible
An inaudible character makes no sound. It can neither make sounds willingly or unwillingly.

- It cannot complete incantations or communicate verbally. If the entity makes an attempt to do so, it fails and its action is wasted.
- Rolls to detect the character based on sound ALWAYS fail.

#### Invisible
This character cannot be directly detected by visual means (aka sight). Characters are considered "blinded" in relation to invisible creatures.

#### Poisoned
Afflicted by a poison. This has the following general effects:

- The specific poison causes the effects listed in the poison table or in the description of the attack (see ["Poisons"](14-poisons-and-diseases.md#poisons)).
- If the effect of the poison is not specified in either of these places then its effect is as follows:
  - A poisoned entity's base speed is halved.
  - The entity makes all rolls at disadvantage.

#### Prone
A prone character is intimate with the ground. In most cases, a character can stand up from prone by using half of its movement (see [action table](04-combat.md#tables)). Standing up from prone [can provoke attacks of opportunity](04-combat.md#attacks-of-opportunity).

- It can only move at a crawl.
- Melee attacks have advantage against it.
- Ranged attacks have disadvantage against it.
- It has disadvantage on melee attacks.
- It has disadvantage at [STR] and [DEX] saves.
- It has advantage at skills used in hiding, but may suffer penalties to perception.
- A flying entity that is knocked prone, drops a distance equal to its flight speed and can only move at half speed on its next turn. If this drop causes it to hit the ground, it suffers all of the consequences of falling (see ["Falling"](03-movement-exploration.md#falling) section).

___
### Conditions by Damage Type

When an entity loses HP (but *NOT* MP or SP) due to a named damage type, it may gain one of the following damage types. If it meets the condition, it rolls a d6, and the condition is determined by the roll. The condition is applied for the "usual" duration defined in the ["Condition Table"](#condition-table) above.

||1|2|3|4|5|6|
|-|-|-|-|-|-|-|
|Piercing|Bleeding||Bleeding||Bleeding||
|Slashing|Bleeding|Crippled|Bleeding|Crippled|Bleeding|Crippled|
|Percussive|Prone|Crippled|Prone|Crippled|Prone|Crippled|
|Shear|Bleeding|Crippled|Bleeding|Crippled|Bleeding|Crippled|
|Pressure|Stunned|Frightened|Prone|Incapacitated|Stunned|Frightened|
|||||||||||||
|Poison|???|???|???|???|???|???|
|Necrotic|Bleeding|Disease|Blinded|Bleeding|Disease|Blinded|
|||||||||||||
|Fire|Blinded|Incapacitated|Blinded|Incapacitated|Blinded|Incapacitated|
|Cold|Incapacitated|Immobilised|Incapacitated|Immobilised|Incapacitated|Immobilised|
|Lightning|Immobilised|Paralysed|Stunned|Paralysed|Immobilised|Stunned|
|Light|Frightened|Blinded|Catatonic|Incapacitated|Frightened|Blinded|
|||||||||||||
|Divine|Blinded|Catatonic|Immobilised|Frightened|Aphonia|Incapacitated|
|Entropic|Crippled|Incapacitated|Bleeding|Crippled|Incapacitated|Bleeding|
|Profane|Bleeding|Immobilised|Restrained|Aphonia|Frightened|Charmed|
