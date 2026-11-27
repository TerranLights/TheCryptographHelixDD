# Plot Constraint Mapping — Method (DRAFT)

**Status: draft for the author's review, 2026-11-26.** Staged in the Cryptograph Helix repo; once the author has gone through it, it moves to Derivation Mechanisms (proposed home: `Stories/Story_Structure/`, beside `story-structure-definitions.md`).

**What this is:** a method for writing, for any plot architecture, the **conditions** each beat must meet and the ones it must not, before (or instead of) deciding what happens in it. It works for a single novel, a series, a book inside a series, one character's arc, or a questline. Distilled from two worked cases:
- *Starlit Engines* (CurrentNovelDocs, `Starlit Engines (Alaska Rescue novel)/structure/character arcs/`): constraints on two robot leads' Doorways and Midpoints, built from their character data.
- *The Cryptograph Helix* (`plot/constraints/`, with `plot/series-beat-parameters.md` and `plot/book-doorway-midpoint-parameters.md`): constraints on a seven-book series with an idea as protagonist, at series level and book level.

---

## The one-sentence rule

**A constraint says what must or must not be true of a beat; it never says what happens in it.** Whatever event eventually fills the slot is then guaranteed to fit the structure, the character, the work's laws, and its continuity.

## Why work this way

- **It keeps the events open.** The author can find the best event later without the structure having been decided by accident.
- **It's checkable.** Any proposed event can be tested against the list in minutes.
- **It catches structural faults early**: a Doorway nobody chooses, a rescue by coincidence, a beat placed in two books.
- **It separates what's binding from what's suggested**, so suggestions never harden into canon unnoticed.

## The tests

- **The event test:** if a constraint names a specific event, character action or outcome that hasn't been decided, it isn't a constraint yet. Rewrite it as the condition that event was meeting.
- **The pasting test** (from the Enneagram design law): if a character-level constraint could be pasted onto any other character and still read as true, it belongs in the shared file, not the character's.
- **The trace test:** every constraint can name where it comes from (see Tags).

---

## Inputs

Gather these before writing a single constraint:
1. **The beat framework:** the composite master (`story-structure-definitions.md`) and the per-source extractions (Snyder, Truby, Harmon, Bell, Weiland, Campbell, Fox) in `Stories/Story_Structure/`.
2. **The author's laws:** Universal Design Laws (Tepenian Universe Timeline repo) and any work-level rulings (for example, "only the Catalyst may be a coincidence").
3. **The protagonist's data:** for a character, the Stage 1 derived sheet (Enneagram type, defense, flaw, greatest fear, goal, ghost) from the Character Development Methodology. For an idea, an investigation of the idea (see Step 1).
4. **The work's givens:** premise, theme, antagonist(s), arc stage (KWML or Weiland), setting and era, legal status of the characters (for example, a robot's property status before 2318).
5. **Established content:** whatever the outline already contains, so continuity limits can be drawn.
6. **The work's physical format:** page targets, volume splits, length budget.

---

## Step 0 — Map the layers

1. **Name every layer** the work has: series, book, volume, character arc, subplot. For each, decide whether it is a **story unit** (has its own full beat structure) or a **physical division** (a split for printing, with no beats of its own).
   - *Cryptograph Helix:* the series and each book are story units; the two volumes per book are a physical split, with each book's Midpoint falling very shortly before the split.
2. **Judge each beat only within its own layer.** A series beat answers to the series' constraints; a book beat to its book's. Where two layers' beats land on the same page, note it ("same page, separate layers") and nothing more. Neither has to satisfy the other.
3. **Write a positions table** for each story unit: the beat, its percentage, its page, and its volume.
4. **Treat positions as approximate.** Reasonably close is good enough; don't chase exact page math.

## Step 1 — Name the protagonist and fix the frame

1. **Name who makes the choices at each layer.** The Doorways and the post-Midpoint turn need a character who chooses. If the protagonist is an idea, name the characters who carry it, and record the laws that govern who they can be (for example, "the main character is always a robot").
2. **Fix the frame** (Truby step 1): self-revelation, psychological need, moral need, desire, initial error. Whatever isn't decided yet, **record as deliberately deferred**, and never write a constraint that forces it.
3. **If the protagonist is an idea, investigate the idea before constraining it.** Survey what the work already says, what its universe already defines, and the real-world thinking on it. Expect **more than one conception** to be in play; constraints built on one conception apply only where that conception is being dramatized. (*Cryptograph Helix:* `philosophy/what-is-freedom.md`.)
4. **State the core structural difficulty up front** when the protagonist has one. *Starlit Engines:* a Type Nine's characteristic failure is not choosing, so both Doorways, which are commitment beats, are the hardest beats in the book for her.

