# KidzMash — Roll Your Own Tabletop Role Playing Game!

## Purpose and working agreement

This repository supports a 60-minute KidzMash workshop in which children design, create, and playtest their own tabletop role-playing games using pencils, paper, dice, and optionally colored cubes. The deliverable is a reusable game-design toolkit, not a single prescribed RPG. Children should leave with a playable game, a handful of dice, and the ability to continue playing on the ride home or later.

Treat the existing repository as the source of truth for current implementation. Read its HTML and inspect its structure before editing. This document records the design discussions; it is not a claim that every feature has been implemented. Preserve the author's wording where practical. Discuss substantive mechanics and layout changes before imposing them. Keep language child-friendly and G-rated. No profanity. Prefer simple, independent static HTML files with embedded CSS and no unnecessary dependencies. When returning generated HTML in chat, provide the complete HTML in a code block as well as the file when possible.

## Workshop promise

Children choose how much guidance they need for each module. Possible guidance ranges from choosing examples, through fill-in-the-blank and open-ended prompts, to drawing or writing freely. These need not be four separate worksheets. A young child should be able to make a very simple game while an older child can create a more detailed system. No prior RPG experience is required. Protect time for actual playtesting within the 60-minute session.

## Repository inventory

| File | Purpose | Status from discussion |
|---|---|---|
| index.html | Responsive workshop landing page | Drafted; inspect current links |
| introduction-to-role-playing-games.html | Introduce role-playing through familiar pretend play | Drafted; latest requested change was one writing line |
| dice-pools-attributes-skills.html | Design Your Challenge & Conflict Resolution System | Drafted |
| game-mastering-challenges.html | Game Mastering: What Is a Challenge? | Drafted |
| challenge-tables.html | Probability reference tables | Drafted |
| character-creation-rules.html | Design Your Character Creation Rules | Drafted; originally delivered as character-creation.html, latest index uses this name |
| character-sheet.html | Reusable individual character sheet | Proposed filename; not finalized |

Remaining modules: creature and monster creation, world and setting creation, scenario building, broader game mastering/storytelling, playtesting and refinement. Additional reusable sheets may be appropriate. Do not assume proposed filenames exist.

The latest character creation index card is:

```html
<a class="card" href="character-creation-rules.html">
  <strong>Character Creation Rules</strong>
  <span>Decide how players create characters and assign points to their general pool, attributes, skills, and traits.</span>
</a>
```

The index uses responsive cards, approximately three across on desktop, two on tablet and one on mobile. Workshop modules appear first; Appendix & References appears afterward. Unfinished modules remain visible but shaded and non-clickable until implemented.

## Established challenge and conflict resolution mechanics

The game designer chooses a General Pool and may optionally use attributes and skills/traits. The fundamental formula is:

**General Pool + relevant Attribute points (optional) + relevant Skill or Trait points (optional) = Total dice or ability cubes.**

Example: General Pool 3 alone gives 3 dice/cubes; adding Strength 2 gives 5; adding Climbing 1 gives 6. Which attribute or skill is relevant depends on how the character approaches the challenge. The General Pool is the simplest playable foundation. Attributes and skills/traits must remain optional.

Supported resolution methods:

- D6 dice pool: each 5–6 is a success (1/3 probability per die).
- D6 alternative: each 4–6 is a success (1/2).
- D10 dice pool: each 7–10 is a success (0.4).
- D10 alternative: each 5–10 is a success (0.6).
- Colored cubes: add ability/success cubes and difficulty cubes to a bag; draw one at random. Success probability = ability cubes / (ability cubes + difficulty cubes).

For dice pools, roll the pool and compare the number of successes against the required number of successes. The probability tables cover pools 1–15 and difficulty 1–10. Dice probabilities are binomial tail probabilities P(X >= difficulty); impossible rolls are displayed as dashes. Cube tables use the ratio above and always show numeric probabilities. These table ranges are reference coverage, not mandatory game limits.

