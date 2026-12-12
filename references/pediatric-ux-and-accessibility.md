# Pediatric UX, Ergonomics, Accessibility & Playtesting Reference

Children's hands, eyes, reaction speeds, and cognitive filters behave fundamentally differently from adults'. Apply concrete physical measurements—never guess from an adult mouse cursor on a 27" monitor.

---

## 1. Pediatric Touch Targets & Fitts's Law

Fitts's Law ($MT = a + b \log_2(2D/W)$) holds for children, **but both intercept ($a$) and slope ($b$) are significantly steeper** than in adults. Kids take longer to plan motor movements, exhibit more corrective jitter, and overshoot targets frequently.

### Minimum Physical Sizing Spec

| Age Band | Visual Button Size | Interactive Hitbox (with Hit-Slop) | Min Spacing Between Interactive Targets | Destructive / Navigation Button Rule |
| :--- | :--- | :--- | :--- | :--- |
| **2–4** | `>= 14–16mm` (`~88–100pt` mobile) | `+4–6mm` invisible expansion | `>= 8mm` | Keep out of primary reach; hold-to-activate (`1.5–2s`) |
| **5–7** | `>= 12–14mm` (`~72–88pt` mobile) | `+3–5mm` invisible expansion | `>= 6mm` | Visually separated from play actions; Undo always available |
| **8–10** | `>= 10–12mm` (`~60–72pt` mobile) | `+2–4mm` invisible expansion | `>= 4mm` | Confirm visually or via one-tap Undo |
| **11–13** | `>= 9–10mm` (`~48–60pt` mobile) | `+2mm` invisible expansion | `>= 3–4mm` | Standard accessible touch norms |

### Critical Physical Ergonomics Rules
1. **Finger Occlusion Offset (The "Fat-Finger Blindspot"):**
   - When a child drags an object on a touchscreen, their fingertip and knuckle completely cover the item.
   - **Fix:** Offset dragged objects **20–40px upward (above the finger contact point)** with a soft drop shadow directly under the landing zone so the child sees exactly where it will snap!
2. **The Corner/Edge Inversion:**
   - Desktop corners are fast because a mouse stops at the bezel. Touchscreen corners are *hard* for small hands—overshooting misses the glass or hits OS home/notification gestures.
   - **Fix:** Place primary actions in the **central and lower-middle thumb/finger sweep zones**. Keep safe inset margins (`>= 24–36pt`) away from OS swipe bars and notches.
3. **Accidental Palm & Edge-Grip Rejection:**
   - Kids grip tablets tightly with thumbs wrapping onto the screen bezel.
   - **Fix:** Ignore passive stationary contacts near screen borders (`< 16px` from edge or large touch radius/palm area) so a gripping thumb never steals focus or freezes dragging!

---

## 2. Gesture Viability Matrix by Age

| Gesture | Ages 2–4 | Ages 5–7 | Ages 8–10 | Engineering Fix if Used |
| :--- | :--- | :--- | :--- | :--- |
| **Single Tap** | Excellent | Excellent | Excellent | Fire on `pointerdown` for tactile toy taps (feels instant), or forgiving `pointerup` for navigation |
| **Hold / Long Press** | Fair (only with visual fill progress) | Good | Excellent | Show circular radial progress + rising audio pitch |
| **Simple Swipe / Flick** | Good (large forgiving thresholds) | Excellent | Excellent | Low velocity threshold + wide directional cone (`±45°`) |
| **Drag & Drop** | **Fragile** (kids lift finger mid-drag!) | Good (with snap) | Excellent | Add **magnetic snap radius** (1.5x–2x target size) AND **tap-to-pick-up / tap-to-place** fallback! |
| **Double Tap** | Avoid | Fragile | Good | Never gate core mechanics on timed double-taps |
| **Pinch / Two-Finger Rotate** | Avoid | Fragile | Good | Offer single-finger scale/rotate handles or preset size buttons |
| **Virtual Dual-Stick** | Never | Hard | Good | Use direct touch-to-move, tap-to-go, or single-finger floating joystick |

---

## 3. Input Forgiveness Engineering Constants

Make the player feel like a genius even when their timing is imprecise:

