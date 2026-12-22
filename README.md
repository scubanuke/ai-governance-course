# Design Basis for AI Governance
### A self-paced course in consequence-anchored governance for critical infrastructure

**Version 1.13 — complete course**
Author: Timothy E. Roxey, Eclectic Technologies

---

## What this is

A self-paced set of instruction modules that teaches a method, not a catalog. The method is the engineering **design basis** — the discipline nuclear safety has used for decades — applied to the governance of AI in critical infrastructure. By the end you should be able to take a real facility in your own sector and reason about it the way a design-basis engineer would: starting from consequence, bounding the adversary, and banding criticality.

Most of critical-infrastructure protection has operated without this discipline. The course exists to close that gap, one sector at a time, with you supplying the sector.

## How the course is shaped

You walk a common **core**, cross a **bridge** where your chosen sector stops being cosmetic, then pick **one branch** and finish with a **capstone** on a facility you choose.

```
   Module 0  ─ Orientation + pick your sector
      │
   [ CORE ]   Modules 1–4  (everyone, sector-agnostic method)
      │
   [ BRIDGE ] Module 5  (sectors, applicability, facility classes)
      │
      ├──►  OT track      (produce a design basis / assessment)
      └──►  Policy track  (produce a consequence & governance analysis)
      │
   [ CAPSTONE ] one facility in your sector — same target, branch-specific deliverable
```

## How to use it

1. **Start at Module 0** and pick your sector. That choice threads through everything after it. You do not need a facility class to already exist for your sector — the method teaches you to derive one.
2. **Walk the core in order** (Modules 1 → 4). Each core module ends with a short **In Your Sector** reflection so you are working with your own sector from the very first module, not waiting until the end.
3. **Cross the bridge** (Module 5). Here you learn what a facility class is and how one gets carved, using worked examples from the energy sector, then map your own sector onto the method.
4. **Pick one branch.** OT if you want to *produce* a design basis or assessment; Policy if you want to *produce* a governance and consequence analysis. Same body of ideas, different lens.
5. **Do the capstone.** Choose a real facility in your sector. Both branches analyze the *same* target; the deliverable differs by branch. A shared rubric grades the fundamentals.

The **Lessons** sit beside this path rather than on it. If you arrived from a Substack post, the [Lessons index](lessons/README.md) shows every set, and each lesson points back into the modules it draws on.

## Who this is for

Senior technical staff, policy practitioners, and engineers working in or around critical infrastructure who need to reason rigorously about AI in operational and institutional settings. The core assumes general technical literacy; the branches go deeper in their respective directions.

## A note on the sector question

When you pick your sector at Module 0, the course does not require that prebuilt facility-class instruments already exist for it. The energy, nuclear, and data-center material in this course are **worked examples**, not the only supported paths. If your sector is water, communications, transportation, health, or finance, you walk the same core, study the energy carve-outs as models, and your capstone becomes *derive the facility class for a facility in my sector*. That is the more valuable outcome, and it is what the method is actually for.

## Status and roadmap

This is **v1.9**, a complete static repository — every core module, the bridge, both branches, and the capstone are fully written, with a glossary, a reading list, and the Course Notes collection in `resources/`. Sector selection and progress are handled by reading the routing above and working through the folders in order.

A later version is planned to become a **live form** that gathers a student's progress and, on request, produces an email summarizing where they are in the course. The seed for that lives in [`resources/progress-tracker.md`](resources/progress-tracker.md). It is a design placeholder for now, not a working feature.

## Repository layout

| Path | Contents |
|---|---|
| [`course-map.md`](course-map.md) | The full syllabus — every module and unit |
| [`CONVENTIONS.md`](CONVENTIONS.md) | Authoring conventions: the recurring block, the Module 1 split, naming, versioning |
| `core/` | Modules 0–4, the sector-agnostic method |
| `bridge/` | Module 5, sectors and facility classes |
| `branches/ot-track/` | The operational-technology branch |
| `branches/policy-track/` | The policy branch |
| `capstone/` | The applied final project and shared rubric |
| [`lessons/`](lessons/README.md) | The Lessons, in sets: short pieces that first ran on Substack, a second way into the body of work |
| `resources/` | Glossary, reading list, **Course Notes** (`resources/course-notes/`), a fully worked example (water), progress-tracker seed |

---

*Design basis is the discipline that makes safety engineering rigorous. This course argues it should make AI governance rigorous too.*

