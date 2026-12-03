# Eyescapes

**What you see is only your version of the world.**

![Eyescapes cover: a viewing scope on a cliff, looking out over the sea](docs/cover.png)

Eyescapes is a web piece about seeing. You stand on a cliff overlook, step up to a viewing scope, and look out to sea through the eyes of 15 animals and 15 human eye conditions. It is the same world each time; only what you can see changes.

Every view also says what the screen *cannot* show. A screen can only take colour away, never add a colour you lack, so each view comes with a short "gap" note, the human baseline included.

## How it works

- **Cover:** click the scope (or the gold button) to walk up to it and look through.
- **Inside the scope:** turn the ring around the lens to change eyes. Drag to look around, and look down to find the bridge, the harbour and the boats below the cliff.
- **Distance is acuity:** a lighthouse island sits about 330 m out. Human eyes see a dot; an eagle can read the sign and watch the keeper step outside.
- **AR on your phone:** point your phone's back camera at the world around you and see it through other eyes.
- **Eye tracking (computer + webcam):** in *Camera modes*, the lens follows your gaze after a 5-dot calibration. Hold a long blink to switch eyes. Video is processed on the device and never uploaded.

## Views

- **Human eyes (15):** baseline, red-blind, macular degeneration, blue-blind, total colour blindness, cataract, glaucoma, diabetic retinopathy, hemianopia, floaters, astigmatism, short-sighted, long-sightedness with age, migraine aura, newborn
- **Animals (15):** cat, dog, horse, eagle, honeybee, housefly, pit viper, chameleon, owl, goat, dragonfly, jumping spider, bat, mantis shrimp, robin

Every view is a simulation, the closest we can imagine, not what these eyes actually see. Real perception differs from one individual to another, and the figures on each card are approximate. Eyescapes is not a scientific encyclopedia; it offers more ways of looking.

## Run it

It is a single `index.html` (Three.js r128 and MediaPipe Face Landmarker from CDNs). Open it from any static host. The camera modes need HTTPS, so use GitHub Pages:

1. Settings → Pages → Source: *Deploy from a branch*
2. Branch: `main`, folder: `/ (root)` → Save
3. Open `https://<your-username>.github.io/<repo-name>/`

## Safety

Some views show moving light patterns (migraine aura, bat). The aura moves slowly, and the piece respects the system "reduce motion" setting.

## Credits

Eyescapes is a project by Ying-Ju Chen. It began as a pitch in ASU's *Designing Extended-Reality (XR) Experiences* course in October 2025, and the concept, story and design are hers. Claude (Anthropic) helped with coding, research and fact-checking along the way.

## Origin

The first pitch already had the core of the piece: a crystal lens that shows the world through another animal's eyes.

![Original pitch title slide: Eyescape, Seeing the World Through Animals' Eyes, Ying-Ju Chen, Oct 16 2025](docs/pitch/01-title.jpg)

![Original pitch: swipe with a virtual hand to change the animal, and the crystal filter shifts to its vision](docs/pitch/02-xr-interaction.jpg)

![Original pitch: visual planning for the fly, cat and bird filters](docs/pitch/04-visual-planning.jpg)

More of the pitch is in the [project brief](docs/project-brief.md#from-the-original-pitch). Icons in the pitch slides are from [Flaticon](https://www.flaticon.com/).

## Project brief

The concept, the views, the story directions explored and the design principles: [docs/project-brief.md](docs/project-brief.md)

Where every figure on the information cards comes from: [docs/sources.md](docs/sources.md)

## References

- Thomas Nagel, "What Is It Like to Be a Bat?" (1974)
- Jakob von Uexküll, *Umwelt*
- Ed Yong, *An Immense World* (2022)