## Step 2 — Choose the scope

Start with the **load-bearing beats**: the Doorway to Act 2, the Midpoint, and the Doorway to Act 3. Add the rest later. A small, finished set is worth more than a large, thin one.

## Step 3 — Gather each beat's definitions

For each beat in scope:
1. **Read every framework's version of it**, not only the composite's.
2. **Note where the composite differs from a source.** The composite wins; the difference is recorded, not silently resolved.
3. **Note each source's placement.** Sources often disagree by a few percent; the composite's percentages are the working ones.

## Step 4 — Write the shared constraints once

Write the constraints that hold for **every unit** at that layer (every book, every character of a kind) in one shared file. Each unit's file then holds only what it adds. This prevents seven copies drifting apart. **Say so at the top of every unit file,** because a beat that shows one added line there still carries every shared constraint as well.

## Step 5 — Specialize to each unit

Derive each unit's own constraints from:
- **Character data:** type, defense, flaw, fear, goal, ghost. *Starlit Engines:* "She cannot dissociate through the decision"; "Her fear cannot be tested, encountered or overcome here."
- **The unit's theme, antagonist and arc stage.** *Cryptograph Helix:* each book's Midpoint turns on that book's antagonist.
- **Setting, era and legal status.** *Starlit Engines:* the door closes in a way specific to a robot's status as property in a pre-personhood era.
- **The author's laws.**

## Step 6 — Draw the continuity limits

