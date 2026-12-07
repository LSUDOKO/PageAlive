# StorySight — 3D Scene, Spatial Layout & Asset Specification

This document provides exact spatial coordinates, real-world dimensions (in centimeters), additive-display-safe materials, animations, and audio cues for **CLAD** to build **StorySight** in **Lens Studio (SPECS)**.

> **Additive Display Rule:** SPECS uses an additive optical display—pure black (`#000000`) and very dark fills render as **transparent**. All cards, outlines, and 3D materials use **warm off-whites, bright pastels, and saturated mid-tones** so everything stays crisp and visible against a real room.

---

## 1. Tabletop Coordinate System & Comfort Zone

All coordinates are relative to the **Table Anchor** (`(0, 0, 0)` = center of the user's physical book area on the table, roughly **75 cm forward** from the user and **45 cm below eye level**, angled naturally for a downward ~25° gaze inside SPECS' **37° × 32°** field of view).

| Zone / Element | Center Position `(X, Y, Z)` cm | Dimensions `(W × H × D)` cm | Notes |
|---|---|---|---|
| **Book Zone Marker** | `(0, 0.5, 0)` | `35 × 0.2 × 25` | Glowing corner-bracket outline on table (`#FFE8A3`, 60% opacity). Never covered by 3D objects. |
| **Scan Page Button** *(stand-in)* | `(+16, 4, -14)` | `14 × 6 × 2` | Front-right of book zone; easy arm's-length pinch target. |
| **Switch Page Button** | `(-16, 4, -14)` | `14 × 6 × 2` | Front-left of book zone; toggles Page 1 (*Big Red Barn*) ↔ Page 2 (*Night Sky*). |
| **3D Object Slot 1 (Left)** | `(-18, 0, +18)` | `15–20` tall | **Barn** (Page 1) / **Moon** (Page 2). |
| **3D Object Slot 2 (Center)** | `(0, 0, +22)` | `15–20` tall | **Tractor** (Page 1) / **Rocket** (Page 2). |
| **3D Object Slot 3 (Right)** | `(+18, 0, +18)` | `15–20` tall | **Sheep** (Page 1) / **Star** (Page 2). |
| **Word Card 1 (Left)** | `(-18, 25, +18)` | `14 × 7 × 1` | Floats above Slot 1; draggable in Quiz Mode. |
| **Word Card 2 (Center)** | `(0, 27, +22)` | `14 × 7 × 1` | Floats above Slot 2; draggable in Quiz Mode. |
| **Word Card 3 (Right)** | `(+18, 25, +18)` | `14 × 7 × 1` | Floats above Slot 3; draggable in Quiz Mode. |
| **Discovery Fact Pill** | `(0, 36, +22)` | `32 × 8 × 1` | Appears briefly above center when an object is pinched. |
| **Compact Control Bar** | `(+26, 12, +6)` | `12 × 22 × 2` | Vertical stack of 3 big buttons: **Read Aloud**, **Quiz Mode**, **Hide Scene**. |
| **Show Story Button** *(minimized)* | `(+20, 5, -10)` | `14 × 6 × 2` | Only visible when **Hide Scene** is active. |

---

## 2. Page 1: "Big Red Barn" — 3D Objects & Behavior

If external `.glb` models are not imported, CLAD should construct clean, recognizable **procedural/composite 3D models** in Lens Studio using primitive meshes + bright PBR/Unlit-lit materials:

### 2.1 Red Barn (Slot 1)
- **Geometry:** Main rectangular body (`16 × 12 × 14 cm`), pitched/gambrel roof (`18 × 7 × 15 cm`), cream-colored front double-door trim (`6 × 8 × 0.5 cm`) + small loft window.
- **Colors:** Body `#D94436` (warm tomato red), Roof `#A83226`, Trim/Doors `#FFF4E0` (cream).
- **Pinch Action:** Gentle scale-bounce (`1.0 → 1.15 → 1.0` over 0.35 s), warm golden rim highlight, plays **"Barn"** voice/chime + soft wooden door creak SFX, and shows fact: *"A barn keeps farm animals cozy and dry."*

### 2.2 Tractor (Slot 2)
- **Geometry:** Engine hood + cab (`14 × 10 × 9 cm`), 2 large rear wheels (`radius 4.5 cm`) + 2 smaller front wheels (`radius 2.8 cm`), vertical exhaust pipe (`1.2 × 4 cm`).
- **Colors:** Body `#EAB510` (golden yellow), Cab glass `#B8E8FC` (translucent sky blue), Tires `#4A4E54` (medium slate—not pure black so they stay visible!) with `#FFFDF7` wheel hubs.
- **Pinch Action:** Gentle forward-rocking animation + wheel spin, plays **"Tractor"** voice/chime + soft engine rumble SFX, and shows fact: *"Tractors help farmers pull heavy loads."*

### 2.3 Sheep (Slot 3)
- **Geometry:** Cluster of 4–5 overlapping soft spheres for fluffy wool (`12 × 9 × 14 cm`), rounded head (`4.5 cm`), 2 droopy ears, 4 short cylindrical legs.
- **Colors:** Wool `#FAF6F0` (warm white), Face/Legs `#D6C2A8` (soft tan — avoids disappearing on additive optics).
- **Pinch Action:** Playful little hop (`+4 cm` Y arc over 0.4 s), plays **"Sheep"** voice/chime + gentle **"Baa"** SFX, and shows fact: *"Sheep grow soft wool that keeps them warm."*

---

## 3. Page 2: "Night Sky" — 3D Objects & Behavior

When the user pinches **Switch Page**, the stage smoothly swaps to Page 2:

| Slot | Object | Geometry & Size | Colors (Additive-Safe) | Pinch SFX & Discovery Fact |
|---|---|---|---|---|
| **Slot 1** | **Moon** | Glowing crescent or cratered sphere (`14 cm` dia) | `#FFF3B0` (soft butter yellow) + `#FFE066` glow | Gentle shimmer chime — *"The moon shines by reflecting sunlight."* |
| **Slot 2** | **Rocket** | Cylinder body + nose cone + 3 fins (`18 cm` tall) | Body `#FFFDF7`, Nose/Fins `#FF6B4A`, Window `#7CE8FF` | Soft whoosh SFX — *"Rockets carry astronauts high above the clouds."* |
| **Slot 3** | **Star** | 5-point extruded star (`12 cm` wide), slow idle spin | `#FFD166` (warm gold) | Sparkle chime — *"Stars are giant glowing balls of hot gas."* |

---

## 4. Word Cards, Quiz Mode & Positive-Only Feedback

- **Card Design:** Rounded 3D plate (`14 × 7 × 1 cm`) with `#FFFDF7` (warm paper) face, `#FFD166` (3 mm) border, and bold `#242424` / dark-navy text (or bright `#FFFDF7` text on a `#3B5B9D` deep-indigo pill so text never vanishes).
- **Active Highlight:** When its 3D object is pinched or spoken in **Read Aloud**, the card scales `1.0 → 1.12` and its border pulses `#4ADE80` (mint green) / `#FFD166` (gold).
- **Quiz Mode (Drag & Snap):**
  - Shuffles the 3 Word Cards on their upper rail and hides the static labels.
  - **Correct Match** (card released within `12 cm` of its matching 3D object):
    - Snaps smoothly above the object, turns border `#4ADE80`, plays a warm success chime + 5-particle star burst.
  - **Mismatch** (released near a different object or in mid-air):
    - **Positive-only rule:** No harsh buzzer or red X. Card gently springs back to its rail position over `0.3 s` with a soft neutral "boop" and prompt: *"Almost! Try matching it to another one."*
