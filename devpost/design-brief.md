---
status: approved
---

# Design brief: StorySight

## The one spatial moment
A parent or child looks down at an open physical storybook on a table while wearing SPECS, pinches a tabletop **"Scan Page"** button beside the book, and sees 3D story objects (a red barn, a tractor, and a sheep) pop up at tabletop scale right next to the book—each with a crisp, light-colored floating word label and spatial sound when pinched, plus a hands-free word-matching activity.

## Why it belongs on glasses
- **Uses:** shares your view, draws in the world, leaves your body free.
- **Why it's better than the phone or laptop version:** On a phone or tablet, the child has to hold a screen up between their eyes and the physical book, which breaks focus and ties up their hands. On SPECS, the physical storybook stays right in front of them on the table, the 3D objects and vocabulary cards sit beside the book in real space, and their hands stay free to turn pages and pinch or drag virtual objects directly.

## Product or overlay
- **Type:** overlay (it responds to a physical storybook page on a table).
- **What the real version would sense:** Computer vision / OCR recognizing which physical storybook page is open on the table and anchoring the 3D scene next to the book.
- **Stand-in for the preview:** A large, clearly labeled tabletop **"Scan Page: Big Red Barn"** pinch button (plus a **"Switch Page"** button for a second sample page, **"Night Sky"**) placed at the front edge of the table workspace. Pinching **"Scan Page"** simulates page recognition and spawns the 3D scene, narration audio, and word cards.

