# Game Design, Toy-First Craft & Multimodal Juice Reference

Great kids' games aren't "dumbed-down adult games." They are masterclasses in tactile craft, wordless clarity, emergent discovery, and sensory delight.

---

## 1. Miyamoto's Toy-First Prototyping

Before designing a title screen, progression map, currency, or storyline:
1. Spawn the player/cursor and **one core interactive object** in an empty room.
2. Spend 80% of early iteration tuning how that single verb *feels*:
   - Acceleration, deceleration, spring damping, bounce restitution, squash-and-stretch, sound pitch, and micro-delay.
3. **The 3-Second Smile Test:** Hand the greybox toy to a child (or test it blind yourself). If just moving, tapping, flinging, or stacking the basic object doesn't spark an immediate giggle or curiosity loop within 3 seconds, *do not build content on top of it*. Fix the toy first.

**Core Toy Verbs That Never Fail Kids:**
- **Transform:** Feed food → character's face/color/size morphs hilariously; dip object in paint/slime/sparkles.
- **Combine:** Drag any two items into a pot, machine, or character's hands → predictable logic + absurd surprise outcomes.
- **Build & Knock Down:** Stack physics blocks, assemble goofy vehicles/creatures, test them on ramps, watch them hilariously wobble and crash without penalty.
- **Hide & Reveal (Peek-a-Boo Evolution):** Tap bushes, lift flaps, dig sand, open drawers → surprise creatures, secret costumes, or hidden toys (scales from toddler peek-a-boo to 10-year-old secret-hunting in *Astro Bot* and *Zelda*).
- **Locomotion Toy:** Bouncy jumping, swinging, rolling, flying (Kirby float), driving squishy suspension vehicles.

---

## 2. Wordless Kishotenketsu (起承転結) Level & Mechanic Design

Adapted by Nintendo (*Super Mario 3D World*, *Kirby*, *Astro Bot*) from classical four-act storytelling, **Kishotenketsu** teaches complex mechanics with **zero text tutorials**:

| Beat | Purpose | Concrete Example (Bouncy Mushroom Mechanic) |
| :--- | :--- | :--- |
| **1. Ki (Introduction)** | Introduce ONE mechanic in a completely safe, zero-penalty space where curiosity guarantees discovery. | A giant bouncy mushroom sits right in front of the player on flat ground. Touching it launches them upward with a joyful *boing* and floating sparkles. |
| **2. Shō (Development)** | Repeat the mechanic with gentle variation or mild elevation/timing so the child builds confidence. | Three mushrooms form a staircase up to a high ledge with a fun collectible or funny sleeping critter. |
| **3. Ten (Twist)** | Subvert or combine the mechanic unexpectedly—creating an "OH!! THAT'S SO COOL!" moment. | A mushroom is mounted on a moving turtle's back, OR bouncing onto a giant mushroom makes it launch a rain of fruit that wakes up a sleepy bear. |
| **4. Ketsu (Resolution)** | Let the player execute a celebratory, high-expression finale using everything they just mastered. | A rhythmic chain of bouncing mushrooms sends the player soaring through a ring of musical chimes straight into the victory slide. |

**Rule of One New Toy Per Scene:** Never introduce two unfamiliar mechanics simultaneously for ages under 8.

---

## 3. Combinatorial Toy-Box Systems (Toca Boca / Minecraft / Zelda Philosophy)

What makes kids replay a game for *hundreds of hours* without manipulative grind loops? **Combinatorial reactivity.**

Instead of scripted one-off animations, give objects **properties** and **interaction rules**:
- **Properties:** `edible`, `wearable`, `stackable`, `bouncy`, `wet`, `hot`, `musical`, `magnetic`, `silly`.
- **Cross-Reactions:**
  - Put *any* `wearable` (even a bucket or a fish!) on *any* character's head → it fits and changes their expression.
  - Put *any* `edible` into a blender, oven, or microwave → creates a real visual mashup (spicy ice-cream soup → character breathes cartoon fire and laughs).
  - Tap *background scenery* (clouds, lamps, frogs, paintings) → clouds puff rain, lamps toggle day/night, paintings blink.
