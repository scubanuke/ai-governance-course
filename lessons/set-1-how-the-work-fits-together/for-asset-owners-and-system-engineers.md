# Set One: For Asset Owners and System Engineers

This page is for the people who defend and engineer electric and water facilities, reading on their own. Set One explains how this body of work fits together. This page turns each lesson toward your own facility. For each one it offers a short self-check, a step a team could take this quarter, a sentence or two you could carry to your board, and a pointer to the working material behind the lesson. It does not retell the lessons. Read each lesson first; its learning objectives open the lesson page.

Two kinds of reader will use this page, and they ask different questions. A defender asks how an adversary would get in and what they would see when it happened. A system engineer asks what the facility must withstand and where, in the control logic, a qualified person has to stay in the decision. They work the same facility and should read together, so each step below is given twice, once for each.

The examples start with electric power and water, because those are the sectors the course's worked examples and the published reference events cover most fully. Other sectors will follow. Nothing on this page is a compliance requirement, and none of it replaces what NERC's reliability standards or America's Water Infrastructure Act already require of you. It is meant to show where those obligations stop short of what a deliberate adversary, or an AI that proposes actions, would test.

## Lesson 1 — A Gizmo, Some Accidents, and Someone Who Means It

**Would it happen here?** Can you state what your facility is for in one sentence that does not mention safety? Which of your safe states depend on off-site power, fuel or chemical deliveries, outside repair crews, or a remote connection to someone who can help? Where does the same software or firmware version run in every redundant channel, so that one action could defeat all of them? And is any optimizer, AI or otherwise, rewarded for output inside the band between normal operation and your administrative limits?

**What to do now.** *If you defend the facility,* list the communications paths you would rely on to call for help during an event, and mark which of them an adversary could deny. Then find the components that run one version across every redundant channel, and treat each as a single target rather than as diversity. *If you engineer it,* pick one safe state and write down how long the facility holds it with nothing arriving from off site. Wherever the answer is "until help comes," you have found a place where the accident layer passes and the adversary layer does not.

**For the board.** "Our facility is designed to survive accidents on the assumption that help arrives. A deliberate attacker takes that assumption away. We are finding out how long we can hold a safe condition on our own, and what it would take to hold it longer."

