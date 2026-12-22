# Course Map — Design Basis for AI Governance

**Version 1.13.** This is the syllabus for the complete course; the folders mirror it.

The through-line is the **method** — how a design basis is derived and how a facility class is carved. The energy, nuclear, and data-center material are worked examples hanging off that spine, not the only supported paths.

> **The framework this course teaches from.** The instrument series behind the course — the ISA Parent Framework, the Tiered Assessment Framework, the Command Broker corpus, and the DBA sector series — is mapped in the **[AI Governance Series Overview](https://scubanuke.github.io/publications/AI_Governance_Series_Overview.pdf)** on the canonical Publications mirror. Start there for the document inventory and how the pieces relate.

---

## Lessons — a second way in

Beside the course's own path sit the **Lessons**, short pieces that first ran on Substack and teach the body of work one idea at a time. They run in sets, each set answering one question over as many lessons as it needs. Set One, *How the Work Fits Together*, is complete at four lessons; Set Two, *What It's For*, is under way; Set Three, *What It Takes to License It*, teaches from the SMR licensing site over eight lessons, all now in place, with their Substack companions to follow. The lessons are not required for the capstone. Set One also carries learning objectives on each lesson and two companion pages, one for instructors and one for asset owners and system engineers. Each lesson page ends by pointing to the modules it draws on, and the [Lessons index](lessons/README.md) lists every set.

---

## Core — everyone walks this (sector-agnostic method)

### Module 0 — Orientation and the founding gap
The hook: the National Infrastructure Protection Plan never required any sector but nuclear to define a formal design basis. Most of critical-infrastructure protection has run without the discipline that makes safety engineering rigorous. **The learner picks their sector here**, and it threads through everything after.
Closes with: *In Your Sector.*

### Module 1 — What we're actually governing
The generative / agentic / autonomous taxonomy, and why conflating the three wrecks governance reasoning. The accessible on-ramp that grounds the vocabulary before the method arrives.
**Physically split:** a stable conceptual unit (autonomy crossing into safety-critical is *the* governance-relevant boundary) and a separate, dated snapshot unit holding current examples. See `CONVENTIONS.md`.
Closes with: *In Your Sector.*

### Module 2 — Consequence-driven thinking
The CCE / CIE lineage and the shift from vulnerability-first to consequence-first. The mental move everything downstream depends on.
Closes with: *In Your Sector.*

### Module 3 — Design basis methodology
The crown jewel. What a design basis is, borrowed from nuclear safety, and how you derive one: the consequence-anchored root and the bounded adversary envelope. DBA into DBA-MA. The module teaches the method, then instantiates it **twice**.
**The keystone unit — Two Design Bases:** a facility where AI operates has *two* design bases, not one. The facility-class design basis (FC-DB) and the AI design basis (AI-DB) inherit the same consequence root but diverge on the adversary envelope — which is exactly why the AI needs its own DB rather than being covered by the facility's. The seam between them is the Bright Line. This unit is written out, not stubbed.
**The companion unit — Merging the Two Design Bases:** two bases meeting at a seam is an architecture, not yet a method. What is inherited is consequence, not authority: at the seam the bases are co-equal, and neither settles a collision by outranking the other. The merge is therefore a *managed interface* — an assignable duty to detect conflict before acting, with the Command Broker as the arbiter when the collision surfaces at runtime. This unit also carries the operational payoff: the AI-DB is the source document from which contract requirements and the acceptance test plan are derived. Written out, not stubbed.
Closes with: *In Your Sector.*

### Module 4 — The governance primitives (the AI-DB toolkit)
Reframed as the **machinery of the AI design basis**, all sitting on the Bright Line seam from Module 3. Bright Line Criteria (the seam itself), the criticality-band model (the AI-DB's severity scale, measured against inherited consequences), and the Command Broker (the qualified human who authorizes across the Bright Line in operation, with the Gate that enforces it). Not a grab-bag of primitives — the toolkit that builds and enforces the second design basis.
Closes with: *In Your Sector.*

---

## Bridge — everyone

### Module 5 — Sectors, applicability, and facility classes
What a facility class is and how one gets carved: the strategic-significance boundary and the four-filter applicability gate. Worked examples from the author's own carve-outs — LNG as a standing class, oil marine terminals on strategic significance, data centers as the newest. The open **OI-O5 / OI-G9** strategic-versus-deliverability question is presented here as a live example of the exact reasoning an advanced learner should practice. This is where the chosen sector stops being cosmetic and the learner maps their sector onto the method.

---

## Branch — pick one

### OT track
Design-basis derivation in depth and the assessment machinery: the TAF (criticality bands and error classes), IEEE V&V, 62443 mapping, Command Broker and Bright Line at the architecture level, and Local Sovereignty with the Aurora Disruptor as the canonical case. Prepares the learner to **produce a design basis or assessment**.

### Policy track
Consequence and governance analysis: the Democratic Safeguards material (Autonomous Influence Broker, AI-enabled market manipulation), the three deterrence forms, and the standards-gap argument. Prepares the learner to **produce a governance and consequence analysis**.

---

## Capstone — both branches, same target, both design bases

Pick a real facility in your sector. **Both design bases are required of both branches.** OT learners *derive* both the FC-DB and the AI-DB and show the Bright Line seam between them; policy learners *analyze* both — the facility's consequence set and the AI's inherited-plus-extended set — and the governance gap each implies. A capstone that produces only one design basis is the incomplete answer the course exists to prevent. A shared rubric gates on both-DBs-present, then grades the fundamentals — consequence-anchored root, inherit-and-diverge, bounded adversary envelope, criticality banding, and the managed seam between the two bases — with the branch-specific deliverable on top.
