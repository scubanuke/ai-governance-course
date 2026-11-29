# Set One: For Instructors

This page is for a university instructor thinking about using Set One, *How the Work Fits Together*, in a course. It carries what the lessons themselves do not: who the set is written for, how long it takes, questions for discussion, an exercise for each lesson, which course modules to assign for depth, and how to cite and reuse the material. It does not summarize the lessons. Each lesson page opens with its learning objectives, and those are the objectives this page works toward.

## Who the set is for

The set was written for a general reader who wants to know what this body of work is and how its parts fit. In a classroom it suits a senior undergraduate or first-year graduate course in engineering, public policy, or security studies, and it works best with a mixed room, because the engineers and the policy students tend to find different lessons hard. It assumes no background in nuclear engineering. Some familiarity with how an industrial control system runs a physical process helps with the first lesson, and the course's two worked examples, *[Worked Example — The Northgate Control Center](../../resources/worked-example-northgate-bulk-electric.md)* and *[Worked Example — A Water Treatment Plant](../../resources/worked-example-water-treatment.md)*, can supply it.

## How the set runs

The lessons are meant to be read in order, because each one leans on the one before. Each takes twenty to thirty minutes to read. Paired with the modules suggested below, the set fills four weeks at one lesson a week, or two weeks if the first two lessons and the last two are taken together. The analogy that runs through the set, from mathematics, is worth naming at the start of the first class: definitions and axioms, then the operators, then the relationships, and everything after that is application. Students who hold onto it find the later lessons easier to place.

## Lesson 1 — A Gizmo, Some Accidents, and Someone Who Means It

**For discussion.**

1. The lesson says nobody builds anything just to be safe. Find a facility that seems to be a counterexample, and decide whether the claim survives it.
2. Of the three assumptions under the accident layer, which is the weakest for a facility you know, even before an adversary arrives?
3. Precision turns a common-cause software defect from bad luck into a target. What does that do to the value of redundancy a facility has already paid for?
4. When the cause of an event is not yet known, which layer should the analysis start in, and who should decide?

**Exercise.** Using *Worked Example — A Water Treatment Plant*, take each of the adversary's four characteristics in turn and name the assumption it removes at that plant. Then describe, in a page, what the plant would need already on site to reach a safe state and hold it with no help coming.

**Assign for depth.** *[What a Design Basis Is](../../core/module-3-design-basis-methodology/00-what-is-a-design-basis.md)*, *[From DB to DBA to DBA-MA](../../core/module-3-design-basis-methodology/03-db-to-dba-to-dba-ma.md)*, and *[The Bounded Adversary Envelope](../../core/module-3-design-basis-methodology/02-bounded-adversary-envelope.md)*, all in Module 3.

## Lesson 2 — Define It Once

**For discussion.**

1. Is the Bright Line a definition or an axiom? Argue each side, then decide what turns on the answer.
2. Why might a standards body resist citing a definition held outside its own documents, and is that resistance ever right?
3. The Envelope reserves a word that engineers already use for something else. What does it cost to rename a term practitioners already use, and what does it cost not to?
4. Can a component that was tested lose its exemption without anyone touching it?

**Exercise.** Choose one protective function from either worked example, such as a feeder's overcurrent relay or a treatment plant's chemical-feed interlock. Decide whether it is locally sovereign by asking whether anything reachable could stop it, delay it, trigger it, or change its setting without a deliberate, recorded act. Then name the single design change that would take the property away.

**Assign for depth.** *[Bright Line Criteria](../../core/module-4-governance-primitives/00-bright-line-criteria.md)* and *[The Command Broker](../../core/module-4-governance-primitives/02-command-broker.md)* in Module 4, and *[Local Sovereignty: The Aurora Disruptor](../../branches/ot-track/05-local-sovereignty-aurora-disruptor.md)* in the OT track. Students who want the definitions themselves can read the [Foundational Definitions](https://doi.org/10.5281/zenodo.22181028), whose concept DOI always opens the newest edition.

## Lesson 3 — A Rule Has to Earn It

**For discussion.**

1. Is the promotion standard too strict? What would the family gain, and what would it lose, if a rule could be admitted on a strong argument alone?
2. The lesson compares promotion to a prediction tested after it was made, and to a standard that advances on running code. Where does each comparison hold, and where does it break?
3. Think of a set of documents you have kept up yourself, such as a syllabus, a lab manual, or a set of procedures. Which of the five rules would have caught a mistake you have actually made?

**Exercise.** Give students a short set of five to ten pages from any document family, with one term defined in one place and used in several others. Change the definition, and ask them to find every place the change should reach. Score separately the places where the term is stated and the places where it is only assumed, and discuss which kind they missed.

**Assign for depth.** The course's own *CONVENTIONS* page, which is a working rule set of the same kind, and the Substack post *[What Do You Mean by That?](https://timroxey.substack.com/p/what-do-you-mean-by-that)*, which tells the story of one table row that carried a wrong definition into four documents.

## Lesson 4 — One Model, Many Rulebooks

**For discussion.**

1. Take one regime you know, such as the NERC reliability standards, the ISA/IEC 62443 family, or the EU AI Act, and ask the lesson's four questions of it. Where did the answers surprise you?
2. Is the individual action always the right unit of governance? Find a case where the thing, the system, or the organization is the better unit.
3. Of the routes by which bodies take in new requirements, which is fastest, and which produces the most durable result?

**Exercise.** A two-page memo applying the four questions to a regime of the student's choice, ending with one recommendation written in the form that body's process accepts.

**Assign for depth.** *[The Criticality-Band Model](../../core/module-4-governance-primitives/01-three-tier-criticality.md)* in Module 4, *[Mapping to ISA/IEC 62443](../../branches/ot-track/03-62443-mapping.md)* in the OT track, and *[The Standards Gap: The NIPP Hole](../../branches/policy-track/04-standards-gap-nipp-hole.md)* in the policy track.

## Assessing the set

The course's capstone, *[Capstone — Apply the Method to a Facility in Your Sector](../../capstone/README.md)*, is the natural assessment for a class that has read the whole set, and its *Shared Capstone Rubric* can be used as it stands. The worked water treatment example doubles as a model answer. For a lighter assessment, the four exercises above, taken together, cover every learning objective in the set.

## Citing and reusing the material

The course, including the lessons and their companion pages, is published under the Creative Commons Attribution 4.0 International License (CC BY 4.0). An instructor may copy, adapt, and redistribute it, including in course packs and learning management systems, provided the work is credited to Timothy E. Roxey, Eclectic Technologies, with a link to the license and a note of any changes. Cite a lesson by its title, its course address, and the date it was first published, which each lesson page gives. Because a lesson can be refreshed on its course page, a citation for a syllabus is best given with the date it was read. The Foundational Definitions are cited by their concept DOI, 10.5281/zenodo.22181028.

The author would welcome hearing how the set is used, and especially where students found it wrong.

## Where the set leads

Set Two, *What It's For*, takes up the adversary as an organization and what the body of work offers against each part of it. Set Three, *What It Takes to License It*, follows one practical question, licensing a small modular reactor, and teaches from the site that covers it at a practitioner's depth.

---

## Revision record

29 November 2026: first placed in the course at version 1.8, approved by the author as a first draft to be revised as readers use it.