**Go deeper.** *[Worked Example — The Northgate Control Center](../../resources/worked-example-northgate-bulk-electric.md)* and *[Worked Example — A Water Treatment Plant](../../resources/worked-example-water-treatment.md)* walk the three layers through a real-shaped facility in each sector. For an event that tested a substation against an adversary who meant it, read *[The Attack on the Metcalf Transmission Substation](https://scubanuke.github.io/cikr-design-basis/events/dba-es-re-1.html)*; for water, *[The Minnesota Water Campaign](https://scubanuke.github.io/cikr-design-basis/events/dba-w-re-1.html)*. Each reference event closes with its own section for asset owners.

## Lesson 2 — Define It Once

**Would it happen here?** Take your protective relays and safety interlocks one at a time. Could anything reachable from a network stop one, delay it, trigger it, or change its setting without a deliberate, recorded act by a qualified person? Do your own documents use "envelope" both for the range you normally operate in and for what someone has authorized in advance? And do your procedures, drawings, and vendor documents each define the same critical term in their own words?

**What to do now.** *If you defend the facility,* inventory every place a protection setting can be changed remotely, at a substation relay or at a treatment plant's chemical-feed and high-level interlocks, and confirm that each change requires a deliberate, recorded act by a named, qualified person. *If you engineer it,* test one protective function against the lesson's three conditions for Local Sovereignty: it acts on physical law, it sits with the equipment it protects, and nothing reachable can stop, delay, or trigger it. Write down the result, and the one design change that would take the property away.

**For the board.** "Some of our protection works on physics alone, and no one who breaks into our computers can stop it. Some protection we thought worked that way does not. We are finding out which is which."

**Go deeper.** *[Local Sovereignty: The Aurora Disruptor](../../branches/ot-track/05-local-sovereignty-aurora-disruptor.md)* in the course's OT track, and *[Bright Line Criteria](../../core/module-4-governance-primitives/00-bright-line-criteria.md)* in Module 4. *[The Oldsmar Water Treatment Incident](https://scubanuke.github.io/cikr-design-basis/events/dba-w-re-2.html)* and *[Hacktivist Attacks on Small Water Systems](https://scubanuke.github.io/cikr-design-basis/events/dba-w-re-3.html)* are worth reading with the lesson's test in mind. The definitions themselves are in the [Foundational Definitions](https://doi.org/10.5281/zenodo.22181028).

## Lesson 3 — A Rule Has to Earn It

**Would it happen here?** When a relay setting or a chemical dosing setpoint changes, how many places still carry the old value: the settings file, the one-line or process diagram, the procedure, the training material, the HMI screen, the vendor's copy? Who is told when it changes? And when someone brings a stale copy up to date, is the old copy kept first, so that anything it knew that the new one did not is not simply lost?

**What to do now.** *If you defend the facility,* after the next configuration change, search for the old value everywhere it might be used, not only where it is defined, and see what the search finds. *If you engineer it,* name one authoritative source for each family of settings and make every other document point to it rather than repeat the number. Before a document leaves your hands, read it end to end once, as a separate act, asking only whether it is right.

**For the board.** "The errors in our documents hide in the places nobody thought to update. We are making each critical value live in one place, and checking where it is used, not just where it is written."

**Go deeper.** The course's own *CONVENTIONS* page is a working example of a small rule set kept this way. The post *[What Do You Mean by That?](https://timroxey.substack.com/p/what-do-you-mean-by-that)* tells how one table row carried a wrong definition into four documents.

## Lesson 4 — One Model, Many Rulebooks

**Would it happen here?** Which rulebooks govern automation at your facility today: NERC's reliability standards for bulk electric system assets, the risk and resilience assessment and emergency response plan that America's Water Infrastructure Act requires of community water systems serving more than 3,300 people, and ISA/IEC 62443 wherever you write it into what you buy? Does any of them say which individual actions an AI or other automation may take on its own, and which a qualified person must authorize first?

**What to do now.** *If you defend the facility,* list the automated actions that change the physical state of the plant, and mark which of them would cause harm if they were performed wrong. *If you engineer it,* before you buy or build AI for control, write down where the Bright Line falls for each action it could propose, one action at a time, and what would enforce the authorization above it. Settle that in the specification, not after the system is running.

**For the board.** "The rules we follow govern our systems and our organization, not the individual actions an AI might take. Before we put AI anywhere near control, we will decide which of its actions a person has to approve, and build that in."

**Go deeper.** *[Command Broker and Bright Line at the Architecture Level](../../branches/ot-track/04-command-broker-bright-line-architecture.md)* and *[Mapping to ISA/IEC 62443](../../branches/ot-track/03-62443-mapping.md)* in the OT track, and *[The Criticality-Band Model](../../core/module-4-governance-primitives/01-three-tier-criticality.md)* in Module 4. The post *[Tools You Can Run on a Tuesday](https://timroxey.substack.com/p/tools-you-can-run-on-a-tuesday)* shows the same ideas brought down into a compliance calendar.

## Taking it further

When the four self-checks have been answered for your facility, the course's *[Select Your Facility](../../capstone/00-select-your-facility.md)* is the next step: it walks one facility of your own through the whole method. The sector pages of the *[CIKR Design Basis Examples](https://scubanuke.github.io/cikr-design-basis/)* site carry every published reference event for your sector, each with its annex for asset owners.

The author would welcome hearing where this page does not fit the way your facility actually runs.

---

## Revision record

29 November 2026: first placed in the course at version 1.8, approved by the author as a first draft to be revised as readers use it.
