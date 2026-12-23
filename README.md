<div align="center">

<img src="./assets/hero-banner.svg" alt="cracked-kids-game-maker — Developmental psychology, toy-first craft, and COPPA-safe kids' game engineering" width="100%" />

# cracked-kids-game-maker

**An AI agent skill that turns coding and design agents into a children's play scientist, toy-first game designer, pediatric UX specialist, systems architect, and parent-trust monetization strategist.**

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-Ready-F59E0B?style=for-the-badge&labelColor=0F172A&logo=sparkles&logoColor=white)](#quick-start)
[![Age Bands](https://img.shields.io/badge/Ages-2--13-38BDF8?style=for-the-badge&labelColor=0F172A)](#the-six-pillars)
[![References](https://img.shields.io/badge/References-5_Modules-34D399?style=for-the-badge&labelColor=0F172A)](#project-structure)
[![Stars](https://img.shields.io/github/stars/Otterdays/cracked-kids-game-maker?style=for-the-badge&labelColor=0F172A&color=FB7185&logo=github&logoColor=white)](https://github.com/Otterdays/cracked-kids-game-maker/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/Otterdays/cracked-kids-game-maker?style=for-the-badge&labelColor=0F172A&color=818CF8)](https://github.com/Otterdays/cracked-kids-game-maker/commits)

<p align="center">
  <a href="#highlights">Highlights</a> &nbsp;·&nbsp;
  <a href="#the-six-pillars">The Six Pillars</a> &nbsp;·&nbsp;
  <a href="#workflow">Workflow</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="#usage">Usage</a> &nbsp;·&nbsp;
  <a href="#project-structure">Structure</a>
</p>

</div>

---

## Highlights

Built for designing, prototyping, engineering, auditing, or monetizing any game, digital toy, or interactive play experience for ages 2–13.

| Capability | What It Enforces |
| :--- | :--- |
| **Developmental Contract** | Locks one primary age band (`2–4`, `5–7`, `8–10`, or `11–13`), play archetype, sensory profile, input surface, and revenue model before any code or art. |
| **Toy-First Prototyping** | Applies Miyamoto's toy-first rule, wordless *Kishōtenketsu* beat flows, combinatorial reactivity, and pentatonic multimodal juice. |
| **Pediatric Ergonomics** | Specifies physical touch targets (`>= 14mm` for ages 2–4, `>= 12mm` for 5–7, `>= 10mm` for 8–10), hit-slop padding, and zero-reading onboarding. |
| **Neuro-Inclusive UX** | Defaults to forgiving hitboxes, magnetic snap, no timed double-taps, calm audio/flash toggles, and indirect kid playtesting protocols. |
| **Chaos-Resilient Engineering** | Covers palm rejection, spam-tap idempotency, coyote time (`120–200ms`), action buffering (`120–180ms`), offline-first saves, and SDK hygiene. |
| **COPPA & Store Compliance** | Aligns monetization with randomized Parental Gates, 7-day trials / expansion packs, Apple Kids Category, Google Families Policy, and FTC/COPPA rules. |

---

## The Six Pillars

`SKILL.md` loads focused reference modules on demand as you move through each phase of game creation:

| Pillar | Focus | Reference Module |
| :--- | :--- | :--- |
| **1. Developmental Play Science** | Age-band matrix, Piaget, Vygotsky ZPD, SDT, zero-shame failure states | [`developmental-psychology.md`](./references/developmental-psychology.md) |
| **2. Toy-First Design & Sensory Juice** | Toy-first greyboxing, *Kishōtenketsu*, combinatorial toy-boxes, pentatonic audio | [`game-design-and-juice.md`](./references/game-design-and-juice.md) |
| **3. Pediatric Ergonomics & Neuro-Inclusive UX** | Touch-target mm specs, Fitts's Law, dyspraxia/ADHD/sensory support | [`pediatric-ux-and-accessibility.md`](./references/pediatric-ux-and-accessibility.md) |
| **4. Kid-Proof Engineering & State Architecture** | Chaos-resilient input, `(Verb, Target) -> Reaction` tables, offline-first persistence | [`engineering-architecture.md`](./references/engineering-architecture.md) |
| **5. Parent-Trust Monetization & Compliance** | Dual-audience funnels, Parental Gates, COPPA, Apple Kids, Google Families | [`monetization-and-compliance.md`](./references/monetization-and-compliance.md) |
| **6. Child-Centric Playtesting Protocol** | Indirect feedback framing, unassisted first-contact observation, friction logging | [`pediatric-ux-and-accessibility.md`](./references/pediatric-ux-and-accessibility.md#playtesting-with-kids-protocol) |

---

## Workflow

```mermaid
flowchart LR
    A["1. Developmental Contract"] --> B["2. Toy-First Greybox"]
    B --> C["3. Kishotenketsu & Depth"]
    C --> D["4. Multimodal Juice"]
    D --> E["5. Kid-Proof & COPPA Audit"]
```

> [!IMPORTANT]
> Every design or build begins by locking a single primary age band — never a vague `"ages 3–12"` target.

---

## Quick Start

Install globally into your Agent Skills directory (works with Antigravity, Claude Code, Codex, and other Agent Skills-compatible hosts):

```bash
git clone https://github.com/Otterdays/cracked-kids-game-maker.git ~/.agents/skills/cracked-kids-game-maker
```

<details>
<summary><strong>Workspace-Local Install or SSH Clone</strong></summary>

```bash
# Project-local install
git clone https://github.com/Otterdays/cracked-kids-game-maker.git .agents/skills/cracked-kids-game-maker

# Or global install over SSH
git clone git@github.com:Otterdays/cracked-kids-game-maker.git ~/.agents/skills/cracked-kids-game-maker
```

</details>

---

## Usage

Once installed, prompt your agent to design, build, or audit any children's game:

```text
Use cracked-kids-game-maker to design and build an offline-first, Montessori-inspired digital toy-box for ages 3–5.
```

```text
Design a wordless Kishotenketsu level sequence and combinatorial interaction matrix for a cozy creature-bakery game for ages 5–7.
```

```text
Audit this Unity/Canvas kids' game for pediatric ergonomics, game feel, and Apple Kids Category + COPPA compliance.
```

### Expected Outputs by Task Type

- **Design:** Locked Developmental Contract, Core Toy Verb & Interaction Matrix, Wordless Onboarding & *Kishōtenketsu* Beat Sheet, Pediatric UX/Juice Spec, and Kid-Proof Architecture + Monetization Plan.
- **Build / Code:** Working, kid-proofed code with forgiving input, multimodal juice, zero-text affordances, instant persistence, and a randomized Parental Gate stub where commerce/settings exist.
- **Audit:** Pillar-by-pillar review flagging store-rejection and COPPA risks first, paired with concrete code and design fixes.

---

## Project Structure

```text
cracked-kids-game-maker/
├── assets/
│   └── hero-banner.svg                   # GitHub-safe SVG hero banner
├── references/
│   ├── developmental-psychology.md       # Age-band matrix (2–13), Piaget/Vygotsky/SDT, Flow
│   ├── engineering-architecture.md       # Chaos-resilient input, reaction matrices, offline-first
│   ├── game-design-and-juice.md          # Toy-first prototyping, Kishotenketsu, pentatonic juice
│   ├── monetization-and-compliance.md    # Parental Gates, dual-audience funnels, COPPA/store rules
│   └── pediatric-ux-and-accessibility.md # Touch target specs, Fitts's Law, kid playtesting
├── README.md                             # Repository overview and install guide
└── SKILL.md                              # Core operating manual & 6-pillar workflow
```

---

## Anti-Pattern Kill List

The skill explicitly rejects common kids'-game failures:

- Text-wall tutorials on launch instead of interactive wordless affordances.
- Adult-sized buttons (`< 9mm`) or cramped corner traps that violate pediatric Fitts's Law.
- Harsh `"GAME OVER"` / progress-wipe screens instead of funny, reversible bounce-backs.
- Static parental gates (e.g., `2 + 2 = ?`) instead of randomized grown-up challenges.
- Nagging pop-ups, fake urgency timers, loot boxes, or uncertified tracking/ad SDKs.
- Unreactive background scenery that breaks magic when kids tap everything.

---

<div align="center">

<sub>No license file is currently included in this repository. &nbsp;·&nbsp; <a href="#cracked-kids-game-maker">Back to top</a></sub>

</div>
