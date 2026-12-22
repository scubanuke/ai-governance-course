# The Ring on the Map

*The fifth of eight lessons on what it takes to license a small modular reactor. How the planning zone around a reactor is calculated rather than drawn, from what could escape a damaged core to the distance at which protective action stops being warranted, and why the answer for a campus is not the answer for a module.*

*This lesson appears in the course first. Its Substack companion is due on 4 January 2027. It draws on the licensing site, [Licensing the Small Modular Reactor: A Course and an Issue Register](https://doi.org/10.5281/zenodo.22753013), whose module [Consequence and Source Term](https://scubanuke.github.io/smr-licensing/#/core/module-3-consequence-and-source-term/README.md) covers the same ground at a practitioner's depth, in its units on the mechanistic source term, on the path from dose to zone, and on aggregate inventory. Where this lesson and the licensing site differ, the licensing site governs.*

*Lessons · Set Three: What It Takes to License It · Lesson 5 of 8 · from source term to zone · 4 January 2027*

## Learning Objectives

After this lesson you should be able to:

1. Explain what a source term is and why it is a claim about the design rather than about the fuel.
2. Trace the chain from source term through dispersion and dose to the boundary of the emergency planning zone, and say why the zone is a planning boundary and not a danger line.
3. Explain why a result that depends on weather has to be reported at a stated point in a distribution of conditions, and not at a convenient one.
4. Explain why a demonstration for one module does not carry to a campus, and how shared barriers make modules correlated whether or not anyone intended it.

---

The last lesson went inside the review. This one follows a single calculation through it, because it is the calculation the whole commercial case for a small modular reactor rests on, and because it shows the design basis doing its most consequential work.

The calculation ends with a ring on a map. Most people have a picture of that ring around a nuclear plant, and most of the picture is wrong.

## A planning boundary, not a danger line

The ring is not the line beyond which you are safe and inside which you are not. It never was. It is a planning boundary: the area within which protective actions, such as sheltering, evacuation, and the distribution of potassium iodide, are worked out in advance, exercised, and ready to be ordered. Outside it, the judgment is that protective action would not be warranted, not that nothing could ever reach there.

The familiar ten-mile figure belongs to the large light-water fleet, and through long familiarity it came to feel like a property of nuclear plants rather than the outcome of a calculation done for a particular class of them. It is the second thing. Once you see it as a calculation, a different answer for a different design stops looking suspicious and becomes a question about inputs.

## What escapes, not what is there

The calculation starts with the source term: how much radioactive material could escape to the environment in a given scenario, of which isotopes, in what form, released over what period.

It is not a measure of how much material the plant contains. A reactor core holds an enormous inventory, and almost all of it stays where it is under almost every condition anyone postulates. The source term is the fraction that gets past every barrier between the fuel and the outside, the fuel itself, its cladding, the primary system, and the containment. That is why it is a claim about the design and not about the fuel.

For most of the history of light-water licensing, that fraction was prescribed. A regulatory table told every applicant what to assume released, whether or not its design warranted it. The approach was uniform, conservative, and impossible to game, and it gave no credit to a design whose barriers genuinely held more back. The newer approach lets an applicant characterize the release from the physics and chemistry of its own design. That is what "mechanistic" means here: the release follows from a mechanism that can be examined, rather than from a convention.

And this is where [the second lesson](02-the-barriers-you-credit.md) comes back. What a design claims credit for between the primary system and the environment depends on its family. Water scrubbing in the pool-immersed design. Containment integrity and passive heat removal in the dry design. Not uncovering the core at all in the isolation-condenser design. Three different claims, three different source terms, and three different ways each can fail.

## From dose to distance

From the source term, the chain has three more links. The release travels and dilutes in the atmosphere, depending on wind, stability, rain, terrain, and how high and how long it is released; most of the variability in the whole calculation lives here. That gives a projected dose at each distance, through breathing, immersion in the plume, and deposition on the ground. And that dose is compared with a threshold.

For a design using the 2023 emergency-preparedness rule for small modular reactors and other new technologies, the threshold is in the rule itself: whether public dose is projected to exceed one rem total effective dose equivalent over ninety-six hours. The zone boundary falls where the projected dose drops below it. A smaller source term means a shorter distance. That is the whole of it.

What the 2023 rule changed matters as much procedurally as technically. Before it, an applicant who wanted a smaller zone was asking for an exemption from an established figure. After it, the applicant demonstrates the consequence and receives the zone that consequence supports. For near-term designs, the result runs from about the site boundary out to about two miles. The reduction is earned on the record, not granted as relief, and that is worth saying plainly in public. A community told a company got a waiver has been told something misleading. A community told the company had to prove a smaller number and did has been told the truth, and is in a position to ask what the proof assumed, which is the right question.

## Four words that carry the weight

A dose calculation needs weather, and four words carry more weight than anything else in this part of the review: across a meteorological envelope.

Pick favorable weather, a brisk steady wind and a well-mixed atmosphere, and the dose at any distance is low. Pick a stable atmosphere with a light wind holding the plume together along one sector, and the same release gives a very different number. A single favorable case demonstrates nothing. The analysis has to run across the range of conditions representative of the site and show the criterion met at an appropriately conservative point in that range, not at a convenient one. A reviewer's questions follow directly: which weather data, over what period, at what percentile, and was the release duration matched to the scenario rather than assumed short.

The licensing site draws a general lesson from this, and I think it is one of the most useful in the set. When a favorable result depends on a distribution, the honest presentation says where in the distribution the result sits. Naming the percentile is the difference between a demonstration and an anecdote.

## A campus is not a module

Now the input that matters most of all. Everything above is true of a module: less fuel, less decay heat, a smaller source term, a smaller zone. But a campus is not a module. Twelve modules on one site that share a control building, a service water system, electrical distribution, and often the heat sink itself are not twelve independent plants that happen to sit side by side.

Two questions need separating. How much material is at stake? If an event can reach more than one module, the inventory available for release is the campus total, which is arithmetic. And are the barriers credited per module or shared? That second question decides the first. Where each module has its own containment and its own heat sink, defeating one says little about the others. Where the barriers are shared, defeating one once reaches every module that depends on it, and the modules were never independent in the way the arithmetic assumed.

The tempting argument is that a simultaneous multi-module event is unlikely. It fails twice. Shared barriers make the modules correlated whether or not anyone intended them to be, and probability arithmetic that multiplies independent chances is not available to things that share a dependency. And a deliberate adversary selects for exactly the shared thing, for the same reason the engineer chose to share it: because it serves everything. So the body of work takes the aggregate position outright. The planning-zone demonstration runs on the campus inventory, under correlated defeat of shared barriers, and not on one module's favorable arithmetic. No endorsed guidance yet says so, which is why the licensing site carries it as an open register entry, [LI-06](https://scubanuke.github.io/smr-licensing/#/register/LI-06-aggregate-inventory-in-the-epz-demonstration.md).

There is also a practical reason. If the first serious question from the staff forces a redemonstration on the aggregate, it arrives after the site layout and the emergency plan were built around a zone that may not survive. Redoing a calculation is cheap. Redoing a siting decision is not. And because these will be among the first real campus reviews, whoever establishes the aggregate basis is likely to set the precedent everyone else references, which is [the third lesson's](03-pay-for-it-once.md) point arriving from another direction.

## What the zone buys, and what it costs

The reason applicants care about the zone is commercial, and it is better said than left to be inferred. A smaller zone makes sites viable that a ten-mile zone would not. A plant can sit near the industrial load, the data center campus, or the town it serves, which removes transmission cost and is much of the economic case for the technology.

That is legitimate. It is also where the sharpest honest point in this body of work begins. Siting nearer to people puts people nearer to whatever residual remains, and the zone was calculated for accidents. What a deliberate act could do to the specific barriers the small number depends on is a different calculation, and it belongs to the seventh lesson. Nothing in that undermines this one. The zone is properly earned for what it was calculated against. The question worth asking is what it was calculated against.

## What the design basis does here

At this step the design basis is turned into a distance that a town will plan around. Every claim it makes, which barriers are credited, whether they are shared, which weather the result holds for, and whether the inventory is one module's or the campus's, shows up in where the ring is drawn. An applicant who states each of those plainly has a zone that will survive review. One who leaves them to be reconstructed has a zone that may not.

## Beyond the reactor

Two ideas from this lesson travel well. The first is the percentile. An AI system evaluated on a favorable test set and reported as passing has given you an anecdote; one reported with the conditions it was tested across and where its result sits among them has given you a demonstration. The second is the campus. A dozen utilities that each deploy the same model in their control rooms have not deployed a dozen independent tools. They share a dependency, and a flaw in the model, or an adversary who finds one, reaches all of them at once. Like a campus sharing one heat sink, they are correlated whether or not anyone intended it, and an assurance case built on one deployment's arithmetic does not carry to the fleet.

## Where this comes from

This lesson draws on the licensing site's module *Consequence and Source Term*, and in particular its units *The Mechanistic Source Term*, *From Dose to Zone*, and *Aggregate Inventory*, with the register entry LI-06. The site is *[Licensing the Small Modular Reactor: A Course and an Issue Register](https://doi.org/10.5281/zenodo.22753013)*. It is not legal advice, and nothing in it has been through NRC review. Where a regulation governs, the regulation governs.

---

## Where this sits in the course

This set teaches from the licensing site rather than from the course's own modules, and the site is the authority on everything it holds. Two threads connect back here. The move from what a plant contains to what it could release, and from there to a consequence, is the consequence-first reasoning taught in [Vulnerability vs Consequence](../../core/module-2-consequence-driven/00-vulnerability-vs-consequence.md). And the idea that a design basis is anchored on a consequence and works backward to what must hold is the subject of [Consequence-Anchored Root](../../core/module-3-design-basis-methodology/01-consequence-anchored-root.md).

## In this set

Previous lesson: [Write It the Way They Read It](04-write-it-the-way-they-read-it.md). Next lesson: [The Adversary on Paper](06-the-adversary-on-paper.md).

[Set Three: What It Takes to License It, overview](README.md) · [All lessons](../README.md)

## Revision record

21 December 2026: drafted for placement in the course ahead of its Substack companion on 16 January 2027, from the licensing site's module *Consequence and Source Term* and its register entry LI-06. Placed for the author's approval at course version 1.12.

22 December 2026: the date of its Substack companion moves from 16 January 2027 to 4 January 2027, on the author's schedule for the set, at course version 1.13. The lesson text is unchanged.
