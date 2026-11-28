# The Adversary Is an Organization

*Four lessons on what this body of work is for. The first one is about who is on the other side, and why a model of their org chart beats a catalog of their malware.*

*First published on Substack on 18 November 2026 as [The Adversary Is an Organization](https://timroxey.substack.com/p/the-adversary-is-an-organization). The text below is the lesson as published there.*

*Lessons · Set Two: What It's For · Lesson 1 of 4 · the adversarial team model · 18 November 2026*

The first set of lessons was about what this body of work is. [The layers](../set-1-how-the-work-fits-together/01-a-gizmo-some-accidents-and-someone-who-means-it.md) of a design basis, [the definitions](../set-1-how-the-work-fits-together/02-define-it-once.md) written once and cited everywhere, [the rules](../set-1-how-the-work-fits-together/03-a-rule-has-to-earn-it.md) that keep a large set of documents honest with one another, and [the document](../set-1-how-the-work-fits-together/04-one-model-many-rulebooks.md) that carries all of it to the people who write the rulebooks. Four lessons, and at the end of them you could see the shape of the thing.

This second set is about what it is for. And since every piece of it exists because somebody organized themselves to do harm on purpose, the place to start is with them.

## The wrong noun

Most people who defend critical infrastructure were trained to study the wrong noun. We study attacks. We collect malware samples, we map techniques, we write indicators, and we file it all under the name of whatever tool we found on the wire. That work matters. But it quietly teaches a habit that gets defenders into trouble: it encourages us to think of the threat as a thing — a piece of code, an exploit, an incident — rather than as a who.

Years ago, in the early days of standing up the electricity sector's information-sharing center, I had a group of analysts who needed to learn how to think about the who. I built them a simple model to do it. It divides any sophisticated adversary into three functional elements. It is deliberately crude, and it leaves out most of the real complexity of a nation-state cyber organization. It has also held up, through two grid attacks in Ukraine and a safety-system attack in the Middle East, better than almost anything else I have handed an analyst.

## Why the organization and not the attack

A capable adversary going after infrastructure is not one clever person at a keyboard. It is an organization, and like any organization it has a division of labor. Different people, with different skills, doing different jobs, answering to someone who set the objective. When you look at an incident and see only the malware, you are looking at the fingerprints of one of those jobs and mistaking it for the whole enterprise.

That mistake has defensive consequences, and they are the subject of this whole set. If you believe the threat is a tool, you defend by blocking the tool. If you understand the threat is an organization with specialized teams, you can defend against each team on its own terms — and you discover, usefully, that the three are vulnerable to completely different kinds of pressure. One of them is barely reachable by anything a utility can do, and is reachable by things a legislature can do.

The model has three elements.

## Doctrine Commanders

At the top sit what I call the Doctrine Commanders. They do not touch a keyboard against your network. Their job is to take a strategic objective handed down by national or criminal leadership — economic pressure, coercion, military advantage, a demonstration of reach — and turn it into specific missions that the teams below them can execute.

The Doctrine Commander decides which sector to go after, what effect to pursue, and how to sequence operations so that a campaign adds up to more than its individual incidents. That requires understanding both sides of the problem: what the adversary's leadership wants, and what your infrastructure is actually made of and where it is weak. It is a strategic role, and it is the one furthest from anything your security operations center will ever see.

## Access Teams

Access Teams get in and stay in. They are network exploitation specialists, and their mission is initial entry followed by persistence. They phish. They exploit the unpatched system facing the internet. They pivot, they map the network, they find the high-value systems, and they harvest the credentials that let them move laterally and escalate privilege. Then they build in redundancy, so that if you find and remove one of their footholds, others remain.

The thing to understand about an Access Team is its patience. In the first Ukraine attack, the adversary was resident in the utility networks for months before anything happened to the grid. During that time they were not causing outages. They were learning the terrain, quietly, and handing the keys to the team that would use them. Dwell time is not a failure of their tradecraft. It is their tradecraft.

## Consequence Teams

Consequence Teams produce the effect. Here is the distinction that makes the whole model worth teaching: an Access Team's expertise is your network, but a Consequence Team's expertise is your plant. They have to understand how the infrastructure actually works — the control systems that drive the physical process, the way systems depend on one another, the protective devices that exist to keep equipment from destroying itself, and how a real operator would respond when something starts to go wrong.

That domain knowledge is what separates a deliberate effect from random disruption. In the Ukrainian attacks, the people executing the operation understood how the control systems moved circuit breakers, how the protective relays behaved, and how operators would react — well enough to engineer an outage rather than merely cause one. A Consequence Team is not a hacker who got lucky with a power grid. It is a power engineer who happens to work for the other side.

## Methods travel

Draw the organization this way and something becomes visible that the malware-centered view hides. The teams specialize, they are compartmented, and — this is the part people miss — they may not know what their own colleagues in the next room are doing. But they share methods. Inside a single national apparatus, tradecraft moves between teams even when the people never meet and the operations are never formally connected.

This is why I say the 2017 safety-system attack in the Middle East was related to the Ukraine grid attacks, even though the public record attributes them to different organizations within the same state. Relatedness does not require the same team. It requires a channel through which methods flow, and inside one adversary ecosystem that channel always exists. Defenders who track only named groups — this unit, that designation — will keep missing this, because the thing that propagates is not the group. It is the technique.

I should be plain that this claim goes further than public reporting supports, and about why I make it anyway. I was the lead for the deconstruction of the Ukraine attacks, Part One and Part Two, and I served on the team that analyzed the Middle East safety-system attack. What I watched across those three events was not one team getting better. It was a capability moving.

## Watching a capability spread

Put the three events in order and the movement is plain.

The first Ukraine attack, in December 2015, was executed largely by hand, and it read like a training exercise. The operators made mistakes that a confident team would not have made. Legitimate operators were able to contest control of their own equipment in real time, because the attackers had not locked them out. It was effective enough to put the lights out across several distribution utilities, but it was the work of people still learning to use live systems.

The second attack, a year later, was a different thing. The manual steps had been replaced with automation, which meant a very small team — perhaps even one person — could execute a complex operation across many points at once. The adversary had also begun probing the protective systems, the devices whose entire purpose is to prevent equipment from being damaged. That particular effort did not work. But the intent was legible: they were exploring how to suppress the safeguards, not just how to operate the switches.

Then came the Middle East, and the safety instrumented systems of a petrochemical facility — the automated protections that stand between normal operation and an explosion or a toxic release. Attributed to a different organization than the Ukraine operations, and yet it demonstrated exactly the capability the grid investigators had theorized a year earlier. The idea that you could reach past the controls and disable the safeguards was no longer a failed experiment on a relay. It was a working operation, in another sector, in another country. The method had traveled.

That is the lesson I most want a defender to take from this. The safeguards are now a target in their own right. For most of the history of industrial safety, the protective layer was assumed to be on your side — the thing that fails you into a safe state. An adversary who understands your plant well enough to suppress that layer while manipulating the process is pursuing a different category of harm than an outage. They are after damage that takes months to repair, not minutes.

## A case where one element was missing

That is the state-grade version, where all three elements are present and good at their jobs. The model earns its keep on the ordinary cases too, and it does that by telling you which element is absent.

Here is one from the water work in this body of work, and it is worth following the whole chain, because the chain is the point. There is a framework for the water sector. Under it sits a class of facility, the distribution pump station, which says what that kind of plant has to withstand. And beside those sits a reference event instrument, which takes something that actually happened and reads it backward through the design basis to see what the design basis failed to anticipate.

The event it reads is a campaign that ran from 2024 into 2026 against small water utilities in the United States and Europe, by groups presenting themselves as pro-Russia hacktivists. The governments of Denmark and Poland have said those groups act for the Russian state. In a Danish town the attackers sent one command that took system pressure to zero, and about 450 homes lost water. A day later they sent another that drove every pump to full speed, and distribution pipe burst. In Texas a tank was driven to overflow.

Now read that through the three elements. Direction was present: two governments attribute it to a state, which is a Doctrine Commander by another name. Access was present, and cheap — operator screens reachable from the internet, protected by weak or default passwords, found by sweeping for whatever was reachable rather than by choosing a target worth attacking. But the third element was essentially absent. The instrument's own reading is that the changes made were whatever the screen happened to offer, showing no knowledge of the system beyond it. The clearest evidence is in the pipe itself: under sustained overpressure the pipe fails wherever it is weakest, which means the network chose where the damage landed, not the attacker.

And the instrument states the counterfactual plainly, which is what makes it useful here. An attacker with that same access who also held the utility's network maps and asset-condition records could choose where the damage fell. That is the whole difference between a nuisance and an operation, and it is not a difference in the way in. It is a difference in who is on the other end.

That is what I mean when I say the elements need different answers. The recommendations that came out of that one event sort themselves into the three. The ones about naming a state acting behind a hacktivist label, and about treating a government's attribution as a condition the design basis has to recognize, are aimed at direction, and nothing a utility installs will touch them. The ones about getting operator screens off the internet and knowing what in your plant talks to the outside answer the Access Team. And the one I would put first answers the Consequence Team: protection out in the field that the network cannot reach, set so that the equipment physically cannot be driven past what the weakest pipe can carry, whatever the screen is told to do.

That last one works after everything else has failed. Which is the argument of this whole set, and the reason it takes three more lessons.

## What the next three lessons do

Each element faces a different kind of pressure, and knowing which one you are trying to frustrate tells you which lever to reach for. That is the rest of this set, one lesson per element.

The next lesson takes the Access Teams, which is the fight most security programs are already organized to wage, and asks what this body of work adds to a discipline that is not short of advice.

The one after takes the Consequence Teams, and it is the one I care most about, because the measures that work against them are engineering and operating measures that belong to the asset owner, and they assume you have already lost the fight to keep the adversary out. In a domain where a patient Access Team can eventually get in, the countermeasures that survive that fact are the ones I would not want a utility to be without.

The last one takes the Doctrine Commanders, and it is the only one that is not addressed to engineers. You do not reach a Doctrine Commander with a firewall. You reach him through policy — through what federal, state, and local governments are willing to require, to fund, and to impose as a cost on the people who direct this work. That lesson is about what this corpus has to say to a legislature.

## A note on the source

The model as I have set it out here is written down in an appendix of the Analyst's WorkBench, which is a working draft and not an issued document. Its own master version is still unsettled, and the integrated platform it describes is probably never going to be built in the form I first imagined. I am not linking it, because I do not link working drafts and call them reading. The model, though, does not depend on the document. It has been in use a lot longer than the appendix has existed.

---

## Where this sits in the course

The adversary this lesson describes is the one the [Bounded Adversary Envelope](../../core/module-3-design-basis-methodology/02-bounded-adversary-envelope.md) bounds. The countermeasure the lesson puts first, field protection the network cannot reach, is taught on the OT track as [Local Sovereignty](../../branches/ot-track/05-local-sovereignty-aurora-disruptor.md), and the policy lever against direction connects to [Three Forms of Deterrence](../../branches/policy-track/03-deterrence-forms.md). For the whole method carried through one water facility, a treatment plant rather than the pump station the lesson follows, see the course's [water worked example](../../resources/worked-example-water-treatment.md).

## In this set

Next lesson: Lesson 2 of this set, on the Access Teams, is being written for the course first.

[Set Two: What It's For, overview](README.md) · [All lessons](../README.md)

## Revision record

18 November 2026: published on Substack, in the Lessons section, as lesson 1 of 4 in Set Two: What It's For.

28 November 2026: carried into the course at version 1.5 from the author's published kit. The kit was checked paragraph by paragraph against the live post, and where the two differed the live post was followed. Links from one lesson to another now point to the lesson's page in the course rather than to Substack. No other change was made to the text.
