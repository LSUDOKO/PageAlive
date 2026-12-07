# Devpost Submission Copy — StorySight

## Tagline
Turn any physical storybook page into a hands-free, multisensory 3D vocabulary stage on SPECS AR glasses.

## What Your Lens Does
**StorySight** brings physical storybooks to life on the table in front of you without blocking the page or tying up your hands. Looking down at a storybook, you pinch the tabletop **Scan Page** button (our preview stand-in for page recognition) and 3D story objects—such as a Red Barn, Tractor, and Sheep—appear at tabletop scale right beside the book with light-colored floating word cards and spatial sound.

Learners can:
- **Pinch any 3D object** to hear its word, trigger a spatial sound effect, and highlight the matching word card.
- **Pinch Read Aloud** to step through the story sentence word-by-word in sync with the 3D models.
- **Pinch Quiz Mode** to drag each floating word card onto its matching 3D object for instant audio/visual feedback.
- **Pinch Hide Scene** at any time to clear the table down to a single unobtrusive button.

## Who It's For
StorySight is designed for **neurodivergent children (e.g., autism, ADHD, and language-processing differences)** and their parents or educators. Forming semantic links between printed words and real-world concepts is much easier when learners can **see, hear, and physically interact** with objects right next to the book they are reading—without having to hold up a tablet or look away at a separate screen.

## What We Learned
Designing for **SPECS AR glasses** is completely different from building for a phone or a VR headset:
1. **Don't float a website in front of the user's face:** Anchoring content at tabletop scale (~0.75–1.0 m away, slightly below eye level) leaves the physical book readable and keeps arms comfortable.
2. **Respect the 37° × 32° field of view and additive display:** Everything has to fit cleanly in the user's natural downward gaze, and dark UI fills disappear on additive optics—so high-contrast light cards are essential.
3. **Earn every glance:** Showing only the book zone and **Scan Page** button until needed—and providing a **Hide Scene** control—prevents sensory overload, which is especially important for neurodivergent learners.
4. **Plan for the preview first:** Using `plan-lens` to define a clear stand-in (**Scan Page** button) and concrete **Done Criteria** allowed **CLAD + Lens Studio MCP + LEAF** to build and verify the entire flow in Interactive Preview.

---

## Demo Video Script (Under 2:30 — Record in Lens Studio Interactive Preview)

- **0:00–0:25 | Hook & Problem:**
  *(Show the StorySight title / Interactive Preview at the table)*
  "Reading is fundamental, but for many neurodivergent children, connecting printed words on a page to their real-world meaning is tough. Holding up a phone or tablet blocks the book and ties up their hands. With **StorySight** for SPECS, the 3D story lives right on the table beside the physical book."
- **0:25–0:55 | Scan Page & Spatial Placement:**
  *(Walk slightly with WASD, look down at the Book Zone Marker, click **Scan Page: Big Red Barn**)*
  "Because Interactive Preview can't read a real printed page yet, we built an explicit **Scan Page** stand-in button right beside the book zone. Pinching it spawns the Red Barn, Tractor, and Sheep at tabletop scale inside SPECS' 37°×32° view, with light-colored word cards that stay readable on additive optics."
- **0:55–1:25 | Multisensory Word Discovery & Read Aloud:**
  *(Click each 3D object to show bounce + sound + card highlight; then click **Read Aloud**)*
  "Pinching any object plays its pronunciation and sound effect while highlighting its word card. **Read Aloud** steps through the sentence in sync with the 3D scene."
- **1:25–1:55 | Hands-On Quiz Mode & Clean Exit:**
  *(Click **Quiz Mode**, drag one wrong card to show gentle return, drag right cards onto objects for chime/snap; then click **Switch Page** and **Hide Scene**)*
  "In **Quiz Mode**, learners drag word cards onto the matching 3D objects. **Switch Page** loads a second scene—Moon, Rocket, Star—and **Hide Scene** clears the table so nothing distracts from reading."
- **1:55–2:20 | Design Process & Wrap-up:**
  *(Briefly show `devpost/design-brief.md` and LEAF test results)*
  "We planned StorySight with the Devpost `plan-lens` skill, built it in Lens Studio using CLAD and the Lens Studio MCP, and verified every criterion with LEAF tests. Thanks for watching!"