- **Coyote Time:** `120–200ms` after walking off a ledge where jump still triggers (use `160–200ms` for ages 5–7).
- **Input / Jump Buffering:** `120–180ms` before landing where pressing jump queues an immediate jump upon touchdown.
- **Asymmetric Hitboxes:**
  - **Player hurtbox (danger):** `65–75%` of visual sprite size (inset from edges so near-misses feel heroic).
  - **Collectible / trigger pickup box:** `140–200%` of visual sprite size + gentle magnetic pull when close.
- **Drag-Drop Forgiveness:** If a child releases a dragged object slightly outside a slot (within `1.5x` slot radius) or briefly loses contact for `< 150ms`, smoothly magnetize it into the slot instead of snapping it back to start!
- **Spam-Tap Resilience:** Kids tap 8 times when excited. Debounce state transitions without swallowing playful visual/audio bounce reactions.

---

## 4. Neurodivergent & Inclusive Accessibility

Designing for neurodivergent kids improves UX for *every* child. Build these in from day one:

### Motor Dyspraxia / Developmental Coordination Disorder (DCD)
- Provide **dynamic hit-targets** (forgiving hit-slop + magnetic snap).
- Support **tap-then-tap** as an alternative to sustained drag-and-drop.
- Eliminate mandatory timed rapid-tapping or pixel-perfect precision gates.

### ADHD & Executive Function Differences
- **Instant tap confirmation** (visual squish + sound within `< 16ms`) prevents impulsive rage-tapping.
- **Generous spacing** between creative play buttons and destructive/exit buttons.
- **Clear spatial anchors & landmarks** so kids don't get disoriented when attention shifts.
- Avoid cluttered HUDs with blinking badges competing for attention.

### Autism Spectrum & Sensory Processing Differences
- **Calm Mode Toggle (Parent or In-Game Settings):** Dampens screen shake, mutes background loops, slows sudden animations, and softens color saturation.
- **Predictable Interactive Zones:** Avoid fast, erratically moving tap targets (which spike Fitts's Law difficulty unpredictably and trigger frustration/anxiety).
- **Zero Surprise Jumpscares:** Smooth audio fade-ins; keep peak SFX amplitude normalized cleanly.
- **Color-Blind Safe Design:** Never encode gameplay meaning by color alone—pair every color with a distinct **shape, pattern, icon, or sound**.

---

## 5. Playtesting with Kids Protocol

Standard adult usability testing breaks with children because kids experience strong **adult-pleasing bias** (they assume adults want to hear "I love it!" and will hide confusion).

Follow the **Joan Ganz Cooney Center / Sesame Workshop / PBS Kids** protocol:

### Before Testing
1. **Test early and often (formative testing):** Paper cut-outs and greybox toys reveal 80% of UX bugs before art is finalized.
2. **Test across exact target age edges:** If targeting ages 5–7, test 5-year-olds (floor test: can they succeed unassisted?) AND 7-year-olds (ceiling test: do they stay fascinated past 5 minutes?).

### During Testing
1. **Unassisted First Contact:** Hand the device to the child with minimal framing (*"I'm building a new game and need your help figuring out what's broken"*). Ask parents/teachers **not to guide or point**—only help if the device locks.
2. **Watch Hands, Faces, and Silence—Not Just Words:**
   - Log every **dead tap** (tapping non-interactive scenery expecting magic).
   - Log **abandonment velocity** (how many seconds before they look away or hand it back).
   - Log **motor slips** (dropping drags early, accidentally hitting back/home, palm touches freezing input).
   - Log **spontaneous vocalizations** (giggles, gasps, *"look at this!"* = gold).
3. **Bypass Pleasing-Adult Bias with Indirect Questions:**
   - Bad: *"Did you like this game? Was it fun?"* (Almost always yields fake "Yes!")
   - Good: *"I'm not sure what age kid this game is for—do you think it's for little babies, kids your age, or older kids?"* (Kids fiercely and honestly critique difficulty and babyishness!)
   - Good: *"If you had a magic wand to change one annoying thing in this game, what would you zap?"*
   - Good: *"Show your friend (or stuffed animal) how to play this."* (Instantly reveals whether their mental model matches your design!)
