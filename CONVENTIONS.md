# Authoring Conventions

These conventions keep the repository predictable as content gets authored. They encode the structural decisions made during course design.

## The "In Your Sector" recurring block

Every **core module** (0 through 4) ends with a short reflection block named **In Your Sector**. It is the same block, same name, same shape, every time — so the learner recognizes it and the repository reads consistently.

Each core module folder contains an `in-your-sector.md` file. The block is short by design: it asks the learner to take what the module just taught and say something concrete about the sector they picked at Module 0. This keeps the chosen sector alive from the very first module rather than dormant until Module 5.

A reusable template lives at `resources/in-your-sector-template.md`. Each module's instance is filled from it.

## The Module 1 split

Module 1 is **physically split into two files** so annual upkeep never touches the durable core:

- `00-concept-autonomy-boundary.md` — the **stable** conceptual unit. Carries the durable claim: autonomy crossing into safety-critical is the governance-relevant boundary. This should rarely change.
- `90-snapshot-2026-examples.md` — the **dated snapshot** unit. Holds the current (2026) generative/agentic/autonomous examples. The `90-` prefix marks it as the volatile, refresh-on-a-cycle unit.

The concept file **references** the snapshot; it does not weave the examples in. Annual review edits only the snapshot. This rule generalizes: any unit that will age faster than the method gets a `90-` sibling so the core stays clean.

## Course Notes (the supporting-reference apparatus)

A reading list is a burden handed to the student. A **Course Note** is an excerpt placed in context, under the heading it serves — the handout a professor gives out when the material is too new for a textbook.

Notes live in `resources/course-notes/`, one file per Note, and are cross-linked from the module unit they support. They are not woven into the module text: the module carries the frame and the argument; the Note carries the source.

- **Numbering is module-scoped:** `M<NN>-CN-<NN>` (e.g. `M03-CN-01`). Filename: `M03-CN-01-short-slug.md`.
- **The module points to the Note** with a callout at the heading it supports, not with a footnote and not with a bare link in a list.
- **Every Note carries the same seven fields, in this order:**
  1. **Anchor** — the module, unit, and heading it attaches to. A Note without an anchor does not belong in the collection.
  2. **Source and locator** — full citation with a precise locator, resolving to a durable target: a `.gov` URL, the publications Git mirror, or a DOI. **Never a cloud-drive link.**
  3. **Provenance and use** — published / prepublication / working note, *and* the reproduction status: public domain, licensed, or **characterize only**. Fill this field *before* pasting the excerpt.
  4. **Excerpt** — verbatim and bounded. Where reproduction is not permitted (a paid standard, for example), this field is replaced by a **Characterization**: what the clause requires, in our own words, with the clause number so the learner can go read it.
  5. **What it establishes** — what the source settled, inside its own domain, on its own terms.
  6. **Where the AI case departs** — the payload. What has no counterpart on the AI side, and what the course therefore has to construct. *If a Note cannot fill this field, it does not belong in the course.*
  7. **Carry-forward** — one sentence the learner takes into the next section, phrased so it can be checked against the capstone rubric.

**Excerptability is a selection criterion.** Federal regulations, regulatory guides, NUREGs, and NIST material are U.S. government works and may be reproduced freely. Paid consensus standards (IEC 62443, IEEE, ISO) may **not** be excerpted — those Notes run on characterization and citation only.

**The reading list is the index.** `resources/reading-list.md` names the external foundation; where a source has a Note, the list points into it.

## File and folder naming

- Module folders: `module-N-slug` (e.g., `module-3-design-basis-methodology`).
- Content units within a module carry a two-digit ordering prefix: `00-`, `01-`, `02-` … in teaching order.
- The `90-` prefix is reserved for dated/volatile snapshot units (see the Module 1 split).
- Every module folder has a `README.md` giving the module's purpose and unit order.
- Slugs are lowercase, hyphenated, American English spelling.

## Versioning