Probability color bands: >=85% very likely (green); 65–<85% likely (light green); 40–<65% moderate (yellow); 20–<40% unlikely (orange); <20% very unlikely (red).

Suggested difficulty scale: 1 common child; 2 teenager; 3 adult; 4 professional; 5 master without great difficulty; 6 master with some difficulty; 7 only a few people; 8 a few master craftsmen ever; 9 one master craftsman ever; 10+ near impossible. This is guidance, not a universal difficulty law. Avoid references to Tozlandia or fantastical beings in the scale.

### Optional attributes

Suggested names are examples, not fixed attributes. The designer can select any subset, rename them, invent their own, or use none. The discussed layout separates physical attributes on the left and mental/social attributes on the right:

| Physical | Mental/social |
|---|---|
| Strength / Might / Muscle | Intelligence / Smarts / Brains |
| Dexterity / Nimbleness / Agility | Charisma / Charm / Flair |
| Endurance / Fortitude / Resilience | Determination / Chutzpah / Guts |

Inspect the actual worksheet for the current list; earlier iterations differed. Attribute definitions and worked challenge examples belong primarily in the GM material rather than cluttering the resolution design worksheet.

Skills and traits examples: Climbing, Tracking, Sneaking, Cooking, Animal Friend. Point values are assigned during character creation, not hardcoded bonuses. The designer decides available point budgets and limits.

## Introduction to Role-Playing Games

Start with familiar pretend play: tea parties, house, food trucks, restaurants, cops and robbers, chefs, builders, grocery markets, dolls, dollhouses, Little People, dressing up, and making up stories. Children already understand the foundation of role-playing. Ask them to circle examples they have played and provide one writing line for another example.

Explain characters, world, story, challenges/rules, and Game Master. Use the disagreement example: one player says “I caught you!” and another says “No, you didn't!” Rules, dice, or other forms of chance can help resolve uncertainty. Do not imply dice are mandatory for all RPGs.

## Game Mastering: What Is a Challenge?

Preserve the author's intended definitions and principles:

- A challenge is any point during the game when you want to see if a character is able to complete the action they are trying to do, and there is a chance of success or failure.
- Based on how the character wants to approach the challenge determines how the challenge pool is made.
- The dice help determine what happens. The Game Master decides what that result means in the story.

Worked example: imagine the instructor sitting in a chair. One child trying to lift instructor and chair alone might face a difficult Strength challenge. Another proposes four people working together, demonstrating Smarts and potentially making a roll unnecessary. This is a thought experiment, not a physical lifting activity. Even an adult capable of lifting might pull a muscle: failure can be a complication rather than simply nothing happening.

GM tip: Ask “What do you try?” before deciding whether a roll is needed. Do not make every action require a roll. Broader GM material should eventually cover describing scenes, portraying other characters, unexpected decisions, and involving everyone.

## Character creation: two separate resources

### Design Your Character Creation Rules (one per game)

Characters controlled by players are the main characters of the game. A character sheet represents who they are, what they can do, what makes them special, and how they might act in different situations. Refer back to the Challenge & Conflict Resolution worksheet.

The drafted rules worksheet asks:

1. General Pool: How many points does a character start with? Does everyone start with the same amount? If not, how is it determined?
2. Optional attributes: How many points may a player assign? What are minimum and maximum starting points per attribute?
3. Optional skills and traits: How many points may a player assign? Maximum starting points per skill/trait? Does the designer provide a list, do players invent their own, or both?

Worked example: two characters each have six attribute points. Builder: Strength 4, Agility 1, Intelligence 1, Charisma 0. Inventor: Strength 0, Agility 1, Intelligence 4, Charisma 1. Neither is inherently better; they approach challenges differently. Show points using filled and empty circles. Skills example: Climbing 2, Cooking 1, Animal Friend 1 (four total). These numbers are examples only.

Health, injuries, equipment mechanics, and advancement were deliberately omitted from the first draft pending discussion. Do not automatically add a combat system or mandatory hit points.

### Individual Character Sheet (next major deliverable)

