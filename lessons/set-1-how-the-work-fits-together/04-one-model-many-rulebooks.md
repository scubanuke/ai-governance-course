# One Model, Many Rulebooks

*Where the layers, the definitions and the rules are headed: one governance model for AI in critical infrastructure, carried to every body that writes the rules. Last of four lessons.*

*First published on Substack on 10 November 2026 as [One Model, Many Rulebooks](https://timroxey.substack.com/p/one-model-many-rulebooks). The text below is the lesson as published there.*

*Lessons · Set One: How the work fits together · Lesson 4 of 4 · the comprehensive document · 10 November 2026*

## Learning Objectives

After this lesson you should be able to:

1. State the governance model in one paragraph: rigor scaled to criticality, the Bright Line drawn on each action's consequence, and a qualified human's authorization above it, given in the moment or in advance.
2. Apply the four questions (what an instrument does, where its categories sit, what could carry the authorization obligation, and what it would have to add) to a regime you know.
3. Explain the pattern the regime chapters are written to test, that consequence is recognized but attached to something other than the action, and say what would count as a finding against it.
4. Identify, for a given standards body or regulator, the route by which it takes in a new requirement.

---

This is the last of four lessons on how the body of work fits together. [The first](01-a-gizmo-some-accidents-and-someone-who-means-it.md) was about the layers of a design basis, [the second](02-define-it-once.md) about the definitions, and [the third](03-a-rule-has-to-earn-it.md) about the rules that keep a large set of documents honest with one another.

In the math frame I've used throughout, you start with definitions and axioms, add the operators, notice the relationships, and everything after that is application. This lesson is the application. It's about one document, still being written, that carries all of the rest to the people who write standards, regulations, guidelines and operating procedures.

## The problem it answers

An AI system that sits in or near the control of a power plant, a substation, a water system or a pipeline already falls under a lot of rulebooks. The engineering standards bodies: IEEE, and the ISA and IEC committees behind the 62443 family that most industrial cybersecurity rests on. The grid's own reliability standards, written by NERC and approved by FERC. The NRC, for nuclear plants. NIST, CISA and the Department of Energy, which for the most part don't regulate but whose frameworks everyone uses. Internationally, the EU's AI Act, the ISO standard for AI management systems, the International Atomic Energy Agency, and the industry's own research program at EPRI.

Every one of those was written by serious people for good reasons. None of them was written for an AI that proposes actions. They know how to govern a device, a system, a company or a use case. What they don't yet have is a way to govern the individual action an AI proposes, and to say which of those actions a qualified human has to authorize before it happens.

## The model, in one paragraph

You've met every piece of it already. An application is assessed with a rigor set by how critical it is. The Bright Line is drawn on the consequence of each individual action, not on the technology that produced it. Above the line, an action an AI originates needs a qualified human's authorization, given either in the moment or in advance, through a deterministic, formally verified gatekeeper standing over a region of action that a human authorized ahead of time. The layers from Lesson-01 say what the design has to withstand. The definitions from Lesson-02 say what each of those terms means, once. The rules from Lesson-03 keep every document that uses them in agreement. The comprehensive document applies the model to each rulebook. It doesn't redefine anything.

## The method: four questions, every time

The document takes the rulebooks one at a time, a chapter each, and asks the same four questions of every one. What does this instrument actually do? Where do its own categories sit, compared with judging each action on its consequence? Which of its existing mechanisms could carry the obligation of human authorization? And what would it have to add?

Asking the same questions everywhere is what lets a pattern show up, and there's one the chapters are being written to test. It looks as though almost every regime already recognizes that consequence is the reason a human must stay involved. Then it attaches that consequence to something other than the action: a function, a technology, a system, an organization, a category of use. If that holds up, the intent is right and the unit is wrong, and a great deal of what the document recommends will come down to moving that attachment, from the thing to the action. It may not hold everywhere. A regime that already governs the action, or one where the thing really is the right unit, would be a finding too, and the chapters will report it.

## Speaking each body's language

A recommendation is most likely to be acted on when it arrives in the form the body's own process already accepts. So the recommendations are organized by how each kind of body adopts something new, not by topic.

The consensus standards bodies take new work through project proposals, under their own procedures. NERC takes it through a Standard Authorization Request, which leads to a drafting team, public comment and a ballot. FERC and the NRC make rules under the Administrative Procedure Act, so the way in is a petition for rulemaking or a comment in an open docket. CISA makes rules where Congress has given it authority, as it is now doing for CIRCIA, the incident-reporting law. NIST, CISA and DOE also work through comment periods, requests for information and research programs. The IAEA works through its publications and technical meetings, and the EU's technical content for the AI Act is written as harmonized standards by a European standards committee. EPRI works through its members.

Each body will get its own transmittal, a package in the form its process takes, expanding the recommendations addressed to it. One more audience belongs on the list: the universities that teach the next generation of engineers, who will apply all of this long after the rulebooks change.

## Showing, not only arguing

Each regime chapter will close on one worked example drawn from the sector work behind this series: a real kind of facility, a real way an AI might be used there, and where it helps, an event that actually happened, shown under the proposed standard or rule. A substation, say, or a water treatment plant. There's one condition on which examples get used. An example is admitted only if the document it comes from is clear and explicit on where it draws the line, because people copy an example faster than they follow an argument.

## Where it stands

Here's the honest status. The document has its structure: the model, the method, a chapter for each regime, and the recommendations sorted by how each body adopts them. One regime chapter is drafted, the one that reads NIST, the joint government principles for AI in operational technology, DOE, the EU AI Act, the ISO standards, the IAEA and EPRI together. Others haven't been written yet. The definitions they rest on, the [Foundational Definitions](https://doi.org/10.5281/zenodo.22181028) from Lesson-02, have now issued in a dated edition, so the chapter that states the model is ready to be drafted. The recommendations aren't written yet, so I won't preview them here.

What comes next is the document itself. I'll publish the master draft here, whole, at whatever stage it has reached, with a permanent citation and a plain label: posted for comment. Each chapter will say how finished it is. A draft in the open is worth more than a finished document in a drawer, because the people who write these rulebooks can read it, argue with it and show me where it's wrong before anything is asked of them. The executive summary gets written last. After it come the transmittals, one per body, each in the form that body's process takes, and as each transmittal is delivered I'll publish an open letter here, so you can read what was asked of whom.

## The structure

![How the body of work fits together: definitions at the top, applied by reference and never restated; the frameworks that apply them across sectors and within each one; the facilities and use cases where an action meets a threshold; and on the right, the comprehensive document and how it travels to the bodies that write the rules. The rules from Lesson-03 govern how every document on the page cites, moves and corrects the others.](../figures/Lesson-04_Figure_The_Map_v0_2.png)

*How the body of work fits together: definitions at the top, applied by reference and never restated; the frameworks that apply them across sectors and within each one; the facilities and use cases where an action meets a threshold; and on the right, the comprehensive document and how it travels to the bodies that write the rules. The rules from Lesson-03 govern how every document on the page cites, moves and corrects the others.*

That's the whole of it. A design basis whose layers expand as the threat changes. A small set of definitions, each written once. A set of rules, each earning its place. Frameworks for every critical infrastructure sector. And one document that carries all of it to the people who can make it binding.

## Thank you

That's the end of the lessons. If you've read all four, you've seen the shape of something I've been building for a long time, and I'd like to hear where it looks wrong to you, especially if you work in one of the rooms where these rules get written. The subscriber chat is open, and so are the comments. The master draft comes next, and the open letters after it.

---

## Where this sits in the course

The document this lesson describes carries the course's method to the standards bodies and regulators. In the course, the same ground is covered by [The Standards Gap](../../branches/policy-track/04-standards-gap-nipp-hole.md) on the policy track, and by [62443 Mapping](../../branches/ot-track/03-62443-mapping.md) and [IEEE V&V](../../branches/ot-track/02-ieee-vnv.md) on the OT track.

## In this set

Previous lesson: [A Rule Has to Earn It](03-a-rule-has-to-earn-it.md)

Next set: [Set Two: What It's For](../set-2-what-its-for/README.md)

[Set One: How the Work Fits Together, overview](README.md) · [All lessons](../README.md)

## Revision record

10 November 2026: published on Substack, in the Lessons section, as lesson 4 of 4 in Set One: How the Work Fits Together.

28 November 2026: carried into the course at version 1.5 from the author's published kit. The kit was checked paragraph by paragraph against the live post, and where the two differed the live post was followed. Links from one lesson to another now point to the lesson's page in the course rather than to Substack. No other change was made to the text.

29 November 2026: learning objectives added under the title, at version 1.8, approved by the author as a first draft to be revised as readers use them. They are read with the lesson at each refresh. The lesson text is unchanged.
