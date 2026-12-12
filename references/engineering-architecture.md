# Kid-Proof Game Engineering & Systems Architecture Reference

Children are the most ruthless QA fuzzers on Earth. They mash five fingers at once, tap transitions 30 times a second, drag sprites off-screen, spam the home button, and yank power cables mid-save. Engineer for **zero crashes, zero soft-locks, instant responsiveness, and effortless combinatorial expansion**.

---

## 1. Chaos-Resilient Input Architecture

### Input Pipeline Checklist
1. **Pointer ID Tracking (Multi-Touch Safe):**
   - Track every active pointer by its unique `pointerId`—never assume a single global mouse/touch position.
   - For single-focus drag mechanics, lock onto the primary `pointerId` and gracefully ignore secondary resting palms/thumbs until released.
   - For multi-touch toy-boxes (co-play on tablets), allow each `pointerId` to independently grab and drag a different toy!
2. **Edge & Palm Filtering:**
   - Reject `pointerdown` events originating inside a `12–16px` bezel guard zone if their contact area (`width * height` or `radiusX * radiusY`) exceeds finger-pad norms, OR wait `30ms` before committing edge touches to movement.
3. **Drag-Slip Grace Window:**
   - When a young child's dry fingertip momentarily loses capacitive contact during a drag, keep the dragged item "sticky" for `120–150ms`. If a new `pointerdown` lands within `40–60px`, seamlessly resume the drag instead of dropping the toy.
4. **Idempotent, Interruption-Safe Actions:**
   - Every animated interaction must cleanly handle mid-animation re-triggering (either restarting smoothly from current transform via spring physics or queueing safely—never locking `isAnimating = true` permanently if a tween is cancelled!).

```ts
// Example: Kid-proof spring-driven interactive state (engine-agnostic pattern)
interface ToyInputState {
  activePointerId: number | null;
  dragOffsetY: number;        // Positive upward lift to beat finger occlusion
  lastDropGraceUntil: number; // Allows 140ms seamless re-grab on finger slip
  cooldownUntil: number;      // Prevents double-firing heavy triggers while keeping squish reactive
}

const FINGER_OCCLUSION_LIFT_PX = 28;
const SLIP_GRACE_MS = 140;
const EDGE_GUARD_PX = 14;

export function isLikelyBezelPalm(x: number, y: number, w: number, h: number, radiusPx = 0): boolean {
  const nearEdge = x < EDGE_GUARD_PX || x > w - EDGE_GUARD_PX || y < EDGE_GUARD_PX || y > h - EDGE_GUARD_PX;
  return nearEdge && radiusPx > 28;
}
```

---

## 2. Data-Driven Combinatorial Interaction Matrix

Never hardcode combinatorial sandbox play with nested `if (itemA === 'banana' && itemB === 'blender')` spaghetti. Use a **trait-based Reaction Table** so adding 1 new object automatically generates dozens of hilarious interactions with existing objects.

```ts
type ToyTrait = 'edible' | 'wearable' | 'wet' | 'hot' | 'musical' | 'bouncy' | 'silly';
type Verb = 'tap' | 'drop_on' | 'feed' | 'heat' | 'splash';

interface ReactionRule {
  verb: Verb;
  sourceTrait: ToyTrait | '*';
  targetTrait: ToyTrait | '*';
  priority: number;
  execute: (ctx: ReactionContext) => void;
}
```

### Why This Architecture Scales Like Magic
- **Fallback Guarantee:** Always register a low-priority `('*' + '*')` wildcard rule (gentle bounce + musical boop + sparkle puff) so **no combination ever feels broken or dead**.
- **Emergent Humor:** Tag a *rubber duck* with `['wearable', 'silly', 'musical', 'bouncy']`. Instantly, kids can wear it as a hat, bounce it off trampolines, squeak it in a band, or splash it in a tub—with zero extra special-case code!
- **Content Velocity:** Designers/agents can expand the world by authoring clean JSON/TypeScript definitions rather than rewriting engine code.

---

## 3. Procedural Pentatonic Audio Engine

Hard-coded MP3 loops get repetitive and annoy parents. Pair crisp recorded foley with lightweight procedural pitch/harmony synthesis (Web Audio API, FMOD, or Godot AudioStreamPlayer):

- **Scale Lock:** Major Pentatonic semitone offsets from root (`[0, 2, 4, 7, 9, 12, 14, 16]`).
- **Combo Ladder:** Track recent interactions within a `1.5s` rolling window and step up the pentatonic array—resets smoothly after silence.
- **Anti-Fatigue Rules:**
  - Cap simultaneous polyphony (`<= 6–8` active SFX voices) with oldest-voice stealing so rapid mashing never clips or distorts!
  - Apply a gentle master compressor/limiter (`-3dB` ceiling) to protect young ears on headphones.
  - Randomize detune (`±30–60 cents`) on repeated physical foley sounds (footsteps, blocks clacking, water drops).

---

## 4. Performance, Rendering & Physics Spec

- **Frame Pacing:** Target rock-solid **60fps** even on older hand-me-down iPads and budget Android tablets (kids almost always play on their parents' 4-year-old devices!).
- **Memory Budget:** Pool particles, audio nodes, and transient sprites to eliminate GC hitches/stutters during big celebration bursts.
- **Fixed Timestep Physics (`1/60s`) with Clamped Delta (`max 50ms`):** Prevents tunneling or exploded physics bodies when a child backgrounds the app and reopens it 10 minutes later.
- **Deterministic Squash & Stretch via Springs:** Prefer critically/under-damped spring integrators over brittle keyframe tweens so interrupting an animation mid-flight looks buttery smooth.

---

## 5. Offline-First & Zero-Loss Persistence

Kids frequently play on airplanes, road trips, and Wi-Fi-only hand-me-down tablets.
1. **100% Core Play Offline:** Never require a network connection to launch, load levels, save creations, or unlock previously purchased packs.
2. **Instant Auto-Save:** Persist world state / drawings / character outfits asynchronously (debounced `300–500ms` + immediate flush on `visibilitychange` / `appPause`) using atomic write-then-swap so sudden battery death never corrupts save files.
3. **Multi-Child Profiles (Zero Login Wall for Kids):**
   - Support **3–4 visual profiles** (picked via animal/avatar icons, no typing passwords) so siblings never accidentally overwrite each other's worlds.
   - Always keep a one-tap **Undo** stack (last 10–20 mutations) inside creative sandboxes.

---

## 6. COPPA-Safe Telemetry & SDK Hygiene

Before shipping any build to Apple Kids Category or Google Families:
- **Zero-PII Default:** Never collect names, emails, photos, voice recordings, geolocation, `IDFA`, `AD_ID`, or persistent cross-app device fingerprints from child users.
- **SDK Audit Rule:** Inspect transitive dependencies! Default installs of Firebase Analytics, Unity Ads, Meta SDK, Crashlytics, or Sentry often auto-transmit IP addresses, advertising IDs, or device identifiers on boot—causing immediate store rejection or COPPA liability.
- **Privacy-Safe Quality Telemetry (If Used):**
  - Strictly aggregated, anonymous session-local technical diagnostics (e.g., crash stack trace with PII scrubbed, coarse level completion counts with zero persistent user ID), OR skip third-party telemetry entirely in child scenes and measure conversion strictly in the parent-gated store funnel.
- **Asset Bundling:** Bundle all core fonts, audio, and art locally—never fetch remote WebFonts or CDN assets at runtime in a kids' app (breaks offline play and leaks IP addresses to third-party servers!).
