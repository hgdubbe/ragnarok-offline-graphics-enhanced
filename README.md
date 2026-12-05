# Ragnarok Offline: Graphics Enhanced

Four optional mods for Ragnarok Offline share one in-game settings menu. Install any one on its own or combine the effects you want. This repository is a directory, not a mod or an installer.

## Find a mod

| Mod | What it changes | Where to find it |
| --- | --- | --- |
| **Environment+** | Replaces Details+, Wildlife+ and Weather+: painted grass, rubble, enhanced water, habitat-specific animals and regional weather. Disable or move the three old packages before enabling it. | [Repository, showcase, and setup](https://github.com/hgdubbe/ragnarok-offline-environment-plus#readme) |
| **Textures+** | Adds adjustable relief shading and parallax. The optional art pack replaces world textures and includes rebuilt 2× sprites. | [Repository, showcase, and setup](https://github.com/hgdubbe/ragnarok-offline-textures-plus#readme) |
| **Picture Controls+** | Adjusts exposure, contrast, saturation, and tone mapping for the game scene without recoloring the menus. | [Repository, showcase, and setup](https://github.com/hgdubbe/ragnarok-offline-picture-controls-plus#readme) |
| **Light+** | Changes how sunlight, shadows, and indoor fixtures look across the day and night. Enables full realtime lightning. See the module for features that require the optional Windows lighting bridge. | [Repository, showcase, and setup](https://github.com/hgdubbe/ragnarok-offline-light-plus#readme) |


## Install ZIPs

- [Environment+ 1.0.0 install ZIP](https://github.com/hgdubbe/ragnarok-offline-environment-plus/releases/download/install-v1.0.0/eG-Environment-plus-1.0.0.zip)
- [Light+ ZIP](https://github.com/hgdubbe/ragnarok-offline-light-plus/releases/download/install-v0.10.1/eG-Light-plus-0.10.1.zip)
- [Picture Controls+ ZIP](https://github.com/hgdubbe/ragnarok-offline-picture-controls-plus/releases/download/install-v1.1.0/eG-Picture-Controls-plus-1.1.0.zip)
- [Textures+ complete install pack (volumes 001–005 and reassembly manual)](https://github.com/hgdubbe/ragnarok-offline-textures-plus/releases/tag/install-512)


## Install and open the controls

1. Use **Ragnarok Offline 1.8.5 or later**. Open the mod's README for its package layout and any optional files.
2. In the Ragnarok Offline launcher, go to **Settings → Mods** to install and enable the mod, then apply the change. Follow the module README if it calls for reopening the game.
3. In game, press **Esc → Graphics Enhanced** and select the mod's tab. Each enabled suite mod adds its own tab to the same window.

The GitHub repositories contain the source and showcases. Use the install ZIPs above rather than GitHub’s automatic source archives. GitHub source ZIPs are not necessarily ready-to-install mod ZIPs; follow each README for what to install. Textures+ ships as one split archive with both GRFs and the controls. The optional Light+ bridge is separate.

## open

light: 
- fix: snow layer on ground not respecting new lighting, always 100% brightness
- fix: reflections in water using default lighting instead of modded lighting
- fix: player, npc, enemy sprites not respecting global lighting, only shadows
- fix: terrain architecture: break up hard light borders between tiles, should fade into another to prevent chessboard look
- fix: border pass to prevent aliasing
- add: provide easy automated way to implement https://github.com/Flux159/ragnarokoffline.app/pull/787 in local install for new environemtn mod versions
- workflows:
  - architecture outdoors: enhance mesh with modeled windows, enable light for windows at night done and proven to work (prontera)
  - props: inspect, decide what it is, how and where it emits light, choose corret emitter surface, add if required surface is missing, add  fitting light, add effect to enhance fidelity proven to work
  - architecture indoors: mostly windows, exists but not proven yet
  - full world sweep when workflows work and i have 30 trillion tokens spare lol
- add: Will-o’-the-wisps in dark themed maps, erratic movement, moving fast from one place to another, then hovering there. approach player, then suddenly retreat by darting away. blueish-white electrical light.
- add: fireflies in normal themed maps, on grass. slowly hovering, calm movement, unbothered by player. mostly singular, sometimes gathering to little swarms, fade in and out. chemical green light.
- add: give player and entities subtile light aura to highlight in dark envirnment
- add: on maps without artificial light sources: subtile, diffuse lightshafts from moon illuminating the scene to prevent 100% darkness

general:
- fix: walking or moving around with a pushcart equipped, it made movement sound. make it a toggle
- add: indoor/outdoor lookup table: rAthenas table is often wrong and defaults to outdoor
- rework: migrate prontera to https://github.com/d4rk5s/new-prontera (permission by d4rk5s (Author) granted)
- rework: have critters, rubble, grass, light, weather use lookup table
- rework: unification, simplification of menu: 
  - instead of 5 sliders regulating night illuminiation, have 2: night brightness, stock light vs dynamic light.
  - same for day
  - hide atomical settings behind adavanced section
  - maybe a wizard guiding the player and showing the changes live ingame at matching locations/time/weather?