This is a separate reusable sheet, one per character. It must support the rules children already designed. Requested elements:

- Player's name and character's name, separate fields.
- Optional drawing area.
- Description of who the character is.
- General Pool numeric value.
- Optional attributes with blank names and fillable circles to represent proficiency/points.
- Optional skills and traits with blank names and fillable circles.
- Space to represent how the character acts in situations.

Proposed, not finalized: six attribute rows, six skill/trait rows, ten circles per row, personality/behavior writing area, equipment/possessions writing area. Circle and row counts are layout decisions, not game rules. Consider usability for small hands and games with different limits. Do not prepopulate fixed attribute names. A young child should be able to use only name, drawing, and General Pool.

## Remaining workshop content

- Creature & Monster Creation: support friendly, neutral, and hostile creatures/NPCs, not only combat. Consider motivations, abilities, interactions and challenge difficulty. A shopkeeper and a friendly dragon should fit the framework.
- World & Setting Creation: support fantasy, space, modern, underwater, everyday settings, and entirely invented worlds. Help children decide where adventures occur, who lives there, and what makes the world interesting.
- Scenario Building: starting situation, objective, obstacles, interesting characters, and possible outcomes. Do not script every player decision or predetermine the ending.
- Broader Game Mastering: scene description, other characters, improvisation, player agency, and when not to roll.
- Playtesting & Refinement: try the game, notice confusing rules and difficulty, ask whether everyone had fun, adjust and try again.

These are directions for discussion, not finalized specifications. The author prefers developing modules iteratively rather than generating all remaining modules at once without review.

## Visual and technical conventions

Existing worksheets use Arial/Helvetica/sans-serif, dark navy text (#17243a), muted text (#526073), light gray page background (#eef1f5), white paper, blue-gray emphasis (#e8eef7), dark blue-gray borders (#344b6a), gray section backgrounds (#f1f3f6), and white inset example/answer areas. Common borders #aab6c4 and #b9c5d3. Rounded corners around 6–9px. Optional subsections can use white cards within gray sections.

US Letter portrait: 8.5in wide, minimum 11in high, typical padding .52in .58in. Page title 22px, section heading 15px, subheading 13px, body 12px, helper text 11px. Use consistent subtitle “KidzMash: Roll your own tabletop role playing game!” Match the existing files rather than introducing a new visual identity.

Use CSS bottom borders for writing lines instead of repeated underscores. Use empty circles that can be filled with pencil. Keep sufficient space for handwriting. These are primarily printable worksheets, not a complex interactive web application. Ensure responsive screen layouts and print CSS; restrict mobile layout rules to screen where appropriate. Preserve background colors in print when supported. Avoid clipping, split sections, and unnecessary blank pages. Do not claim a one-page fit until actually tested. Reference tables may naturally span multiple pages.

## Final preparation and validation

The author has bulk D6 and D10 dice and colored cubes. Exact distribution, printing quantities, and session timing are not finalized. A previous proposed schedule allocated 5 minutes introduction, 10 resolution, 8 character creation, 5 creatures, 5 setting, 5 scenarios, 7 GMing, 12 playtesting, 3 wrap-up (60 total). This is a provisional planning example, not a commitment. Reassess after modules are ready.

Before the workshop: validate all links, print every worksheet on US Letter, check probability calculations and legibility, test mobile layouts, run a complete practice session, and protect actual play time. Decide whether a consolidated booklet or additional reusable sheets would help without duplicating work unnecessarily.

## Guardrails for Codex

- Do not convert intentionally open design decisions into fixed game mechanics.
- Do not require attributes, skills, traits, combat, health, or advancement.
- Do not conflate the game designer's rules worksheet with the player's character sheet.
- Do not silently rename existing files or break relative links.
- Do not introduce a framework, backend, or build pipeline without a demonstrated need and approval.
- Keep changes focused on the requested module. Preserve unrelated content.
- Report assumptions, unresolved decisions, and actual validation performed.
- Treat this document as a handoff snapshot, not proof that repository files match every described draft.
