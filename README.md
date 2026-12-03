# Samsung Flip BlackBerry

![Status: work in progress](https://img.shields.io/badge/status-work%20in%20progress-yellow)
![Phone: Galaxy Z Flip 7](https://img.shields.io/badge/phone-Galaxy%20Z%20Flip%207-blue)
![Keyboard: M4 mini](https://img.shields.io/badge/keyboard-M4%20mini%20Bluetooth-lightgrey)

A broken Galaxy Z Flip 7, bought for about a quarter of the price, turned into a small keyboard phone: the cover screen becomes the only screen, and one printed case holds the folded phone and a working keyboard.

Inspired by [Marcin Plaza's video](https://www.youtube.com/watch?v=qy_9w_c2ub0) and [project page](https://www.pcbway.com/project/shareproject/A_Modified_zFlip_5_969c2c62.html).

[Timeline](docs/timeline.md) · [Thought process](docs/thought-process.md) · [Build guide](docs/build-guide.md) · [Hardware](docs/hardware.md) · [Software setup](docs/software-setup.md) · [Credits](docs/credits.md) · [Sources](docs/sources.md)

| Assembled | Powered, keys lit |
|---|---|
| ![Phone in case](media/2026-11-09_120045_phone-in-case-off.jpg) | ![Phone and keyboard lit](media/2026-11-09_120958_phone-and-keys-lit.jpg) |

## Table of contents

- [About](#about)
- [How to read this repository](#how-to-read-this-repository)
- [How it differs from the inspiration](#how-it-differs-from-the-inspiration)
- [Parts](#parts)
- [Where the build stands](#where-the-build-stands)
- [Roadmap](#roadmap)
- [Open questions](#open-questions)
- [Repository layout](#repository-layout)
- [Acknowledgments](#acknowledgments)
- [License](#license)

## About

I bought a broken Flip 7 for a quarter of the price, to reconfigure it to work on the front screen with a working keyboard and a case that holds both (**Told**). In the photos the inner screen is dark and the cover screen works (**Photo**), so the phone stays folded and the keys sit below it.

## How to read this repository

| Tag | Meaning |
|---|---|
| **Told** | From my own description of the project |
| **Photo** | Visible in a photo in [`media/`](media/README.md) |
| **Source** | From a page listed in [`docs/sources.md`](docs/sources.md) |
| **Inferred** | A reasonable reading of the evidence that I have not confirmed |

Times come from photo and screenshot filenames. The images carry no other date information.

## How it differs from the inspiration

| | Marcin Plaza's build (**Source**) | Mine |
|---|---|---|
| Phone | Broken Z Flip 5 | Broken Z Flip 7 (**Told**) |
| Phone internals | Hinge and some parts removed, rehoused | Left whole and folded (**Photo**) |
| Keyboard | BlackBerry Q10 keyboard, custom flex PCB, Arduino Pro Micro as a USB keyboard | M4 mini keyboard with its own board and battery (**Photo**) |
| Enclosure | CNC-machined aluminum, sliding | 3D printed, fixed (**Photo**) |
| Files | Not released | Case modified from someone else's file (**Told**) |

## Parts

| Part | Detail | Tag |
|---|---|---|
| Phone | Galaxy Z Flip 7, broken | Told |
| Keyboard | PCB labelled "M4" with date 20260526; 300 mAh cell; USB-C | Photo |
| Stock bracket | Black 3D-printed magnetic backplate, replaced by the case | Photo |
| Case | "Z Flip Keyboard Case - v3", two parts: Case and Lid | Photo |
| Filament | Translucent blue; material not recorded | Photo |

## Where the build stands

| Area | State | Tag |
|---|---|---|
| Case printed and cleaned | Done | Photo |
| Keyboard moved into the case | Done | Photo |
| Phone seated in the case | Done | Photo |
| Keyboard powers on | Done; backlight lit | Photo |
| Phone powers on | Done; lock screen on the cover display | Photo |
| Keyboard paired and typing | Not documented yet | - |
| Apps on the cover screen | Not documented yet | - |

## Roadmap

- [x] Get a broken Flip
- [x] Get a small keyboard
- [x] Print the case
- [x] Fit the keyboard and the phone
- [ ] Finish phone setup on the cover screen
- [ ] Pair the keyboard and record typing
- [ ] Set up apps on the cover screen
- [ ] Daily use test: battery, heat, signal
- [ ] Refine the case

## Open questions

- [ ] Link and license for the original case design, and what I changed.
- [ ] What exactly is broken on the phone, and what I paid.
- [ ] Is the phone in the April photo the same one?
- [ ] Printer, filament and settings.
- [ ] Where the keyboard was bought.

## Repository layout

```text
zflip-blackberry/
├── README.md
├── cad/           (why the case files are not here yet)
├── docs/
│   ├── timeline.md
│   ├── thought-process.md
│   ├── build-guide.md
│   ├── hardware.md
│   ├── software-setup.md
│   ├── credits.md
│   └── sources.md
└── media/         (22 photos and screenshots, indexed)
```

## Acknowledgments

- **Marcin Plaza**, for the idea.
- **The original case designer**, to be named once I add the link. See [credits](docs/credits.md).

Not affiliated with Samsung, BlackBerry or the keyboard maker.

## License

No license chosen yet. The case is modified from someone else's file, so its license depends on theirs.
