# Eyescapes: Project Brief

> Written 30 November 2026, during development. Since then the scene has moved from a meadow to a seaside overlook with a viewing scope; see the [README](../README.md) for the current version.

---

## From the original pitch

Eyescapes started as a pitch by Ying-Ju Chen on 16 October 2025 for ASU's *Designing Extended-Reality (XR) Experiences* course. These slides show where the current version came from.

![Title slide](pitch/01-title.jpg)

**XR interaction.** Swipe with a virtual hand to change the animal, and the crystal filter shifts to its vision. The crystal became today's pupil lens.

![XR interaction](pitch/02-xr-interaction.jpg)

**Web XR.** On a computer, scroll with the mouse wheel and click an animal to switch.

![Web XR](pitch/03-web-xr.jpg)

**Visual planning.** Each animal gets its own filter: slow motion and ultraviolet for the fly; no red or green and a wide view for the cat; a very wide field and zoom-level detail for the bird. (The figures were later checked against research; see [sources.md](sources.md).)

![Visual planning](pitch/04-visual-planning.jpg)

**Sound.** Choosing an animal plays its background sound.

![Sound effect](pitch/05-sound.jpg)

Icons in the slides are from [Flaticon](https://www.flaticon.com/).

---

## 1. In one sentence

Eyescapes is an interactive web piece. Through a lens shaped like a pupil, viewers see the same world through the eyes of different animals and different eye conditions. Its message: **what we see is never the whole of the world.**

## 2. Core message

| Where | Text |
|---|---|
| Opening title | **What you see is only your version of the world.** |
| Subtitle (top left) | Every eye sees its own world |
| Closing line | **We can never truly see through another's eyes, but we can become aware of the gap.** |

Design principle: the opening asks the question, and the ending gives the answer. Every feature and every line of text should answer one question: does this help the viewer become aware of the gap?

## 3. Where the idea came from

- A screen can only take colour *away*; it cannot *give* the viewer something they are unable to see. For someone with red–green colour blindness, the red-blind view looks almost unchanged. No one can truly experience ultraviolet, infrared or echolocation through a screen.
- Instead of hiding this limit, we made it the heart of the work: **every view states honestly what the picture cannot show**, the human baseline included.
- Philosophical and scientific references:
  - Thomas Nagel, "What Is It Like to Be a Bat?" (1974): we can know how a bat echolocates, but never what it is like to be one.
  - Jakob von Uexküll's *Umwelt*: every creature lives in a world built by its own senses.
  - Ed Yong, *An Immense World* (2022): a whole book about Umwelt.
  - The parable of the blind men and the elephant, and Plato's allegory of the cave.

## 4. The website

Technology: a single `index.html` using Three.js (r128) and MediaPipe Face Landmarker (eye tracking), deployable on GitHub Pages.

### 4.1 Scene and interaction

- **A 3D landscape** with flowers, animals, birds and a distant sight target.
- **The pupil lens:** the lens is shaped like that animal's pupil.
  - Round: humans and eye conditions, dog, eagle, jumping spider, robin; extra large for the owl, smaller for the bat, a pinhole for the chameleon
  - Vertical slit: cat, pit viper
  - Horizontal bar: horse, goat
  - Hexagon: compound eyes of the honeybee, housefly, dragonfly and mantis shrimp
- Inside the lens is that creature's view; outside it is ordinary human vision. The lens can be turned off for a full-screen view.
- Switching views plays a "blink" transition; the lens changes shape while the eye is closed.
- The list has two tabs, **Human eyes first, then Animals**. The site opens on Human (baseline, normal vision).

### 4.2 Two modes

| | Computer: eye-tracked | Phone: real-world AR |
|---|---|---|
| Focus | The lens goes wherever you look | See the real world through animal eyes |
| Controls | Your eyes move the lens; look toward an edge to turn; hold a blink (about 0.45 s) to switch | Drag the lens with a finger; tap the list to switch |
| Camera | The webcam tracks your eyes after a 5-dot calibration; Recenter and Calibrate buttons | The back camera only; Flip camera switches to the front (without eye tracking) |

### 4.3 Thirty views

- **Human eyes (15):** human baseline, red-blind, macular degeneration, blue-blind, total colour blindness, cataract, glaucoma, diabetic retinopathy, hemianopia, floaters, astigmatism, short-sighted, long-sightedness with age, migraine aura, newborn
- **Animals (15):** cat, dog, horse, eagle, honeybee, housefly, pit viper, chameleon, owl, goat, dragonfly, jumping spider, bat, mantis shrimp, robin

The views that work best with eye tracking (the effect follows your gaze): macular degeneration, glaucoma, hemianopia, floaters, diabetic retinopathy, migraine aura, eagle and jumping spider. The owl's lens is fixed; look toward an edge to "turn your head".

### 4.4 Information cards

Each card shows, in order: name, description, four figures (field of view, acuity, colour, motion), a **spectrum bar**, **The gap**, and a short note.

- **The spectrum bar** runs from 300 to 700 nm and marks the visible range and the cone sensitivity peaks.
- **The gap:** one or two sentences on what this picture cannot do. For example:
  - Human: "This isn't the 'correct' world either."
  - Red-blind: if this looks the same as Human to you, it may be the world you see every day.
  - Cataract: real yellowing happens over years; many people only notice after surgery, when the world suddenly looks blue.
  - Honeybee: the purple is a colour we chose for ultraviolet; a bee sees a colour humans have no name for.

### 4.5 Safety

- Flashing: the migraine aura originally flickered 9 times a second; it now flows slowly. The site respects the system's "reduce motion" setting, and the start screen carries a warning.

### 4.6 About accuracy

Every view in Eyescapes is a simulation: our closest imagining, not a record of what any animal or person actually sees. Real perception differs from one individual to another, even within the same species or the same eye condition. The figures on each card are approximate. The source of each figure is listed in [sources.md](sources.md).

Eyescapes is not meant to be a scientific encyclopedia. It is meant to offer more ways of looking, so that the distance between one eye and another becomes something you can feel. It is not medical information; anyone concerned about their own eyes should see an eye care professional.

## 5. Story directions explored

### Direction 1: The blind men and the elephant

Something is hidden in the landscape that human eyes cannot see. Each borrowed eye reveals only one fragment:

- Bee: symbols painted on flowers in ultraviolet
- Snake: a few still-warm stones arranged in a shape
- Eagle: words far away
- Bat: an outline "heard" in the dark
- Robin: a direction

The viewer gathers the fragments and pieces the picture together. The final line: "Did you think this was the whole picture? There are countless eyes you have not borrowed."
Strength: story and interaction become one; the viewer acts out the parable themselves.

### Direction 2: Plato's cave

Starting from the baseline, the viewer takes what they see for reality. Switching to another eye feels like leaving the cave, but only leads into another cave. The ending: no one stands outside every cave. The most philosophical direction, but the hardest to enter.

### Direction 3: One day in the same landscape

From dawn to night, different eyes take turns "on watch": the eagle and bee by day, the cat and dog at dusk, the owl and bat at night. The viewer discovers that the landscape is always busy; they have simply missed most of it.

### The two tabs as two chapters

- **Animals: "The world is bigger than what you see."** Other eyes see what you cannot.
- **Human eyes: "What you see changes, too."** One lifetime of eyes: newborn → adult → long-sightedness with age → cataract → glaucoma.
- Both chapters return to the baseline, so the viewer confirms the opening line for themselves, and the closing line appears.

## 6. Principles

- The story is a light thread: one or two sentences per step, never long passages to read.
- Honesty: a simulation is "the closest we can imagine", not "what they see". The gap notes stay.
- The spectrum bar stays.
- Content about eye conditions should be reviewed by professionals.
- Before adding any flashing or fast-changing effect, keep it below 3 flashes per second and support "reduce motion".

## 7. References

- Thomas Nagel, "What Is It Like to Be a Bat?", *The Philosophical Review*, 1974
- Jakob von Uexküll, *A Foray into the Worlds of Animals and Humans* (*Umwelt*), 1934
- Ed Yong, *An Immense World: How Animal Senses Reveal the Hidden Realms Around Us*, 2022
- The parable of the blind men and the elephant
- Plato, the allegory of the cave, *Republic*, Book VII
