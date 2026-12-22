# The Adversary on Paper

*The sixth of eight lessons on what it takes to license a small modular reactor. Security licensing: the written adversary a plant is designed against, what physical and cyber protection have to show, why the trip survives a compromise that the operators' picture may not, and how much of any of this can be said in public. It stays inside what the licensing site has already published.*

*This lesson appears in the course first. Its Substack companion is due on 16 January 2027. It draws on the licensing site, [Licensing the Small Modular Reactor: A Course and an Issue Register](https://doi.org/10.5281/zenodo.22753013), whose module [Security Licensing](https://scubanuke.github.io/smr-licensing/#/core/module-4-security-licensing/README.md) covers the same ground at a practitioner's depth, in its units on the design-basis threat and physical protection, on cyber security under 10 CFR 73.54, and on Safeguards Information. Where this lesson and the licensing site differ, the licensing site governs.*

*Lessons · Set Three: What It Takes to License It · Lesson 6 of 8 · security licensing · 16 January 2027*

## Learning Objectives

After this lesson you should be able to:

1. Explain what the design-basis threat is, who sets it, and why it bounds a licensee's obligation rather than predicting what will happen.
2. Explain why physical protection is organized around denying a complete target set, and why the interface between safety and security is governed as an object of its own.
3. Explain why a campus strains the method for identifying critical digital assets, and separate the three gaps that result by who can close each one.
4. Distinguish a defeated protective function from a blinded operator, and explain why over-protecting security information is a failure mode and not a safe default.

---

[The first lesson](01-a-license-is-a-finding.md) in this set said that safety and security are two regulatory worlds. Safety asks what happens when things fail. Security asks what happens when somebody makes them fail. This lesson is the second world, and I am going to keep it to what the licensing site has already published. Security licensing is a subject where it is easy to say a little more than you should, and the honest version is interesting enough without that.

## A written adversary

The organizing device of reactor security is a written description of an adversary. It is not a warning and not an assessment of who is currently interested in attacking nuclear plants. It is a defined set of capabilities against which a licensee has to demonstrate protection. That is the design-basis threat, and the most common confusion in this whole subject comes from mistaking it for a prediction.

Two features matter before anything else. The threat is set by the Commission, not by the licensee. That allocation is deliberate. A licensee cannot fairly be asked to guess the threat and then be held to whatever it guessed; too generous and the standard means nothing, too demanding and it cannot be met. Setting it centrally gives every licensee a common target, makes inspection meaningful, and makes the level of protection a matter of public policy rather than private discretion.

It also means that where the threat description stops is where private obligation stops. That is not a loophole. It is the boundary between what a commercial operator is expected to handle and what the government handles, and somebody has to draw it. A plant that meets the design-basis threat has met its obligation. It has not been shown to be invulnerable, and nobody ever claimed it had. Readers of Set Two will see why this matters: an adversary organized as Doctrine Commanders, Access Teams, and Consequence Teams is not obliged to stay inside a description someone else wrote.

## Denying the set, not guarding everything

Physical protection follows a simple logic: keep an adversary out of the places where they could cause a release, notice if they try, and be able to respond in time. That produces a layered site, with successively controlled areas and the equipment that matters most at the center, a detection and assessment obligation, and an armed response sized to the threat.

The idea underneath it worth carrying is the target set: the combinations of equipment whose defeat together would cause the consequence the rule exists to prevent. Protection is organized around denying an adversary a complete target set, not around protecting every item equally. That is both more effective and more honest about where the money goes. It is also a close cousin of the correlated barriers in [the fifth lesson](05-the-ring-on-the-map.md): both ask which combinations of losses matter, not which single losses do. On a campus, one piece of shared equipment can belong to several target sets at once.

One provision deserves singling out. The rule on the safety and security interface requires a licensee to assess and manage the effect of security changes on safety, and the reverse. A barrier placed where it slows an emergency response, or a locking regime that delays an operator action the safety analysis credits, can each be correct by its own discipline's standard and still make the combination worse. The provision makes the seam between the two programs a governed object in its own right. Govern the seam, not just the things on either side of it: that move comes back in the next lesson.

## The authority nobody has

The sharpest thing in this part of the site is a gap no amount of compliance closes. An uncrewed aircraft over a reactor can be detected, tracked, and assessed. It cannot lawfully be brought down by the licensee. The federal authority to defeat such aircraft was given to federal departments, not to commercial reactor licensees, and airspace authority sits elsewhere in any case. So the operator with the sensors, the guard force, and the duty to prevent sabotage has no authority to act on what its sensors show, while a federal installation down the road has both.

This is the cleanest example I know of a problem that looks regulatory and isn't. The Commission cannot grant by rule a power Congress has not conferred. The licensing site carries it as [LI-01](https://scubanuke.github.io/smr-licensing/#/register/LI-01-counter-uas-defeat-authority.md), and the right vehicle is a statute.

## Cyber security, and a method built for one reactor

Cyber protection under 10 CFR 73.54 turns on a sorting step: identify the digital assets whose compromise could hurt safety, security, or emergency preparedness, and protect those to a high standard. The pivot of the whole scheme is that category, the critical digital asset, and almost all of the method for identifying one lives in industry guidance the Commission has endorsed rather than in the regulation itself.

One correction belongs here, because the licensing site makes it and it costs people credibility when they get it wrong. The common account says connectivity spreads criticality, so that anything with a path to a critical asset is swept in and a campus produces an unmanageable population. That is not what the guidance says. A device that merely communicates with a critical asset is not critical for that reason alone. It is critical if its compromise could be used to compromise the critical asset, and where controls remove that path, the classification is discharged. An applicant who argues from the alarming version will be corrected.

The real strain is different. The method was designed when a site meant one reactor or two. On a campus, an asset whose compromise reaches one module and an asset whose compromise reaches all twelve receive the same designation, documented and protected the same way. The method has one label to issue and no way to say that something is critical twelve times over.

The licensing site separates the resulting problems into three, and the separation is the useful part, because each has a different owner. Which assets are critical when criticality scales with module count is a gradation the industry consensus process can be asked to build. How controls are implemented on a shared architecture once those assets are known is a second consensus-process item. And whether the threat basis reaches an adversary who establishes quiet access long in advance is not industry's question at all; only the Commission can redraw the threat. Run the first two in parallel, put the third on its own slower track, and do not couple them. A submittal that bundles all three has deferred all three.

## The trip survives; the picture may not

There is a reassuring fact in this subject, and it has to be stated exactly, because overclaiming and underclaiming both do damage.

A cyber compromise of shared instrumentation and control does not by itself defeat the plant's credited passive safety function. Reactor trip and engineered safety actuation are built to act on plant conditions through deterministic logic, independent of the digital layer. Where that logic is hard-wired, with no firmware or software, the scoping guidance excludes it from the category of digital assets outright, so it is outside the rule by definition and not by argument. The precision cuts both ways: that argument is available only for logic actually implemented that way, and a design that puts its trip logic in a programmable device cannot reach for it at all. This is a claim about a specific implementation, never a general assurance about passive designs.

What does remain is different in kind and easy to underrate. The licensing site calls it common-cause blinding: corrupted monitoring, falsified alarms, a compromised historian, against a shift crew already stretched across many modules. The plant still protects itself. The people responsible for it can no longer see what is happening or trust what they are told. The defensible position is the narrow one: the trip is not defeated, and situational awareness very much can be.

## What can be said in public

Reactor licensing happens in public, and that is not ceremony. It is how a federal decision about a hazard in somebody's community earns the standing to be accepted. Some of what a thorough security analysis contains would help an attacker. Both of those are true, and the line between them cannot be drawn by instinct or by deferring to whoever is most cautious.

Security-sensitive detail is protected as Safeguards Information, a designation of its own under the Commission's rules, separate from classified national-security information, which reaches material drawn from intelligence sources. The licensing site's point, and mine, is that over-protection is a failure mode, not a safe default. If every uncomfortable part of a safety case can be moved into a protected annex, the public record shows a design that looks better than it is. Nobody has to intend to mislead for that to happen. Each classification call can be defensible while the record as a whole stops supporting the trust placed in it. A residual declared into a protected annex has been declared to the people who already knew and withheld from the people who carry it.

The answer in this body of work is structural, not a judgment applied document by document. Class-level instruments are site-neutral and stay public: the methods, the architecture, the barriers credited, the gaps admitted. Site-specific derivatives, where the actionable detail accumulates, are protected from the start. The test underneath is whether a passage would materially aid an attack on a specific facility. Sort the material that way when it is written, and the formal review before docketing is a confirmation rather than a rewrite.

## What the design basis does here

At this step the design basis has to answer to a second world, against an adversary written down by someone else, and it has to do it partly in public. It names the target sets it denies, the digital assets it protects and the scaling it cannot yet express, the protective functions that survive because of how they are built, and the blinding that remains. And it keeps its admitted gaps on the public side of the line. That last choice is the one most easily made wrong, and the one that decides whether the public record deserves the trust it asks for.

## Beyond the reactor

The trip that survives a compromise because it acts on what it measures, with nothing on the digital side able to stop or start it, is what this body of work calls Local Sovereignty, and it is the property I would most want any protective function in a control room to have once AI arrives there. The blinding is the residual I worry about most. An AI system advising operators is part of their picture of the plant. If it is wrong, or made to be wrong, the protection may still hold while the people in charge lose the ability to know it. The narrow position from this lesson carries over exactly. Say what survives and why, by construction, and say what can still be lost, which is the operators' view.

## Where this comes from

This lesson draws on the licensing site's module *Security Licensing*, and in particular its units *The Design-Basis Threat and Physical Protection*, *Cyber Security under 10 CFR 73.54*, and *Safeguards Information*, with the register entry LI-01. It says nothing the site has not already published. The site is *[Licensing the Small Modular Reactor: A Course and an Issue Register](https://doi.org/10.5281/zenodo.22753013)*. It is not legal advice, and nothing in it has been through NRC review. Where a regulation governs, the regulation governs.

---

## Where this sits in the course

This set teaches from the licensing site rather than from the course's own modules, and the site is the authority on everything it holds. Three threads connect back here. The seam between safety and security that the lesson says is governed in its own right is the subject of the course note on the [safety and security interface](../../resources/course-notes/M03-CN-01-safety-security-interface.md). The property that lets a trip survive a digital compromise is taught in the OT track's [Local Sovereignty](../../branches/ot-track/05-local-sovereignty-aurora-disruptor.md). And the adversary the design-basis threat may not reach is the organization introduced in Set Two's [first lesson](../set-2-what-its-for/01-the-adversary-is-an-organization.md).

## In this set

Previous lesson: [The Ring on the Map](05-the-ring-on-the-map.md). Next lesson: [A Postulate, Not a Probability](07-a-postulate-not-a-probability.md).

[Set Three: What It Takes to License It, overview](README.md) · [All lessons](../README.md)

## Revision record

21 December 2026: drafted for placement in the course ahead of its Substack companion on 23 January 2027, from the licensing site's module *Security Licensing* and its register entry LI-01, confined to what that site has published. Placed for the author's approval at course version 1.12.

22 December 2026: the date of its Substack companion moves from 23 January 2027 to 16 January 2027, on the author's schedule for the set, at course version 1.13. The lesson text is unchanged.