- **Golden Rule of Dead Taps:** In a kids' game, **nothing visible in the playfield should feel completely dead**. Even non-essential props should give a tiny wiggle, squish, or soft sound on tap.

---

## 4. Multimodal Juice & Game Feel Specification

"Juice" is the high-craft sensory feedback that transforms sterile inputs into magical physical objects.

### Visual Juice
- **Squash & Stretch:** On tap-down, compress `scaleX: 1.15, scaleY: 0.85` over 60ms; on release/bounce, spring overshoot `scaleX: 0.90, scaleY: 1.12` settling via damped spring physics (`stiffness`, `damping`)—never rigid linear tweens.
- **Anticipation & Follow-Through:** Before a big jump or pop, 2–4 frames of wind-up crouch makes the launch feel 3x punchier.
- **Expressive Eyes & Micro-Reactions:** Characters should track the cursor/dragged object with their eyes, open their mouths expectantly when food approaches, and widen their eyes in delight on surprises. Eyes alone double emotional attachment.
- **Tactile Particles:** Confetti, bubbles, dust puffs, water splashes, and musical notes spawned directly at the point of contact—tuned cleanly so they never obscure the playfield.

### Audio Juice (The Secret Weapon)
Audio carries 50%+ of perceived delight in kids' games:
- **Pentatonic Pitch Mapping:** Map rapid taps, combos, or scattered toys to notes in a **major pentatonic scale** (e.g., C4, D4, E4, G4, A4, C5, D5, E5). Because pentatonic intervals never clash dissonantly, a 3-year-old mashing the screen literally composes pleasant music!
- **Pitch Escalation on Streaks/Combos:** Increment semitone/scale step with each consecutive collection or bounce—instant visceral thrill without needing a score counter.
- **Micro-Variation:** Randomize SFX playback pitch by `±5–8%` and cycle 3–4 recorded foley variants so repeated taps never sound robotic or annoying to parents sitting nearby!
- **Parent-Ear Test:** Would a parent listening from the kitchen for 20 minutes go insane? Avoid shrill loops, piercing whistles, and repetitive loud voice clips. Warm marimba, woodblock, soft synth plucks, and gentle acoustic foley win parents over instantly.

### Haptic Juice (Mobile / Controller)
- Light impact tick on button press/snap.
- Soft elastic pulse on bounce or bubble pop.
- Gentle celebratory rumble on big discoveries.
- Always respect system haptic settings and provide an in-app toggle.

---

## 5. Zero-Reading Onboarding & Co-Play Design

### Onboarding Rules
1. **Launch straight into play:** Title screen = at most a giant bouncy Play icon over a live, interactive animated scene (even tapping the title letters makes them bounce and giggle!).
2. **No walls of text, ever.** Use visual affordances + animated motion cues + short friendly voiceover (optional/toggleable, localized cleanly or replaced with expressive gibberish like *Animal Crossing* / *Simlish* / *Toca Boca* so the game works globally in every language!).
3. **Expressive Gibberish Advantage:** Voice-acted nonsense ("bleep-bloop", cheerful giggles, musical character babble) eliminates localization bottlenecks AND works identically for pre-literate kids worldwide.

### Asymmetrical Co-Play ("Parent/Sibling Helper Mode")
Design for shared couches and tablets:
- **Multi-touch sandbox support** (ages 2–7 on tablets): Let a parent or sibling drag toys simultaneously on the same screen without breaking single-focus mechanics.
- **Helper Companion (ages 5–10):** Like *Super Mario Galaxy*'s star-bit cursor or *Kirby*'s invincible Bandana Dee—a second player can drop in anytime to grab collectibles, stun obstacles, or bounce Player 1 upward, with zero penalty if Player 2 stops pressing buttons.
- **Conversation Sparks:** Build weird, funny moments that make a child turn the screen around and yell *"MOM, LOOK WHAT I MADE!"* (e.g., putting a pineapple on a dinosaur's head). That moment is the single highest-converting marketing engine in kids' games.