- The whole course carries a single version at the repository root (README and course-map), currently **1.10**.
- Individual units do not carry their own version numbers in this repository; the course version governs.
- When a unit changes materially, note it in a short changelog at the bottom of that unit rather than renaming the file.

## Lessons

The `lessons/` folder holds the Lessons, short pieces in the author's voice that first ran on Substack. They are a second way into the body of work, not part of the path from Module 0 to the Capstone, and they follow rules of their own.

- **One folder per set.** A set takes one question and answers it over as many lessons as it needs, so sets differ in length. Folder: `set-N-slug`, the slug taken from the set's name (e.g. `set-1-how-the-work-fits-together`).
- **One page per lesson,** prefixed with its number in the set (`01-`, `02-` …) and slugged from its full title. Every set folder has a `README.md` overview that lists every lesson in the set, including those not yet written. `lessons/README.md` is the index of all sets.
- **Figures** live in `lessons/figures/` under their source filenames, and pages reference them relative to the page (`../figures/…`).
- **As published, then kept coherent.** A lesson is carried here as it was published, with its publication date, and the live post is the record where an earlier draft differs. Links from one lesson to another point to the course pages. The corpus a lesson teaches keeps moving, so a lesson is refreshed from time to time to stay coherent with it. A refresh is made on the course page and recorded in that page's revision record, which says what changed, when, and why. Once refreshed, the course page is the current text and the Substack post is the historical one, and the post's head note already points readers to the course page as the current text.
- **Every lesson page ends the same way:** *Where this sits in the course*, which links the modules the lesson draws on (or says plainly that no module covers it); *In this set*, with previous and next lessons, the set overview, and the index; and *Revision record*, at the end.
- **A set that teaches from another site.** Where a set draws on another of the author's sites rather than on this course's modules, as Set Three draws on the SMR licensing site, that site is the authority. Each lesson page names the unit it draws on and links to it, cites the site by its concept DOI without a version number, and says in its opening note that where the lesson and the site differ, the site governs. Whoever keeps that site gives notice when a unit a lesson draws on changes in substance. This is an arrangement agreed for the licensing site on 28 November 2026, not an application of the licensing site's rule that the course owns the method and that site its instantiation; that rule does not reach lessons.
- **Course first.** A lesson whose first home is the course is placed here as the author approved it, with a note saying when its Substack companion is due, and the note is replaced by the publication line once the companion is out.
- **Learning objectives and companion pages.** A lesson page carries its learning objectives under a *Learning Objectives* heading, after the opening notes and above the lesson text, because every reader needs them; when the lesson is refreshed, its objectives are read in the same act and refreshed with it. What only one audience needs sits on a companion page for the set, one page per audience, beside the set overview (`for-instructors.md`, `for-asset-owners-and-system-engineers.md`). A companion page never summarizes a lesson; it points to it. The set overview and the Lessons index link to the companion pages. Set One carries them first, as the pilot for the sets that follow.
- **Addresses are stable.** The head notes on the Substack posts point to these pages, so a lesson's filename does not change once published, the same rule as for units.

## Branch parity

The two branches (`ot-track`, `policy-track`) analyze the **same capstone facility**. They differ only in the deliverable: OT produces a design basis or assessment; policy produces a governance and consequence analysis. Keep unit counts and depth roughly balanced so neither branch feels like the afterthought.

## Sector neutrality in the core

Nothing in the core (Modules 0–4) should assume the learner's sector is energy. Energy, nuclear, and data-center material appears as **worked examples**, clearly labeled as such, and lives mainly in Module 5 and the branches. The core teaches the method sector-agnostically.

## Learning objectives

Every module README opens with a **Learning Objectives** block, placed immediately after the module title, phrased as behavioral outcomes: "After this module, a student will be able to…" followed by three or four objectives.

Behavioral phrasing is deliberate — it makes the pedagogical intent legible to a reviewer and gives the author a concrete target to write each unit against. Objectives should be things a student can *do* (derive, distinguish, place, analyze, argue), not things they will "understand" or "be aware of." Keep them to a short list; objectives are one of the few places in this course where a list is the correct form.
