# A Gizmo, Some Accidents, and Someone Who Means It

*How a design basis grows in three layers, and what changes when the thing you're designing against starts choosing its targets. First of four lessons.*

*First published on Substack on 4 October 2026 as [A Gizmo, Some Accidents, and Someone Who Means It](https://timroxey.substack.com/p/a-gizmo-some-accidents-and-someone). The text below is the lesson as published there.*

*Lessons · Set One: How the work fits together · Lesson 1 of 4 · the design basis layers · 4 October 2026*

## Learning Objectives

After this lesson you should be able to:

1. Name the three layers of a design basis (the function the facility performs and the limits it must perform it within, the accidents experience adds, and the adversary who means it), and say what each layer adds to the one before.
2. State the three assumptions the accident layer rests on, and show which of the adversary's four characteristics (intentionality, persistence, precision, and denial) takes each one away.
3. Explain why success changes at the adversary layer, from recovering the function to reaching a safe state and holding it alone, and why a safe state that depends on outside help passes the accident layer but fails this one.
4. Use the ladder of operating limits to explain how an optimizer rewarded for output can use up a facility's margin without ever crossing a reportable limit.

---

This isn't a Bright Line post. That series finished its nine-week run. This is the first of four short lessons, and they exist because of a question I keep getting from people who have read some of the work and want to know what the whole thing is. In particular, just what is a Design Basis anyway? There are a lot of documents in the growing corpus and they cite each other. Some of them define things, some of them apply the definitions, and some are rules that govern how the whole collection works together. From the outside, it can look like a filing cabinet that fell over.

It isn't, and the easiest way I know to show that is an analogy from mathematics. In math you start with a small number of definitions and axioms. A definition says what a term means: what a whole number is, what a set is. An axiom is a claim you agree to take as true without proving it: that every whole number has a next one. Then you have operators, the rules for how those things may be combined. Then you have relationships between the structures you've built, so that one kind of number turns out to contain another. Everything after that is application.

The body of work I've been publishing has the same shape. There are definitions, which say what each construct is. There are rules, which say how documents may cite, inherit and change. There are relationships between the layers of analysis. And there is the application, carried to the standards bodies and regulators. Over four lessons I'll take those in an order that makes them easiest to hold: the layers first, because they're the most concrete, then the definitions, then the rules, and last the big document that carries all of it to the people who write standards.

Today is the layers.

## A gizmo

Suppose I design a gizmo to perform a function, and suppose that function is critical by some measure we'd all agree on. The gizmo will be operated by people, using processes and some technology. In the beginning there is just the gizmo, the people, process and technology around it, and some measurements of how well it does its job.

That is a design basis. It says what the thing is for and how we'll know it's doing it. Life is good. We are, as people in my old line of work would say, on the left side of the boom, and we don't yet know there is such a thing as a boom.

Notice what the function is. It is the thing the gizmo is built to do: make power, deliver water, move gas. It is not "be safe." Nobody builds anything just to be safe. You build it to do something, and it has to do that something safely, to protect life, the investment, the earning potential of the thing, or for any number of other reasons. Safety is a requirement on how the function is performed. Hold onto that distinction, because by the end of this lesson it carries a lot of weight.

## What experience taught

Then I start talking with other people who own and operate gizmos, and I learn that sometimes theirs fail because of things none of us had thought about. A fire. A flood. An earthquake. A storm. A piece of technology fails, an operator makes a mistake, or a process has a flaw nobody anticipated. Between us we put together a list of disruptive events that have actually happened to someone's gizmo, and we start designing ours to withstand them.

That list, added to the design basis, is the design basis accident. It's the layer nuclear safety has worked in since the 1960s, and it's a disciplined thing, not a pessimistic one. You agree in advance on what the plant must survive, and you engineer to that.

What's easy to miss is that the list is built on three assumptions nobody usually says out loud. First, the events are independent of each other and indifferent to what you do about them. An earthquake doesn't change its behavior because operators are restoring cooling. Second, each event runs a course and ends. Third, help is coming: off-site power, emergency crews, spare parts, the regulator, the people who answer the phone. In the math frame, these three are the accident layer's axioms.

There's one honest exception to the first assumption. Some failures share a cause. A latent defect in software that runs in every redundant channel is the classic case, and the accident layer has always handled it by analyzing common causes as such and answering them with technology or path diversity. Keep that one in mind too.

Success at this layer has two forms. Either the response puts things back within limits and the function carries on, or the plant gets to a safe, known condition and waits there for help. That safe condition is a waypoint. You reach it with support available, and you leave it by recovering.

## Someone who means it

Then one of us discovers that somebody is trying to stop our gizmos from working on purpose. A military force, say, or a well-resourced group that behaves like one. This is new, and we talk about it, and what we find is that this adversary brings four things the accident list never had to account for.

**Intentionality.** It chooses what happens, when, and in what order. It watches how you respond and adapts.

**Persistence.** It doesn't go away. The event becomes an environment you have to keep operating in.

**Precision.** It goes after the specific part whose loss leaves you the hardest road back, the part a careful reader of your safety analysis would pick.

**Denial.** It delays, diverts, or takes away the help: access to the site, repair, resupply, communications.

The important thing about those four is what they are *not*. They aren't four more items on the accident list. Each one acts on the list, and each one quietly removes one of the three assumptions. Intentionality and precision take away independence. Persistence takes away the idea that the event ends. Denial takes away the help. That is why the adversary layer isn't a damaged accident layer. When geometers replaced one of Euclid's axioms, the parallel postulate, with its opposite, they didn't get broken geometry; they got a different one, consistent on its own terms. Replace the accident layer's axioms with the adversary's and you get a different design basis, with its own idea of success.

Precision has a particular edge, and readers of [Horizontally Scalable](https://timroxey.substack.com/p/horizontally-scalable) will recognize it. That common-cause software defect the accident layer treats as bad luck becomes a target. An adversary who defeats one instance of a shared component defeats every instance that shares it: every redundant channel, every unit, every facility running the same version. Diversity that a single action can defeat isn't diversity anymore.

## What success becomes

Here's where the distinction about the function pays off.

Against an adversary with all four of those characteristics, you may not be able to keep the gizmo doing its job. Recovery stops being a way to succeed, because the adversary can defeat it and the help it depends on isn't coming. So success changes. It becomes getting to a safe state and holding it, alone, on whatever is already on site, for as long as the adversary stays or until it is neutralized.

The safe state at the accident layer was a waypoint. Here it has to be self-sustaining, with no path back assumed. A plant whose safe shutdown depends on off-site power, fuel deliveries or outside repair crews passes the accident layer but fails this one.

You can give up the function. You never give up the requirement that whatever you do, including stopping, is done safely. That requirement is the one thing that survives every layer unchanged.

If this sounds abstract, it isn't. A large nuclear plant in Ukraine has spent years under military occupation, with its off-site power cut again and again. I wrote about it in [A Design Basis for the Unthinkable](https://timroxey.substack.com/p/a-design-basis-for-the-unthinkable). The design basis that plant was built to had a great deal to say about pipe breaks and pumps. It had nothing to say about this.

## Running through all of it

Two more things run through every layer, and they're worth naming before the picture.

The first is cyber. It isn't a fourth layer. It runs through all three the way people, process and technology do. In the design basis, the technology that delivers the function now includes digital and AI components. In the accident layer, software common-cause failure and AI error have joined fire and flood on the list, which is exactly what that list was built to do as experience grows. In the adversary layer, cyber is one of the ways the four characteristics act: intrusion that adapts, access left dormant, logic manipulated, communications denied.

The second is the way a facility is actually run. A design basis isn't only analyzed; it's operated. The operators keep the plant inside a ladder of limits, each one inside the next. There's the normal operating band, then an administrative limit the operator sets for itself, often around eighty percent of the next limit out, then the limits the regulator enforces, and beyond those the safety limits. Each rung comes with someone who acts, something they do, and, at the outer rungs, a report to the regulator.

That gap between the normal band and the administrative limit is where I'd watch an AI optimizer. Reward a system for output and it will press operation steadily toward that limit without ever crossing anything. Nothing is reportable. But the margin the administrative limit exists to protect gets used up, and one ordinary disturbance later you're at a limit the regulator cares about.

## The picture: DB—>DBA—>DBA-MA

![The design basis layers at a glance: the function and the safety requirement on the left, the three layers in the middle with the assumptions the adversary removes, cyber running through all of them, the operating limits, and the rule that as conditions widen the set of acceptable designs narrows.](../figures/FD-DBL_Figure_1_Design_Basis_Layers_v0_1.png)

*The design basis layers at a glance: the function and the safety requirement on the left, the three layers in the middle with the assumptions the adversary removes, cyber running through all of them, the operating limits, and the rule that as conditions widen the set of acceptable designs narrows.*

The figure comes from a definition I'm still writing, called Design Basis Layers. It's a working draft, held for a later edition of the Foundational Definitions, and I'd rather show it to you while it can still change than after. If something in it looks wrong to you, or missing, tell me.

## Next

Lesson-02 is about the definitions themselves: why this body of work defines each idea exactly once and makes every other document cite it rather than say it again in its own words, and what goes wrong when it doesn't. It's the least glamorous of the four lessons and, I'd argue, the most important.

---

## Where this sits in the course

The layers are the course's design basis method, taught here from the outside in. Module 3 carries the method in full: [What a Design Basis Is](../../core/module-3-design-basis-methodology/00-what-is-a-design-basis.md), [The Bounded Adversary Envelope](../../core/module-3-design-basis-methodology/02-bounded-adversary-envelope.md), and [DB to DBA to DBA-MA](../../core/module-3-design-basis-methodology/03-db-to-dba-to-dba-ma.md). The distinction between a function and the safety requirement on it is also where [Module 2](../../core/module-2-consequence-driven/README.md) begins.

## In this set

Next lesson: [Define It Once](02-define-it-once.md)

[Set One: How the Work Fits Together, overview](README.md) · [All lessons](../README.md)

## Revision record

4 October 2026: published on Substack, in the Lessons section, as lesson 1 of 4 in Set One: How the Work Fits Together.

28 November 2026: carried into the course at version 1.5 from the author's published kit. The kit was checked paragraph by paragraph against the live post, and where the two differed the live post was followed. Links from one lesson to another now point to the lesson's page in the course rather than to Substack. No other change was made to the text.

29 November 2026: learning objectives added under the title, at version 1.8, approved by the author as a first draft to be revised as readers use them. They are read with the lesson at each refresh. The lesson text is unchanged.
