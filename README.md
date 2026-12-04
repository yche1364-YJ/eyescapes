# Eyescapes

**What you see is only your version of the world.**

![Eyescapes cover: a viewing scope on a cliff, looking out over the sea](docs/screenshots/01-cover.jpg)

Eyescapes is a web piece about seeing. You stand on a seaside overlook, step up to a viewing scope, and look out to sea through the eyes of 15 animals and 15 human eye conditions, and hear it through their ears. It is the same world each time; only what you can perceive changes.

Even you, reading this right now, may not see what I see. Every pair of eyes is different, and we can never step into another's sight. All we can experience is the gap. We cannot fully understand another person, but we can notice that our views differ, and stay kind in a world we each see a little differently.

## How it works

| | |
|---|---|
| ![Choose how to look](docs/screenshots/02-choose.jpg) | **Choose how to look.** Click the scope and pick a mode: **Eye-tracked** (webcam; the lens follows your gaze), **Real-world AR** (phone only; the back camera becomes the world), or continue without a camera. |
| ![Looking through the scope](docs/screenshots/03-scope-human.jpg) | **Look through the scope.** Drag the colour wheel, or turn the ring around the lens, to switch eyes. Switch between **Human eyes** and **Animals** below the wheel. The gold pointer marks the current eye. |
| ![Info card, page 1](docs/screenshots/05-info-1.jpg) | **Info.** A round card the size of the lens: field of view, acuity, colour, motion and the visible spectrum. |
| ![Info card, page 2](docs/screenshots/06-info-2.jpg) | **What we can't show.** Tap, or swipe, for the second card: what this simulation cannot show, the human baseline included. |
| ![About](docs/screenshots/07-about.jpg) | **About.** Five stacked round cards: the idea, its limits, what we can do, and credits. Tap the right side for the next card, the left side for the previous one. |

### Three of the 30 views

| Honeybee | Horse | Pit viper |
|---|---|---|
| ![Honeybee: compound eye with ultraviolet patterns](docs/screenshots/04-honeybee.jpg) | ![Horse: a wide horizontal pupil and an almost 360° field](docs/screenshots/04-horse.jpg) | ![Pit viper: a slit pupil and heat drawn as colour](docs/screenshots/04-pit-viper.jpg) |

### On a phone

| Cover | Choose | Scope | Info |
|---|---|---|---|
| ![Phone cover](docs/screenshots/m1-cover.jpg) | ![Phone chooser](docs/screenshots/m2-choose.jpg) | ![Phone scope](docs/screenshots/m3-scope.jpg) | ![Phone info](docs/screenshots/m4-info.jpg) |

## Views

- **Human eyes (15):** baseline, red-blind, macular degeneration, blue-blind, total colour blindness, cataract, glaucoma, diabetic retinopathy, hemianopia, floaters, astigmatism, short-sighted, long-sightedness with age, migraine aura, newborn
- **Animals (15):** cat, dog, horse, eagle, honeybee, housefly, pit viper, chameleon, owl, goat, dragonfly, jumping spider, bat, mantis shrimp, robin

**Distance is acuity.** A lighthouse island sits about 330 m out. Human eyes see a dot; an eagle can read the sign and watch the keeper step outside.

## Sound

- **Before you look:** a soft, slow chord pad and the sea.
- **Inside the scope:** no music, only the environment, heard through each eye's ears. A shared soundscape (sea, distant voices, birds, ultrasound, low vibration) is filtered by that animal's hearing range: an owl hears the distant voices clearly, a snake hears only low rumbles and ground vibration, a bat hears ultrasound (pitched down so you can hear it), a honeybee feels the waggle-dance pulses, and a newborn hears the world muffled.
- All sound is synthesised in the browser; there are no recordings.

## Honesty about limits

Every view is a simulation, the closest we can imagine, not what these eyes or ears actually perceive. A screen can only take colour away; it cannot add ultraviolet, infrared or echolocation. Perception differs from person to person, and the figures on each card are approximate. Each view ends with what it cannot show. Eyescapes is an invitation to notice the gap, not a scientific encyclopedia.

Where every figure comes from, vision and hearing: [Sources page](https://yche1364-yj.github.io/eyescapes/sources.html) (also in [docs/sources.md](docs/sources.md))

## Run it

It is a single `index.html` (Three.js r128 and MediaPipe Face Landmarker from CDNs). Open it from any static host. The camera modes need HTTPS, so use GitHub Pages:

1. Settings → Pages → Source: *Deploy from a branch*
2. Branch: `main`, folder: `/ (root)` → Save
3. Open `https://<your-username>.github.io/<repo-name>/`

Video from the camera is processed on the device and never uploaded.

## Accessibility and safety

Some views show moving light patterns (migraine aura, bat). The piece respects the system "reduce motion" setting. Buttons, cards and the wheel work with the keyboard (arrow keys, Esc).

## Credits

Created by **Ying-Ju Chen**, built with Claude (Anthropic). © 2026 Ying-Ju Chen. All rights reserved.

The idea grew from phenomenology, and one simple thought: what we see is not simply what is there.

## Origin

Eyescapes began as a pitch in ASU's *Designing Extended-Reality (XR) Experiences* course in October 2025. The first pitch already had the core of the piece: a crystal lens that shows the world through another animal's eyes.

![Original pitch title slide: Eyescape, Seeing the World Through Animals' Eyes, Ying-Ju Chen, Oct 16 2025](docs/pitch/01-title.jpg)

![Original pitch: swipe with a virtual hand to change the animal, and the crystal filter shifts to its vision](docs/pitch/02-xr-interaction.jpg)

More of the pitch, and the full concept and design principles, are in the [project brief](docs/project-brief.md). Icons in the pitch slides are from [Flaticon](https://www.flaticon.com/).
