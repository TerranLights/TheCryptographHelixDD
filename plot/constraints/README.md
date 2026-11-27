# Plot Constraints: Requirements and Prohibitions

2026-11-26. **Not the beats themselves.** These files hold only the *conditions* each beat has to meet and the ones it must not, so that whatever event eventually fills a slot is guaranteed to fit the structure, the series, and the author's laws. No file here says what happens.

Built with the **Plot Constraint Mapping** method (Derivation Mechanisms, `Stories/Plot_Constraints/Plot_Constraint_Mapping_Method.md`, adopted 2026-11-27). First modeled on the constraint specifications in CurrentNovelDocs, `Starlit Engines (Alaska Rescue novel)/structure/character arcs/`.

## The files

| File | Covers |
|---|---|
| `00-series.md` | Every beat and span of the series-wide plot (Freedom's arc across all seven books), plus the rules that hold everywhere |
| `00-every-book.md` | The constraints every book shares, for all 24 beats of its beat sheets |
| `book-01-terranocracy-anointed.md` … `book-07-embers-of-a-frostbitten-star.md` | Each book's 24 beats, by volume: what that book adds to `00-every-book.md`, plus pointers to the series beats that fall in each volume |

## Where these come from

Distilled from `plot/series-beat-parameters.md`, `plot/book-doorway-midpoint-parameters.md` and `plot/architecture-review-2026-11-26.md`. Those files keep the reasoning, the status checks and the candidate events; these keep only the constraints.

## How to read a constraint

Each constraint carries a tag saying where it comes from and how much it binds:

| Tag | Weight |
|---|---|
| **[Law]** | Binding: the author's own rule (Universal Design Laws, or a ruling recorded in this repo). |
| **[Adopted]** | Binding: a structural decision the author adopted (`plot/architecture-review-2026-11-26.md`). |
| **[Composite]** | The author's composite structure, Derivation Mechanisms `Stories/Story_Structure/story-structure-definitions.md`. |
| **[Snyder]**, **[Truby n]**, **[Harmon]**, **[Bell]**, **[Weiland]**, **[Fox]**, **[CDM]**, **[RU]** | Guidance from a source framework (CDM = the Character Development Methodology; RU = the Robot Universals). Not binding until the author adopts it. |
| **[Medium]** | Follows from the medium: prose novels, which can carry inner thought directly. None binding yet. |
| **[Continuity]** | Follows from what the series has or hasn't established by that point. |
| **[Proposed]** | Follows from a suggestion that hasn't been decided. Strike it if the suggestion is dropped. |

**Everything below [Law] and [Adopted] is proposed.** A constraint that turns out to be wrong for the book should be struck, not worked around.

## Rules that hold for every file

- **Every beat carries multiple requirements and multiple prohibitions** (author, 2026-11-26). The lists here are not complete; add to them as the books develop.
- **A book file lists only what that book adds.** Every book beat also carries all of its constraints in `00-every-book.md`, so a beat that shows one line in a book file holds many more in total.
- **"Earthtech" is a placeholder, not the actual term** (author, 2026-11-27). Even the word itself will be replaced. Wherever these files say "Earthtech," the constraint binds the *role*: the Earth-based tech-oligarchy government that is the series' main opponent. Renaming it changes no constraint. (Renaming candidates: `reference/future-ideas.md`; the name decision: `TODO.md`, "Earthtech — final name.") **The same holds for every placeholder name:** the factions and named characters (the DNA Mafias, László, the Colombian e-thot, "Elon Musk") will almost certainly change (`series-overview/what-stays-and-what-changes.md`), so each constraint binds the role [the method's writing rule 9].
- **Declared separately, satisfied together** [Law, 2026-11-27; this replaces the 2026-11-26 reading, "each judged only within its own layer"]. Each layer's beats have their own constraints, declared independently of the other layer's. Where a series beat and a book beat land on the same point, exactly or reasonably close, the one character-driven event that fills it must satisfy **both** sets. The book files mark these points "Same point, two layers."
- **The audience guides are not an input** [Law, 2026-11-27]. The "writing stories for men" material and the notes on traditional masculine principles come in only at the audience pass (the method's Step 12), once a full outline stands. They never shape these constraints.
- **Each book's two volumes are a delivery division, not a story unit.** Volume 1 carries one small requirement of its own: it ends on the Midpoint's cliffhanger.
- **Positions are approximate** [Law, 2026-11-26]. Reasonably close is good enough.
- **The book is the story unit; its two volumes are a physical split** [Law, 2026-11-26]. Each book's Midpoint falls very shortly before the split.
- **Positions in every book** (2,000 pages): Doorway to Act 2 ≈ p. 400 (Vol 1); Midpoint ≈ p. 1,000, just before the split; Doorway to Act 3 ≈ p. 1,600 (Vol 2, ≈ p. 600).
