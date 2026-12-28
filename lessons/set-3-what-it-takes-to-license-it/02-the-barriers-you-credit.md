# The Barriers You Credit

*The second of eight lessons on what it takes to license a small modular reactor. Why an applicant's first real choice is a design family, and why the barriers that family credits decide which questions the design basis has to answer.*

*First published on Substack on 27 December 2026 as [The Barriers You Credit](https://timroxey.substack.com/p/the-barriers-you-credit). The lesson first appeared here, in the course. It draws on the licensing site, [Licensing the Small Modular Reactor: A Course and an Issue Register](https://doi.org/10.5281/zenodo.22753013), whose unit [Pick Your Design Family](https://scubanuke.github.io/smr-licensing/#/core/module-0-orientation/01-pick-your-design-family.md) covers the same ground at a practitioner's depth. Where this lesson and the licensing site differ, the licensing site governs.*

*Lessons · Set Three: What It Takes to License It · Lesson 2 of 8 · the barriers you credit · 27 December 2026*

## Learning Objectives

After this lesson you should be able to:

1. Describe the three light-water design families by the barrier each one credits to keep radioactive material in and to remove heat when nothing is helping.
2. Explain why a residual belongs to a barrier set rather than to a reactor type, and give one residual that exists in one family and not in another.
3. Show why the same question about coping duration has three different answers depending on the family, and why the single-module figure is not the answer for a campus.
4. Test a claim about barriers, coping, or consequence by asking whether it is true of a named family.

---

[The first lesson](01-a-license-is-a-finding.md) in this set said that a license is a finding, written on a record, and that the design basis is the record the finding is written on. It also said that the design basis is the one part of the application the applicant fully owns. This lesson is about the first thing an applicant does with that ownership, which is to decide what it is going to claim.

That decision comes earlier than most people expect. Before there is a source term, a planning zone, a security plan, or a single question from the staff, there is a choice of design family. The choice looks like engineering, and it is. It is also the moment the applicant decides which questions it will spend the rest of the review answering.

## A family, not a product

A design family is not a vendor and not a product. It is an architecture, and it is characterized by two things: how it keeps radioactive material inside, and how it removes heat when nothing is helping it. No pumps, no power, no operator. Everything a reviewer will ask about safety eventually comes back to those two things, so they are the right way to sort designs for licensing purposes.

The licensing site draws three archetypes that cover the near-term light-water field well enough to show the differences. They are archetypes on purpose. Real designs vary, no vendor's product is exactly any of them, and the site does not name products, because the argument is about architecture and not about anyone's engineering. If you are working on a real design, map it to the nearest archetype and note where it differs. The differences are usually where the interesting questions are.

## The three families

The first is the **pool-immersed integral pressurized-water reactor**. The whole primary system, the core, the steam generator, and the pressurizer, sits inside one vessel, and that vessel sits inside a compact containment immersed in a large pool of water. Material escaping the primary system has to pass through water, and water scrubs out the soluble and particulate species that dominate dose. Heat goes into the pool, which boils off slowly, and the time the design can look after itself is measured in weeks. What this family credits is the water path, and the pool is shared across every module on the site by construction.

The second is the **isolation-condenser boiling-water reactor**. Each module has its own condenser pools, and decay heat is carried to them by natural circulation, without alternating-current power. Containment is dry. The coping window is measured in days. What this family credits is that the core is not uncovered in the events that matter, so the later stages of a release are never reached. The modules are genuinely independent of one another, until their pools need makeup water, which usually comes from a common source.

The third is the **dry passive-air or evaporative design**. Containment is dry, and heat goes to the atmosphere through passive air flow or an evaporative reservoir. Once the reservoir is replenished, the coping duration is effectively unlimited. What this family credits is containment integrity and passive heat removal, not a water path.

Three families, three different answers to the same two questions. That is the point.

## A residual belongs to a barrier set

The rule this lesson is built around comes straight from the licensing site, and it recurs everywhere the site goes after this: a residual belongs to a barrier set, not to a reactor type.

A residual is what is left over. When the credited barriers have done everything they were credited to do, something remains that they do not cover, and the design basis has to say what it is. The rule says that what remains depends entirely on which barriers were credited.

A drained pool is a residual that belongs to the pool-immersed family. For an air-cooled design it means nothing at all. A shared makeup source is a residual that belongs to the per-module condenser family, and it does not arise where the heat sink is one shared body of water. Turn it around and the shared pool that gives the first family its long coping window is also a single barrier that every module on the site depends on at once. The second family does not have that in the same form.

Readers of Set Two will see why this matters. An accident does not choose which barrier to test. An adversary does. The licensing site's treatment of deliberate action, which this set reaches in Lesson 7, describes an adversary as a common-cause failure that picks what to take first, and what it looks for is the thing the redundant barriers quietly share. You cannot know what a design shares until you know what it credits. So the family choice is not only where the safety case starts. It is where the adversary's list of options starts too.

## Where the choice bites

Three places in the licensing site show the rule at work, and later lessons in this set take each of them in turn.

The first is the source term, the estimate of what could escape a damaged core. The retention mechanism a family credits is specific to that family, and so is the way it can fail. Lesson 5 follows that calculation all the way to the size of the planning zone.

The second is the check on what a reduced planning zone assumes. A smaller emergency planning zone is earned by calculation, and the calculation is made for accidents. The licensing site's register entry on that question, [LI-05](https://scubanuke.github.io/smr-licensing/#/register/LI-05-reduced-epz-conditionality.md), asks the applicant to declare its credited barriers, test each against deliberate action, and state what remains. A check done generically produces generic conclusions, which is to say none. A check done for a named family produces a residual someone can act on.

The third is coping duration, and it is the clearest example of the rule I know. The industry floor is seventy-two hours. Designs claim more on the strength of passive cooling: weeks for the shared pool, days for the per-module condensers, effectively unlimited for the evaporative design once it is replenished. Those durations are certified for one module. The licensing site's register entry [LI-07](https://scubanuke.github.io/smr-licensing/#/register/LI-07-assc-duration-on-aggregate-demand.md) asks what governs when every module on a campus calls on the heat sink at the same moment. The site's answer is that the governing figure is the family's own duration computed on the combined demand, bounded below by the seventy-two-hour floor, and that the single-module figure is not the answer. But weeks, days, and unlimited are three genuinely different answers to the same question, and the register entry cannot be resolved for all three at once. Each family has to show its own.

## What the design basis does here

At this step the design basis does one thing: it says which barriers are credited, and that tells everyone, the applicant included, which questions apply.

A design basis that states its credited barriers plainly does the reviewer a service. It says which residuals the applicant owns and which ones do not arise for this design, and it says so before the staff has to ask. A design basis that speaks generally about "the reactor" leaves the reviewer to work out which barriers are really doing the work, and every question that follows is a question the applicant could have answered in the first draft. In the first lesson I said that each question the staff sends back costs the applicant time. The family choice is where an applicant decides how many of those questions it will get.

## The habit worth keeping

The licensing site asks one habit of its readers, and it costs nothing. Whenever you reach a claim about barriers, coping, or consequence, stop and ask whether it is true of your family.

Sometimes the answer is yes, and the claim is general. Often it is no, and the text will say so, because the units are written to flag where a statement is family-specific. Now and then you will find a claim that reads as general and is not. Noticing that is worth more than anything a course can teach you directly, because it is exactly the error this whole body of work exists to prevent at larger scale: a conclusion that is true somewhere, carried to a place where its premise no longer holds.

## Beyond the reactor

I am using reactors as the setting, but the rule does not stay inside them. A protection scheme on the grid, a treatment process at a water plant, and an AI system advising the people who run either one all rest on some set of things that are credited to keep a bad outcome from happening. What is left over belongs to that set and not to the kind of facility. Two substations of the same type can have very different residuals if one credits a relay that reads its own current and the other credits one that waits on a signal from somewhere else. Ask what is credited first, and the right questions follow.

## Where this comes from

This lesson draws on the licensing site's unit *Pick Your Design Family*, in its orientation module, and on two entries in its register of open licensing issues, LI-05 on the conditionality of a reduced planning zone and LI-07 on coping duration under campus-wide demand. The site is *[Licensing the Small Modular Reactor: A Course and an Issue Register](https://doi.org/10.5281/zenodo.22753013)*. It is not legal advice, and nothing in it has been through NRC review. Where a regulation governs, the regulation governs.

---

## Where this sits in the course

This set teaches from the licensing site rather than from the course's own modules, and the site is the authority on everything it holds. Two threads connect back here. The design basis this lesson says declares its credited barriers is the one taught in [What a Design Basis Is](../../core/module-3-design-basis-methodology/00-what-is-a-design-basis.md). The point that an adversary selects the barrier an accident would only happen to test is developed in [The Two Design Bases](../../core/module-3-design-basis-methodology/04-two-design-bases.md) and in Set Two's [first lesson](../set-2-what-its-for/01-the-adversary-is-an-organization.md).

## In this set

Previous lesson: [A License Is a Finding](01-a-license-is-a-finding.md). Next lesson: [Pay for It Once](03-pay-for-it-once.md).

[Set Three: What It Takes to License It, overview](README.md) · [All lessons](../README.md)

## Revision record

21 December 2026: drafted for placement in the course ahead of its Substack companion on 26 December 2026, from the licensing site's unit *Pick Your Design Family* and its register entries LI-05 and LI-07. Placed at course version 1.10 on the author's approval.

21 December 2026: the next-lesson link now points to Lesson 3, at course version 1.11. The lesson text is unchanged.

28 December 2026: the opening note that said the Substack companion was due on 26 December 2026 is replaced by the publication line. The companion was planned for 26 December and was published on 27 December 2026. The dateline now carries 27 December 2026. The lesson text is unchanged.
