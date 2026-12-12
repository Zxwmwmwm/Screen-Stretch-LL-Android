# Screen stretch for LeviLauncher Android

## Introduction

Screen stretch changes the proportions of the Minecraft Bedrock world without resizing your HUD, hotbar, or touch controls. Make the view wider, taller, or both. The effect is local to your device.

## Features

- **Horizontal stretch:** Adjust width from 100% to 200% without changing height.
- **Vertical stretch:** Adjust height from 100% to 200% without changing width.
- **4:3-style width:** Set the width automatically based on your current aspect ratio. The vertical slider stays independent.
- **Reset to 100%:** Restore both sliders to 100% and turn off the 4:3 preset.

## System Requirements

| Requirement | v1.0.19 |
| --- | --- |
| Platform | Android 9 or later, 64-bit ARM (`arm64-v8a`) |
| Launcher | LeviLauncher Android with Preloader and Mod Menu |
| Minecraft Bedrock target | 26.70 for Android ARM64 |

## Installation

1. Install [LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android/releases) with Preloader support.
2. Download `ScreenStretch.mcmod` from [Releases](https://github.com/Zxwmwmwm/Screen-Stretch-LL-Android/releases) and import it through the launcher’s mod manager.
3. Enable **ScreenStretch** in the launcher, start Minecraft, and enter a world.
4. Open **Mod Menu → Screen stretch** to adjust the view.

## Showcase

![Screen stretch showcase animation](./docs/showcase/Showcase.gif)

## Settings to Try

Turn off **4:3-style width** before setting the horizontal slider manually. Look at a square block and compare it with the hotbar as you change the sliders.

| Horizontal | Vertical | Result |
| --- | --- | --- |
| 100% | 100% | Original proportions |
| 150% | 100% | Wider blocks, same height |
| 100% | 150% | Taller blocks, same width |
| 150% | 150% | A zoomed-in view with the original proportions |

## Contact & Troubleshooting

- **Width slider won’t change the view:** Turn off **4:3-style width**. The preset controls the width while it’s enabled.
- **No visible change:** Check that the mod is enabled and try 150% horizontal with 100% vertical. Use **Reset to 100%** to compare with the original view.

When [reporting an issue](https://github.com/Zxwmwmwm/Screen-Stretch-LL-Android/issues), include your Minecraft and launcher versions, both slider values, and whether the preset is enabled. If available, attach `screen-stretch.log` from the mod’s config folder.

## Credits

Developed by [Zxwmwmwm](https://github.com/Zxwmwmwm) for [LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android).