For each unit, list what it **cannot depend on** (things the work hasn't established yet) and what it **cannot resolve** (payoffs that belong later). Keep these separate from structural constraints; they come from the work's timeline, not from a framework.
- *Cryptograph Helix:* nothing in Book 1 can free the Venus prisoners (Book 7's Q-Factor returns to the Venus mines); nothing before event 4.7 can rely on self-aware memes.

## Step 7 — Handle the Midpoint in two parts

The Midpoint is genuinely open: false victory or false defeat; the three Mirror Moment questions or one of four kinds of "death." So:
1. **Constraints that hold whatever shape is chosen.**
2. **A menu of candidate shapes**, each with the **additional requirement** it would bring. The menu offers options; it does not recommend.

## Step 8 — Add the archetype layer, if the work uses one

1. **Check the length budget.** A novel of about 300 pages supports one archetypal arc per foreground character: no arc-to-arc transition, no shadow detour, the arc's Beginning state on page one.
2. **The archetype is a lens on the same beats, never a second beat sheet.**
3. **Assign the arc with reasons**, and say why the runner-up lost.
4. **Adapt where the default flavor would break the character**, keeping the structural function and flipping the polarity (*Starlit Engines:* the Hero Arc's grandiosity becomes withdrawal for a Nine).
5. **Add the arc's own MUST / CANNOT.**

## Step 9 — Check the existing outline against the constraints

In a **separate analysis file**, not in the constraint files, mark each beat: ✓ met · ◐ partly met or not yet built · ✗ conflicts · ? a question for the author. Record every conflict found.

## Step 10 — Turn candidates into conditions

Good candidate events will turn up during the check. **Keep the candidates in the analysis file.** In the constraint files, write only the **conditions** a candidate was meeting, tagged [Proposed], or phrase them conditionally ("If an assassination fills this slot, it costs more than the last one"). Strike them if the candidate is dropped.

## Step 11 — Record open threads and questions

End every constraint file with **Open Threads**: unresolved clashes (for example, one event proposed for two slots), deferred decisions, and anything waiting on other work. Questions only the author can answer go here, worded so they can be answered without context.

## Step 12 — Author review

Everything below [Law] and [Adopted] is proposed. **A constraint that turns out to be wrong for the work is struck, not worked around.** The author's rulings during review are recorded with their date, and they bind from then on.

---

## Writing rules

0. **Every beat carries multiple requirements and multiple prohibitions** (author, 2026-11-26). Expect several MUSTs and several CANNOTs per beat, drawn from every source that bears on it: the frameworks, the character, the theme, the laws, continuity. A beat with only one of either is almost always under-specified. Go back through Steps 3–6 before accepting it.
1. **One condition per numbered item**, with a **bold lead sentence** that states it; any explanation follows in plain text. (This means each line holds one condition, not that a beat holds one line.)
2. **Testable.** Someone holding a draft scene can say yes or no.
3. **No events.** See the event test.
4. **Every item tagged** with its source and weight.
5. **A CANNOT is not just a MUST negated.** Write a CANNOT only when it rules out a specific, tempting failure (for example "She cannot be brought," "A third party's act standing as the crossing").
6. **No cross-layer requirements.** A book constraint never asks a book beat to also do a series beat's job.
7. **No forced decisions.** Nothing may require the author to settle something they've deferred.
8. **Open each file with "Working from (established)":** the givens it builds on, so the reader knows what's already decided.

## Tags

| Tag | Weight |
|---|---|
| [Law] | Binding: the author's own rule |
| [Adopted] | Binding: a structural decision the author adopted |
| [Composite] | The author's composite structure |
| [Snyder] / [Truby n] / [Harmon] / [Bell] / [Weiland] / [Fox] / [CDM] / [RU] | Guidance from a source framework; not binding until adopted |
| [Continuity] | Follows from what the work has or hasn't established |
| [Proposed] | Follows from an undecided suggestion; strike if the suggestion goes |

## File layout

```
constraints/
├── README.md        ← what the set is, the tags, the rules every file follows, the positions table
├── 00-<layer>.md    ← one per higher layer (e.g. 00-series.md)
├── 00-every-<unit>.md ← the shared constraints for every unit at a layer
└── <unit>.md        ← one per unit: only what it adds, by volume where volumes exist
```
Keep the **analysis** (reasoning, status checks, candidates) in separate files beside the constraint set, and link to them from the README.

---

## Common faults this method catches

Each was found in at least one of the two worked cases.

| Fault | What it looks like | The constraint that catches it |
|---|---|---|
| **A Doorway nobody chooses** | A third party's act (a message sent, a killing committed) written as the crossing | "The protagonist chooses to cross"; "A third party's act standing in for the choice" (CANNOT) |
| **A Break into Three with no answer** | The opponent's attack written as the beat, with no solution from the protagonist | "An opponent's move with no protagonist's answer attached" (CANNOT) |
| **A rescue by coincidence** | A lucky find that gets the protagonist out of trouble | The one-coincidence law; "a coincidence may create trouble, never get the lead out" |
| **One event in two places** | The same founding, war or banishment written into two different beats or books | "One event placed at two points" (CANNOT); Open Threads |
| **Contradictory accounts** | Two files disagree on who did something | "One consistent account across files" (MUST) |
| **A carrier who can't last** | A B-Story or long thread carried by someone whose lifespan or timeline can't span it | "Its carrier is alive and present from its start to its convergence" |
| **No protagonist at a choice beat** | Turns happen to an idea or a faction | "Each unit has a protagonist whose choices the Doorways are" |
| **Layer mixing** | Demanding that a book beat also satisfy the series beat on the same page | The separate-layers rule (Step 0) |
| **Page-exact math** | Treating a 100-page gap as a defect | Approximate positions (Step 0) |
| **A Midpoint after the split** | A physical volume ending before its book's Midpoint | Volume-split rule (Step 0); the Midpoint's position constraint |
| **Forcing a deferred decision** | A constraint that only works if the author picks up or down now | "No forced decisions" (writing rule 7) |
| **One conception imposed** | Constraints that assume an idea has a single definition when the work holds several | Step 1.3 |
| **Two lowest points** | A local low point written heavier than the work's single "end" | Truby's "only one" rule at All Is Lost |

---

## Open items for the author

1. **Home in Derivation Mechanisms:** `Stories/Story_Structure/` (beside the composite) or a new `Stories/Plot_Constraints/` folder?
2. **Name:** "Plot Constraint Mapping," or something else?
3. **Scope of the shared tags:** should [RU] (Robot Universals) and [CDM] stay as named tags, or fold into one "methodology" tag?
4. **Should the archetype step (Step 8) be required, or optional per work?**