---

## Changelog

- **v1.13 (2026-12-22) — Set Three: one example corrected in Lesson 8, and new dates.** The sample gap statement in *Name the Gap, Name the Vehicle* now follows the licensing site and agrees with Lesson 6. The scoping method for critical digital assets does reach a campus; what it lacks is a way to record that one asset is critical to many modules. The Substack companions of Lessons 3 to 8 take new dates, from 29 December 2026 to 22 January 2027, on the lesson pages, the set overview, and the Lessons index; Lesson 2 stays at 26 December 2026. No other lesson text changes.
- **v1.12 (2026-12-21) — Set Three, Lessons 4 to 8; the set is complete in the course.** Adds the last five lessons of *Set Three: What It Takes to License It*, each placed ahead of its Substack companion: *Write It the Way They Read It* (the review, from the licensing site's module *What the Staff Reviews*), *The Ring on the Map* (source term to planning zone, from *Consequence and Source Term*), *The Adversary on Paper* (security licensing, from *Security Licensing*), *A Postulate, Not a Probability* (the military-action layer and the two design bases, from *The Military-Action Layer*), and *Name the Gap, Name the Vehicle* (the submittal, from *Assembling a Submittal*). Lessons 6 and 7 are confined to what the licensing site has already published. Each carries learning objectives and ends with a *Beyond the reactor* passage. Lesson 3's next-lesson link, the set overview, the Lessons index, the Course Map, and the side panel list all eight.
- **v1.11 (2026-12-21) — Set Three, Lesson 3.** Adds *Pay for It Once*, the third lesson of *Set Three: What It Takes to License It*, placed in the course ahead of its Substack companion on 2 January 2027. It draws on the SMR licensing site's units *Part 50 and Part 52* and *Topical Reports*, carries learning objectives, and ends with a *Beyond the reactor* passage. Lesson 2's next-lesson link, the set overview, the Lessons index, the Course Map, and the side panel list Lesson 3.
- **v1.10 (2026-12-21) — Set Three, Lesson 2, and Lesson 1's publication line.** Adds *The Barriers You Credit*, the second lesson of *Set Three: What It Takes to License It*, placed in the course ahead of its Substack companion on 26 December 2026. It draws on the SMR licensing site's unit *Pick Your Design Family* and its register entries LI-05 and LI-07, and it carries learning objectives under the CONVENTIONS rule. In *A License Is a Finding*, the note saying its companion was scheduled for 13 December 2026 becomes a publication line for 19 December 2026, the day it went out, its dateline is corrected to match, it gains learning objectives, which it lacked because it was placed the day before the rule was adopted, and it takes, under the heading *Beyond the reactor*, the bridging paragraph for readers outside nuclear that its Substack companion published on 19 December. The Set Three overview gains a short opening section saying why a course on AI governance carries a set on reactor licensing, and noting that lessons whose idea carries cleanly outside the reactor end with a *Beyond the reactor* passage. The set overview, the Lessons index, the Course Map, and the side panel list Lesson 2.
- **v1.9 (2026-12-12) — Protective functions in the glossary.** New entry, *Protective functions*, placed beside *Local Sovereignty*, which is a property of a protective function. The definition is the one Orlando Stevenson offered when he reviewed *Governing Generative AI in Critical Infrastructure Control* in November 2026, and he is credited in the entry. Two sentences of the course's own follow it, to guard against placing an action by the kind of component that originates it. The term is the course's own: the December 2026 Edition of the Foundational Definitions does not carry it, so the entry does not point to the Foundational Definitions glossary. Glossary only; no unit text changed.
- **v1.8 (2026-11-29) — Learning objectives and companion pages for Set One.** Each of Set One's four lessons now opens with its learning objectives, and the set gains two companion pages: *For Instructors*, for a university instructor using the set in a course, and *For Asset Owners and System Engineers*, a self-study page for the people who defend and engineer electric and water facilities. Both sit in the Set One folder and the side panel, and the set overview and Lessons index link to them. The LICENSE now names the Lessons and their companion pages. CONVENTIONS records the pattern, piloted on Set One for the sets that follow. No lesson text changed.
- **v1.7 (2026-11-29) — First lesson refresh.** In Set Three's *A License Is a Finding*, the sentence recalling Set One's layers now says "the function the facility is built to perform" rather than "the job the device is built to do", matching how the design basis layers define the first layer. Recorded in the page's revision record, under the refresh rule in CONVENTIONS.
- **v1.6 (2026-11-28) — Set Three of the Lessons.** Adds *Set Three: What It Takes to License It*, with its overview and its first lesson, *A License Is a Finding*, placed in the course ahead of its Substack companion on 13 December 2026. The set teaches from the SMR licensing site, which governs wherever a lesson and the site differ; this is the arrangement agreed for the licensing site. CONVENTIONS records it, together with how a course-first lesson is noted until its companion is out.
- **v1.5 (2026-11-28) — The Lessons move into the course.** New `lessons/` folder, one folder per set and one page per lesson, with an index of all sets and an overview for each. Set One's four lessons and Set Two's first are carried as published on Substack, checked against the live posts, with links between lessons pointing to the course pages. A Lessons group sits in the side panel under the Course Map, so every set is visible from every page. Each Substack post becomes a companion that introduces its lesson and links here. The renderer now resolves images relative to their page, and images are sized to the page width. CONVENTIONS gains a Lessons section, including how a lesson is refreshed to stay coherent with the corpus. No module, branch, or capstone text changed.
- **v1.4 (2026-10-13) — Command Broker unit conformed to The Broker (FD-BR).** Module 4 unit 02 rewritten: the Command Broker is the qualified human role that authorizes above-line actions; independence, determinism and minimality are now properties of the Gate, which enforces but never authorizes. New sections on why the Broker is a human, what makes an authorization count, and advance discharge under Mode of Discharge (FD-BL-D1). The arbiter result is unchanged. Module 4 README, course map and reviewer preview updated to match.
- **v1.3 (2026-10-13) — Glossary conformed to the October 2026 Edition of the Foundational Definitions.** The foundational-instruments entry is now *Foundational Definitions*, naming all five definitions (FD-BL, FD-LD, FD-EV, FD-BR, FD-LS) and the two determinations under the Bright Line. New entries for *The Broker* (FD-BR) and the *Governing Stack Register* (FD-REG). FD-BL-D1 renamed from *Advance discharge* to *Mode of Discharge*. The Command Broker, Influence Broker, Proposer–Gate and Local Sovereignty entries now follow FD-BR and FD-LS: the Broker is a human role, the Gate enforces but never authorizes, and Local Sovereignty is a property of a protective function. Glossary only; no unit text changed.
- **v1.2 (2026-10-13) — Glossary as a tap-to-define component; resilience vocabulary.** The glossary is now rendered from a single structured source, `resources/glossary-terms.json`, by the tap-to-define component ported from the SMR licensing site (tap, not hover, so it works on touch screens; one definition open at a time). The prose `resources/glossary.md` is retired. Six terms added to separate vocabulary that is commonly conflated: **Robust**, **Resilient**, **Redundant**, **Diverse**, **Independent**, and **Robust and Diverse** — the nuclear-safety design principle, applied across all critical infrastructure sectors, that resilience builds on. Robust and Resilient are tied to deterrence by denial and deterrence by resilience respectively. One sentence added to the deterrence-forms unit of the policy branch: redundancy counts toward denial only when the redundant means are diverse and independent.
- **v1.1 (2026-07-31) — Consequence-Severity vocabulary reconciliation.** Brought the course into line with the reformed instrument corpus (TAF v2.6): the AI-DB severity scale is now the **criticality-band model** (Highest / Mid / Lowest) and the TAF's assessment axis is the **error class** (safety-critical / quality-of-service / compliance), two orthogonal axes. Retired the numeric "Tier 1/2/3" language and the band=class conflation throughout — modules, branches, capstone, worked examples, glossary, and nav. Unit filenames are unchanged (per conventions); materially reworded units carry a changelog note. Method and worked classifications unchanged.
- **v1.0 — complete course.** Every core module, the bridge, both branches, and the capstone, with glossary, reading list, and Course Notes.

## Publish on GitHub Pages

This repository includes a lightweight site (`index.html`) that renders the modules in the browser with a sidebar for navigation. It reads the same Markdown files as their single source of truth — edit a `.md` file and the site reflects it, with no build step.

To publish:

1. Push this repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose the `main` branch and the `/ (root)` folder, and save.
4. After a minute, the site is live at `https://<your-username>.github.io/<repo-name>/`.

The `.nojekyll` file tells Pages to serve the files directly. The site loads content over HTTP, so it displays on the published URL (or any local web server), not by double-clicking `index.html` on your desktop.
