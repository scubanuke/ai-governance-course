# Define It Once

*Why this body of work says what each idea means in exactly one place, makes every other document point there, and dates the whole set. Second of four lessons.*

*First published on Substack on 30 October 2026 as [Define It Once](https://timroxey.substack.com/p/define-it-once). The text below is the lesson as published there.*

*Lessons · Set One: How the work fits together · Lesson 2 of 4 · the Foundational Definitions · 30 October 2026*

## Learning Objectives

After this lesson you should be able to:

1. Tell a definition from an axiom, and apply the test for when an idea earns a Foundational Definition.
2. Say in plain words what each of the six definitions and the two determinations in the November 2026 Edition settles.
3. Decide whether a given protective function is locally sovereign, and name a single change that would take that property away.
4. Explain why a document cites a definition by name and section, leaves its version to a register, and relies on editions to say when the family was last coherent.

---

This is the second of four lessons on how the body of work fits together. [The first](01-a-gizmo-some-accidents-and-someone-who-means-it.md) was about the layers: a design basis that says what a thing is for, the accidents experience teaches it to survive, and the adversary who removes the assumptions those accidents rest on. If you haven't read it, you don't need to before this one, but it helps.

In that lesson I borrowed a frame from mathematics. You start with a few definitions and axioms, add the rules for combining them, notice the relationships between what you've built, and everything after that is application. The layers were the relationships, and the three assumptions under the accident list were that layer's axioms. Today is the definitions. A definition isn't an axiom. An axiom claims something about the world and could turn out to be wrong. A definition only says what a word will mean here; it can be clear or unclear, useful or not, but it can't be false.

## Why write definitions down at all

In August I wrote about [the meetings that go in circles](https://timroxey.substack.com/p/what-do-you-mean-by-that) because two people are using one word for two things. I won't tell that story again. The short version is that a disagreement nobody can see is more expensive than one everybody can, and documents make it worse, because a document doesn't sit in a room for an hour. It gets copied, cited and built on.

So the question this lesson answers is narrower: which ideas earn a written definition, and what do you do with it once you have it?

The test I use is simple to say. An idea gets a Foundational Definition when other documents can only be right if everyone agrees what kind of thing it is. That leaves a lot out. Plenty of important terms and ideas have a settled meaning that no document's correctness turns on, and they don't need one. The ones that do are the ones where a reader who gets the category wrong will build the wrong thing and never notice.

## What the family holds

There are six definitions in the family today, and two determinations that hang underneath the first. I'll describe each in plain words. The definitions themselves are in the published edition, and that's the place to read them.

[**The Bright Line**](https://doi.org/10.5281/zenodo.22181028) is a threshold on actions. It is drawn on what an action could cause if it were performed wrong, and it's judged one action at a time. It is not a property of a component, a layer or a technology. An action above the line needs the authorization of a qualified human, where the Broker definition sets what qualified means for each Line; an action below it doesn't. I wrote about it at length in [The Line Itself](https://timroxey.substack.com/p/the-line-itself-bright-line).

[**Layer Decomposition and Determinism**](https://doi.org/10.5281/zenodo.22181028) decides which components the Bright Line applies to in the first place. A component whose behavior is deterministic within a stated input bound, and formally testable as it's actually deployed, is outside the analysis. Everything else is inside, with generative AI as the main case but not the only one. And a component that was tested doesn't keep the exemption while it runs some configuration other than the one that was tested, including one changed without a deliberate, recorded act. This is the definition that keeps two questions apart: whether something is in scope, and where the line falls for what it does.

[**The Envelope**](https://doi.org/10.5281/zenodo.22181028) is a region of action that a qualified human has authorized in advance, on an accepted proof. It's an object of authorization, not of monitoring. This one exists because the word "envelope" had been doing two jobs. Engineers also use it for the normal range a plant runs in, the thing you watch, alarm on, and report when it's crossed. The definition reserves "envelope" for the authorization sense and renames the other one the "operating band." If you read Lesson-01 closely, that's why it said "operating band" and not "operating envelope."

[**The Broker**](https://doi.org/10.5281/zenodo.22181028) is a role, not a job title or a piece of software. It's the qualified human who discharges the authorization obligation the Bright Line places on an action, either in the moment or by authorizing an envelope in advance. Every Bright Line has exactly one kind of Broker, and the competence a Broker needs is set by what that line is judging. I wrote about the industrial version in [The Human in the Loop Is an Architecture](https://timroxey.substack.com/p/the-human-in-the-loop-is-an-architecture).

[**Local Sovereignty**](https://doi.org/10.5281/zenodo.22181028) is a property of a protective function: it works by physical law, it sits with the equipment it protects, and nothing an adversary can reach can stop it, delay it or trigger it. It's the reason a relay that trips on a measurement can be trusted when the network can't. [The Machine That Answers to No One](https://timroxey.substack.com/p/the-machine-that-answers-to-no-one) told its history.

Take an overcurrent relay on a distribution feeder. It measures the current through the line it protects, and when that current stays above its setting long enough, it opens the breaker. Nothing in that sequence waits on a message from anywhere: no control-center command, no network, no operator, no AI. Someone who owned every computer in the control room couldn't stop that trip, couldn't slow it, and couldn't cause it while the current was normal. That's Local Sovereignty.

Now change one thing. Make the relay wait for a go-ahead from a networked controller, or feed it its measurements over a network an adversary can reach, or let its setting be changed from a reachable workstation without a deliberate, recorded act by a qualified person. The hardware still sits beside the line, but the relay is no longer locally sovereign, because something reachable can now hold it back, fool it, or move its threshold. That's why the idea matters here. Whatever an AI recommends and whatever a Broker authorizes, the locally sovereign protection is still underneath, and it answers only to physics.

[**Design Basis Layers**](https://doi.org/10.5281/zenodo.22181028) is the newest member, and it defines what the first lesson described: the three layers of analysis a facility's design is judged under. The design basis says what the facility is for, its service function, and the limits it must do that within. The accident layer tests the design against failures and natural events, on three assumptions: events are independent of one another, each runs its course and ends, and outside help arrives. The adversary layer is reached only when an actor shows all four of intentionality, persistence, precision and denial, and together they take those assumptions away. What counts as success changes at each layer. At the last one it's reaching a protected state and holding it, with consequences bounded, using only what's already at the facility. The first lesson told this as a story; this definition is where it's written down.

Then the two determinations. A determination isn't a definition. It settles a question the definition left open, under the definition's authority. The first settles whether the human authorization has to happen at the moment of every action, or whether it can be given in advance. The answer is that it can, but only where a deterministic, formally verified gatekeeper stands between the AI and the process, and never for a change to the authorized region itself. The second determination settles what an AI's output has to be before anyone may authorize an action on the strength of it: traceable to values that can be checked some other way, and never the only basis for the decision. It also has to be enough. An indication can be correct and still not show what the decision depends on; then what's missing is identified and sought before anyone relies on it, and if the action has to go ahead anyway, the record says the basis was incomplete.

Every one of these is below version 1.0 and marked draft. In this family that means issued and citable at the version printed on it, and not yet held complete by its author. It doesn't mean unreleased.

## The picture

![The Foundational Definitions family: six definitions, two determinations under the Bright Line, the register that holds their versions, and the documents that cite them rather than restate them.](../figures/Lesson-02_Figure_The_Foundational_Definitions_Family_v0_3.png)

*The Foundational Definitions family: six definitions, two determinations under the Bright Line, the register that holds their versions, and the documents that cite them rather than restate them.*

## Define once, point everywhere else

Here's the part I'd argue is the most important thing in the whole body of work, and the least exciting.

A mathematician doesn't redefine "integer" at the top of every proof. The definition lives in one place, and every proof that uses it means exactly that. The corpus works the same way. A critical infrastructure sector framework, a facility design basis or a vendor companion uses the Bright Line. It doesn't define it. When it needs the idea, it cites the definition, by name and section, and it doesn't copy the words. The definition itself lives in one place, the published edition, deposited under a permanent identifier. A glossary adopted by a standards body or regulator would be better still, and that is part of what Lesson-04 is about.

The reason is what happens when a document copies the words instead. The copy is correct on the day it's made. Then the definition is revised, the copy isn't, and now there are two versions of the idea in circulation, both looking authoritative. Do that across dozens of documents and you have the meeting that goes in circles, written down.

I learned this one the hard way, more than once. Local Sovereignty is a good example. It's one of the oldest ideas in the work, and for a long time its only written definition sat in an orientation card, a document that said on its own cover that it set no requirements. Every document that used the idea had to restate it, because there was nothing to cite. Each restatement was a little different. The fix wasn't to correct the copies one at a time. It was to write the definition once, in the family that exists to hold definitions, and point everything at it.

Two rules make this work. First, when a sector document puts an idea in different words from the definition, the definition governs. The sector document's wording is only a paraphrase, and where the paraphrase and the definition disagree, the paraphrase is what's wrong. Second, a citation names the definition and the section but not the version. A separate register holds which version is current, so a citation written today still points at the right thing next month. The register says which version is current; it isn't the history. Each definition carries its own revision record, saying section by section what changed at each version, and each edition stays permanently available under its DOI (Digital Object Identifier), so you can read the family as it stood on any date it was published.

## Editions: dating the whole set

Definitions cite each other, too. The Broker depends on the Bright Line; the Envelope depends on Local Sovereignty for what counts as a governed change. So it isn't enough for each definition to be right on its own. They have to be consistent with each other, at the versions that are current together.

That's what an edition is for. Every so often the whole family is read against itself and published as one dated set, with its own DOI, a permanent identifier that points to that exact set of files. The edition is a claim: on this date, these versions were read against one another, and every cross-reference between them resolves. "Resolves" means more than that the section number exists. It means the section says what the citing document relies on it to say.

The date matters because that kind of agreement decays, and it decays fastest in the newest work, because new terms don't yet have definitions the relevant community has settled. An edition doesn't promise the family will stay coherent. It says when it was.

The family has had four editions since the first in August. The third was a repair: an independent reviewer read the September edition cold, from the published text alone, and found twenty-seven things to fix, all of which the October edition closed. The fourth, the November 2026 Edition, added Design Basis Layers and took in answers to questions the sector work had sent back. [Used Everywhere, Defined Nowhere](https://timroxey.substack.com/p/used-everywhere-defined-nowhere) tells both stories, and I won't retell them here. The point for this lesson is narrower. A definitional standard that has never been read cold by someone outside it hasn't really been tested, and because every edition stays citable, you can see exactly where this one was wrong.

You can find [the family, as it currently stands](https://doi.org/10.5281/zenodo.22181028), at one link that always opens the newest edition.

## What isn't in it yet

Two things, and I'd rather you hear about them here than run into them.

The surveillance branch, which carries the Bright Line idea into democratic process, isn't in any edition yet. It's out for external review first. Two of the definitions above refer to it, and the edition says so plainly instead of pretending those references are satisfied.

And the axioms aren't in it. At the start of this lesson I separated definitions from axioms, and the edition does the same: the formal statement of the corpus's axioms and premises, as distinct from its definitions, is deferred to the December edition. When it goes in, it will go in the way everything else did: written once, read against the rest, and dated.

## Next

Lesson-03 is about the rules: how documents in the corpus may cite, inherit from and change one another, and what each one owes the others when something moves. In the math frame, those are the operators. You've already met one of them today without my naming it. Cite the definition, not the version, and let a register hold the version. That's one of the corpus's rules, still a candidate as it happens, and Lesson-03 explains what that means.

---

## Where this sits in the course

The definitions this lesson describes are the ones the course's [Glossary](#/resources/glossary) points to for every shared term. The Bright Line and the Command Broker are taught as working tools in [Module 4](../../core/module-4-governance-primitives/README.md), starting with [Bright Line Criteria](../../core/module-4-governance-primitives/00-bright-line-criteria.md) and [The Command Broker](../../core/module-4-governance-primitives/02-command-broker.md).

## In this set

Previous lesson: [A Gizmo, Some Accidents, and Someone Who Means It](01-a-gizmo-some-accidents-and-someone-who-means-it.md)

Next lesson: [A Rule Has to Earn It](03-a-rule-has-to-earn-it.md)

[Set One: How the Work Fits Together, overview](README.md) · [All lessons](../README.md)

## Revision record

30 October 2026: published on Substack, in the Lessons section, as lesson 2 of 4 in Set One: How the Work Fits Together.

28 November 2026: carried into the course at version 1.5 from the author's published kit. The kit was checked paragraph by paragraph against the live post, and where the two differed the live post was followed. Links from one lesson to another now point to the lesson's page in the course rather than to Substack. No other change was made to the text.

29 November 2026: learning objectives added under the title, at version 1.8, approved by the author as a first draft to be revised as readers use them. They are read with the lesson at each refresh. The lesson text is unchanged.
