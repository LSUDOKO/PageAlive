# StorySight — Interaction State Machine, SIK Wiring & LEAF Test Spec

This document defines the runtime states, **Spectacles Interaction Kit (SIK)** components, neurodivergent-friendly sensory rules, and **LEAF** automated test scenarios for **CLAD**.

---

## 1. Runtime State Machine

| State | Visible Elements | Allowed Actions | Next State |
|---|---|---|---|
| `IDLE_PRE_SCAN` | Book Zone Marker, **Scan Page** button, **Switch Page** button | Pinch **Scan Page** → `EXPLORE_ACTIVE`<br>Pinch **Switch Page** → swaps active page data (1 ↔ 2) | `EXPLORE_ACTIVE` |
| `EXPLORE_ACTIVE` | Book Zone Marker, 3D Objects (1–3), Word Cards (1–3), Compact Control Bar (**Read Aloud**, **Quiz Mode**, **Hide Scene**), **Switch Page** | Pinch 3D Object → bounce + SFX + highlight Word Card + show Discovery Fact Pill<br>Pinch **Read Aloud** → `READ_ALOUD`<br>Pinch **Quiz Mode** → `QUIZ_ACTIVE`<br>Pinch **Hide Scene** → `HIDDEN` | `READ_ALOUD`, `QUIZ_ACTIVE`, `HIDDEN` |
| `READ_ALOUD` | Same as `EXPLORE_ACTIVE` + sequential highlight | Steps through `Slot 1 → Slot 2 → Slot 3` (~1.5 s each), pulsing object + highlighting matching Word Card + playing audio cue; returns to `EXPLORE_ACTIVE` when done (or on interrupt) | `EXPLORE_ACTIVE` |
| `QUIZ_ACTIVE` | 3D Objects, shuffled draggable Word Cards, Quiz Banner (*"Drag each word to its matching object!"*), **Exit Quiz** button | Grab & drag Word Card → release within `12 cm` of matching object locks & chimes; release elsewhere gently springs back; all 3 matched → celebratory chime + banner (*"Great job!"*) → `EXPLORE_ACTIVE` | `EXPLORE_ACTIVE` |
| `HIDDEN` | Book Zone Marker, **Show Story** button | Pinch **Show Story** → restores `EXPLORE_ACTIVE` | `EXPLORE_ACTIVE` |

---

## 2. Spectacles Interaction Kit (SIK) & UI Kit Mapping

Every interactive element must use **SIK / UI Kit** components so mouse-click-as-pinch works reliably in **Lens Studio Interactive Preview** and **LEAF**:

- **Buttons (`Scan Page`, `Switch Page`, `Read Aloud`, `Quiz Mode`, `Hide Scene`, `Show Story`):**
  - Use SIK `PinchButton` / UI Kit `Button` with minimum collider size `12 × 6 × 3 cm`.
  - Hover/aim state: subtle scale-up (`1.05×`) + golden border glow (`#FFD166`).
- **3D Story Objects (`Barn`, `Tractor`, `Sheep` / `Moon`, `Rocket`, `Star`):**
  - Attach SIK `Interactable` with `onTriggerEnd` (pinch) handler.
  - Ensure box/sphere colliders wrap the full visual mesh (`~15–20 cm`) for forgiving targeting.
- **Draggable Word Cards (Quiz Mode):**
  - Attach SIK `Interactable` + `InteractableManipulation` (enabled only in `QUIZ_ACTIVE`).
  - On `onManipulationEnd`: compute Euclidean distance from card world position to each of the 3 target slot anchors (`(Slot.x, Slot.y + 18 cm, Slot.z)`).
  - If `distance <= 12 cm` to the **matching** object → snap + lock + increment `matchedCount`.
  - Otherwise → tween smoothly back to the card's starting rail position (`0.3 s` ease-out).

---

## 3. Neurodivergent-Friendly Sensory Defaults

Adapted from our core product principles:
- **Positive-only feedback:** Never show red X's, "Wrong!", or harsh buzzers. Mismatches gently reset with an encouraging prompt.
- **Calm, predictable motion:** Keep idle animations slow (`<= 0.5 Hz`) and bounce animations short (`<= 0.4 s`).
- **Earn every glance:** Start in `IDLE_PRE_SCAN` with minimal UI, and always keep **Hide Scene** one pinch away to prevent visual overwhelm.

---

## 4. LEAF Automated Test Plan

CLAD should write and run **LEAF** scenarios in Lens Studio Preview covering all 5 Done Criteria:

| Test ID | Done Criterion | LEAF Scenario Steps | Expected Assertion |
|---|---|---|---|
| `LEAF-01` | **Scan Page Stand-in** | 1. Launch scene.<br>2. Assert 3D objects & Word Cards are hidden.<br>3. Pinch `Scan Page` button. | Barn, Tractor, Sheep and 3 Word Cards become visible at tabletop positions; Control Bar is visible. |
| `LEAF-02` | **Word Discovery** | 1. From `EXPLORE_ACTIVE`, pinch `Barn` (Slot 1).<br>2. Repeat for `Tractor` and `Sheep`. | Each object triggers its highlight/bounce state, Discovery Fact Pill updates with the object's fact, and its matching Word Card highlights. |
| `LEAF-03` | **Read Aloud Sequence** | 1. From `EXPLORE_ACTIVE`, pinch `Read Aloud`.<br>2. Advance time across sequence (~5 s). | Sequence steps through Slot 1 → Slot 2 → Slot 3, highlighting each Word Card in order and returning to `EXPLORE_ACTIVE`. |
| `LEAF-04` | **Quiz Drag-and-Drop** | 1. Pinch `Quiz Mode`.<br>2. Drag `Barn` Word Card to `Sheep` (mismatch) and release.<br>3. Drag `Barn` Word Card within `12 cm` of `Barn` (match) and release. | Mismatch returns card to rail without locking; match snaps/locks card above `Barn` and increments `matchedCount`. |
| `LEAF-05` | **Hide/Show & Switch Page** | 1. Pinch `Hide Scene` → assert stage hidden & `Show Story` visible.<br>2. Pinch `Show Story` → assert stage restored.<br>3. Pinch `Switch Page`. | Stage hides cleanly, restores cleanly, and `Switch Page` replaces Farm objects with `Moon`, `Rocket`, `Star`. |