## Where things live
- **Where the user is looking during the main task:** Looking slightly downward (~20°–30° below eye level) at a table ~0.75 m to 1.0 m away, where the physical storybook would sit.
- **Book Zone Marker (reference mat):** A subtle, light-tinted outline on the table surface (35 cm wide x 25 cm deep, ~75 cm away) showing where the physical book sits so virtual objects never cover the text.
- **Scan Page Button (stand-in):** A 12 cm x 6 cm pill button at the front-right of the book zone (~65 cm away, 5 cm above table height) so it is easy to reach without raising arms high.
- **3D Story Stage:** Sits immediately behind/beside the book zone (~85–105 cm away, 0–25 cm above table height, fitting comfortably inside SPECS' 37° x 32° field of view). Contains 3 interactive 3D objects at tabletop scale (~15–22 cm tall): **Red Barn**, **Tractor**, and **Sheep** (for Page 1), or **Moon**, **Rocket**, and **Star** (for Page 2).
- **Word Cards (3 cards):** Light-colored floating cards (14 cm x 7 cm each, off-white/soft-yellow background with dark high-contrast text or bright glowing border—no dark/black fills that turn transparent on additive displays) arranged in a gentle arc just above the 3D objects (~90 cm away, 28 cm above table height).
- **Compact Control Bar:** Two large pinch buttons (**"Read Aloud"** and **"Quiz Mode"** / **"Hide Scene"**) anchored at the right edge of the stage (~80 cm away, 12 cm above table height, 10 cm x 6 cm each).

## Hands and input
- **Pinch "Scan Page":** Spawns (or resets) the 3D objects, word cards, and plays a short 1-sentence story narration audio cue.
- **Pinch any 3D object (Barn / Tractor / Sheep):** Plays the spoken word pronunciation + a spatial sound effect (e.g., barn door creak / tractor rumble / sheep baa), gently bounces/glows the 3D object, and highlights its matching Word Card.
- **Pinch "Read Aloud":** Reads the page sentence aloud while highlighting each matching Word Card and pulsing its 3D object in sequence.
- **Pinch "Quiz Mode" & Drag Word Card:** Hides the labels on the 3D objects and prompts the learner (via audio + a short top-of-stage banner) to grab and drag each Word Card onto the matching 3D object. Dropping a card on the right object plays a gentle chime and snaps it in place with a star burst; dropping on the wrong object gently returns the card and gives an encouraging audio hint.
- **Pinch "Hide Scene":** Collapses the 3D stage and word cards down to a single small **"Show Story"** button so the learner's view is clear when reading the physical book.
- Targets are big (at least 8–12 cm) and highlight when aimed at.
- **Voice (if any) and the button that does the same job:** No voice recognition required; all actions work via standard pinch and drag buttons.

## When things show
- **Before scanning:** Only the subtle Book Zone Marker and the **"Scan Page"** button are visible, keeping the table uncluttered.
- **After scanning:** The 3D Story Stage, 3 Word Cards, and Compact Control Bar appear smoothly.
- **During Quiz Mode:** The Quiz prompt banner appears above the stage and disappears once all 3 words are matched.
- **When dismissed ("Hide Scene"):** Everything hides except a small **"Show Story"** button at the front-right corner.
- **If something needs attention out of view:** Not applicable during normal use because all objects stay within the tabletop 37° x 32° cone; if the user walks away and looks back, a gentle chime + small directional chevron guides them back to the table stage.

## Done criteria
Each one can be checked in Lens Studio's preview.
1. **Scan Page Stand-in:** On launch, only the Book Zone Marker and **"Scan Page"** button are visible; clicking/pinching **"Scan Page"** spawns the 3D Barn, Tractor, and Sheep plus their 3 Word Cards on the tabletop stage within view.
2. **Multisensory Word Discovery:** Clicking/pinching each 3D object triggers its distinct audio/visual feedback (bounce/glow animation, sound cue, and highlights its matching Word Card).
3. **Read Aloud Sequence:** Clicking/pinching **"Read Aloud"** steps through the 3 key words in sequence, pulsing each 3D object and highlighting its Word Card in sync.
4. **Vocabulary Quiz Drag-and-Drop:** Clicking/pinching **"Quiz Mode"** lets the user drag a Word Card onto its matching 3D object for a success chime/snap, and returns the card on a mismatch.
5. **Show/Hide & Page Switch:** Clicking/pinching **"Hide Scene"** clears the stage to a single **"Show Story"** button, and **"Switch Page"** swaps to the second page scene (**Moon**, **Rocket**, **Star**).

## Out of scope
- Live camera OCR / computer vision recognition of real printed books.
- Parent web dashboard, cloud database, or external Meshy/ElevenLabs/Gemini API calls at runtime.
- Multi-session persistent vocabulary analytics.

## Risks and open questions
- **Feel unproven:** Real-world hand-tracking precision for dragging small word cards by young neurodivergent learners can only be verified on physical SPECS hardware.
- **Preview stand-in:** Physical book recognition is simulated via the **"Scan Page"** button for Lens Studio Interactive Preview.

## Build notes for CLAD
- Build for SPECS so it runs and can be demonstrated in Lens Studio's preview. No SPECS device is available.
- Follow the detailed spatial coordinates, 3D model specs, additive-safe colors, SIK wiring, and LEAF test plan in `devpost/specs/3d-scene-and-assets.md` and `devpost/specs/interaction-and-leaf-tests.md`.
- Use Spectacles Interaction Kit (SIK) and UI Kit for all interactions, so they work with the mouse in Interactive Preview and with LEAF.
- Build any stand-in exactly as described above, and keep it obvious in the scene.
- Use real-world scale in centimeters. Keep content inside the user's view during the main task.
- The display is additive: black renders as transparent. Don't rely on black or very dark content to be seen; keep text light and readable from where the user stands.
- Positive-only feedback: never show harsh buzzers or red X failure states; mismatches gently spring back.
- Get the basic flow working first, then add detail.
- Write LEAF scenarios for each done criterion, run them in preview, and report which pass. Say which criteria have no test.
- Don't record, identify, or follow people.

## After the build: judge it
This part is for you, after CLAD finishes.

1. **Does it work?** Ask your agent which LEAF tests passed and which done criteria have no test.
2. **Walk around it.** Open the preview in Interactive Preview. Use WASD to move, Q and E to go down and up, and right-drag (or hold Shift) to look around. Clicking acts as a pinch. Stand where a user would and look at the task.
3. **Ask the three questions.**
   - Does it use what I'm looking at?
   - Does it put something in my space, where it belongs?
   - Does it free my hands or let me keep my eyes up?
   - Would it be just as good on a phone? If so, what would make it need the glasses?
4. **Check comfort.**
   - Everything I need is in view while I do the task. Nothing sits at the edges, behind me, or stuck to my face.
   - Every control is within reach of someone standing there.
   - Text reads easily from where I stand. No dark UI disappearing.
   - Things show when needed and get out of the way.
5. **Label what you know.** Write "logic proven" next to anything the tests and preview show working, and "feel unproven" next to anything only real glasses could tell you (comfort over time, real hand tracking, real recognition).
6. **Fix with design notes, not code.** Tell your agent what to change in design terms, for example: "Move the step card 15 cm lower and next to the pan. Make the Next button twice as big. Re-run the tests." If a fix takes under a minute, like nudging a panel, do it yourself in the scene.
7. **Submit.** Record a video under 3 minutes of your Lens in the preview, public on YouTube. Make your repo public with your Lens Studio project and this `devpost/` folder. Details are on the hackathon site: https://learn-specs.devpost.com/resources
