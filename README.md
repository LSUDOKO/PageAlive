# StorySight

**Turn any physical storybook page into a hands-free, multisensory 3D vocabulary stage on SPECS AR glasses.**

Built for **Learn AR with SPECS (Round 2)** on Devpost — planned with `challengepost/learn-specs` (`devpost/design-brief.md`) and built in **Lens Studio** with **CLAD**, **Spectacles Interaction Kit (SIK)**, **Lens Studio MCP**, and **LEAF** testing.

---

## Why StorySight?

Neurodivergent children (autism, ADHD, language-processing differences) often benefit from **multisensory** reinforcement—seeing, hearing, and physically interacting with concepts—to connect printed words with their meanings.

Instead of holding a phone or tablet between their eyes and the book, **StorySight** on **SPECS** places 3D story objects and high-contrast word cards **on the table right beside the physical book**, leaving hands free to turn pages and pinch or drag 3D objects.

---

## Repository Contents

- [`devpost/design-brief.md`](devpost/design-brief.md) — Approved `plan-lens` design brief for CLAD.
- [`devpost/specs/3d-scene-and-assets.md`](devpost/specs/3d-scene-and-assets.md) — Exact tabletop coordinates (cm), 3D object geometry/animations, additive-display colors, and Page 1 & Page 2 assets.
- [`devpost/specs/interaction-and-leaf-tests.md`](devpost/specs/interaction-and-leaf-tests.md) — Runtime state machine, SIK/UI Kit wiring, sensory-safe rules, and LEAF test scenarios.
- [`devpost/submission-copy.md`](devpost/submission-copy.md) — Devpost project description and under-3-minute demo video script.
- Lens Studio SPECS project files (`.esproj`, `Assets/`, `Packages/`) — generated via Lens Studio **SPECS > Base Template** and built by **CLAD**.

---

## Build & Run in Lens Studio (Windows / macOS)

1. **Clone this repository:**
   ```bash
   git clone https://github.com/LSUDOKO/PageAlive.git
   cd PageAlive
   ```
2. **Create the SPECS Lens Studio project in this folder:**
   - Open **Lens Studio 5.25** (or **5.23.2**).
   - Choose **SPECS** → **Base Template** → **File > Save As** inside this `PageAlive` folder (so the `.esproj` file sits at the repo root alongside `devpost/`).
3. **Install the Devpost skill pack & verify CLAD + MCP:**
   ```bash
   npx skills add challengepost/learn-specs --all -y
   ```
   - Ensure the **CLAD** plugin (`ls-clad`) and `lens-studio` MCP server are connected in your coding agent.
4. **Build the Lens with CLAD:**
   Open a fresh chat in your coding agent inside this folder and run:
   > Read devpost/design-brief.md and build it for SPECS. Follow the brief closely. Get the basic flow working first, then add detail. Write and run LEAF tests for each done criterion, and tell me which pass.
5. **Test in Interactive Preview:**
   - Use **WASD** to move, **Q/E** to adjust height, **right-drag / Shift** to look around, and **click** to pinch.
   - Verify all 5 Done Criteria in [`devpost/design-brief.md`](devpost/design-brief.md), record a **< 3 minute YouTube demo**, and push the `.esproj` + `Assets/` + `devpost/` changes to GitHub.

---

## License

MIT License — see [LICENSE](LICENSE).
