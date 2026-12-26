<h1 align="center">Graveyard of the Pacific</h1>

<p align="center"><a href="https://themes.omarchy.org/themes/graveyard-of-the-pacific"><img src="https://themes.omarchy.org/badge.svg" alt="Listed on Omarchy Theme Marketplace"></a></p>

A dark, moody Omarchy theme built from smoky coastal basalt, sea-fog, warm salt-linen, and tarnished brass, featuring 12 original wallpapers of historical Pacific Northwest shipwrecks and lighthouses from the Graveyard of the Pacific.

## Preview

![Graveyard of the Pacific on a live desktop: the unknown-wreck wallpaper, a terminal showing the Iron & Salt palette, and Neovim displaying Omarchy's monitor-workspaces.lua](preview.png)

*Live desktop at 2560 × 1440 (stock-style top bar used for the preview). The window arrangement is for the preview only.*

## Install

The installer clones this repository into `~/.config/omarchy/themes/graveyard-of-the-pacific`, replacing any existing copy of that name, and switches to it immediately. Save local changes first.

```bash
omarchy theme install https://github.com/salmun-nister/omarchy-graveyard-of-the-pacific-theme
```

Then switch between the 12 included wallpapers with:

```bash
omarchy theme bg next
```

To return to a previously installed theme, run `omarchy theme set <theme-name>`.

## The palette

![Graveyard of the Pacific core palette card: exact swatches from colors.toml with roles, names, hex values, and keys](screenshots/palette.png)

| Role | Name | Hex | `colors.toml` key |
|---|---|---|---|
| Deepest canvas | Abyssal Basalt | `#0a0f10` | `darker_background` |
| Main background | Storm Basalt | `#141b1b` | `background` |
| Raised surface | Wet Slate | `#202a2b` | `lighter_background` |
| Comments / dim text | Coastal Fog | `#828a89` | `muted` |
| Primary text | Salt Linen | `#cec9be` | `foreground` |
| Soft highlight | Weathered Sail | `#dcd6c8` | `light_foreground` |
| Brightest text / cursor | Sea-Salt Foam | `#eae4d6` | `bright_foreground` |
| Active accent | Tarnished Brass | `#c29f66` | `accent` |
| Selection fill | Deep Swell | `#2a383a` | `selection` |

## Wallpapers

![Contact sheet of the 12 wallpapers, labeled by filename (not a desktop screenshot)](screenshots/wallpapers.jpg)

*Labeled contact sheet of the delivered wallpapers; not a desktop screenshot. Every image is 3840 × 2160, 16:9 sRGB JPEG.*

| # | Wallpaper | Scene |
|---|---|---|
| 01 | [Unknown wreck](backgrounds/01-unknown-wreck.jpeg) | Broken ribs of an unnamed wooden wreck pounded by surf beneath a conifer headland and sea stacks, a tribute to the hundreds of unrecorded vessels lost along the Graveyard of the Pacific |
| 02 | [*Peter Iredale*, Clatsop Spit](backgrounds/02-peter-iredale.jpeg) | Four-masted steel barque *Peter Iredale*, driven ashore October 25, 1906 on Clatsop Spit near Warrenton, Oregon, with her rusted skeleton ribs standing on mirror-wet sand at low tide |
| 03 | [*SS Pacific* and *Orpheus*, Cape Flattery](backgrounds/03-ss-pacific-and-ss-orpheus.jpeg) | Sidewheel steamer *SS Pacific* colliding with the full-rigged sailing ship *Orpheus* in heavy swell off Cape Flattery, Washington on November 4, 1875, the Pacific Northwest's deadliest maritime disaster |
| 04 | [*USS Shark*, Cannon Beach](backgrounds/04-uss-shark.jpeg) | U.S. Navy schooner *USS Shark*, wrecked crossing the Columbia River bar on September 10, 1846, shattered in the surf with an iron cannon washed ashore at Cannon Beach, Oregon |
| 05 | [*SS Admiral Benson*, Columbia River north jetty](backgrounds/05-ss-admiral-benson.jpeg) | Passenger steamship *SS Admiral Benson*, grounded in heavy fog and spray on Peacock Spit beside the Columbia River North Jetty, Washington on February 15, 1930 |
| 06 | [Yaquina Head Lighthouse](backgrounds/06-yaquina-head-lighthouse.jpeg) | Yaquina Head Lighthouse on the basalt headland north of Newport, Oregon. First lit August 20, 1873, rising above breaking storm surf as Oregon's tallest lighthouse |
| 07 | [Heceta Head Lighthouse](backgrounds/07-heceta-head-lighthouse.jpeg) | Heceta Head Lighthouse and keeper's quarters near Florence, Oregon. First lit March 30, 1894, sweeping its beam through coastal fog over dark conifers |
| 08 | [*Santo Cristo de Burgos*, Nehalem Spit](backgrounds/08-santo-cristo-de-burgos.jpeg) | Spanish Manila galleon *Santo Cristo de Burgos* (the "Beeswax Wreck"), lost in 1693 off Nehalem Spit and Neahkahnie Mountain, Oregon, wrecked in surf with barrels and wreckage on the beach |
| 09 | [*Golden Hind*, Whale Cove](backgrounds/09-golden-hind.jpeg) | Sir Francis Drake's galleon *Golden Hind* anchored in conifer-ringed Whale Cove, Oregon, depicting the regional 1579 anchorage legend on the central Oregon coast |
| 10 | [*J. Marhoffer*, Boiler Bay](backgrounds/10-j-marhoffer.jpeg) | Wooden steam schooner *J. Marhoffer*, burned and driven onto the rocks north of Depoe Bay, Oregon on May 18, 1910, leaving the massive rusted boiler drum that gave Boiler Bay its name |
| 11 | [*SS Valencia*, Vancouver Island](backgrounds/11-ss-valencia.jpeg) | Passenger steamer *SS Valencia*, wrecked on a reef near Pachena Point on the west coast of Vancouver Island, British Columbia on January 22, 1906, rolling in storm surf beside a cliff |
| 12 | [*Lupatia*, Tillamook Rock](backgrounds/12-lupatia.jpeg) | British barque *Lupatia* (*Lupata*), dashed against Tillamook Head, Oregon in a gale on January 3, 1881, just eighteen days before nearby Tillamook Rock Lighthouse ("Terrible Tilly") was first lit |

## Credits

All wallpapers are original work created by Salmun-Nister using Nano Banana (Gemini) and upscaled with Upscayl.

Released under the [MIT License](LICENSE). Copyright (c) 2026 Salmun-Nister.
