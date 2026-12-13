<picture>
  <source media="(max-width: 650px)" srcset="Docs~/skyline-mobile.svg">
  <img src="Docs~/skyline.svg" width="100%" alt="Avinir Nikolaev | Unity game developer">
</picture>

I build gameplay systems for mobile and PC games. My work includes offline progression, rendering budgets on Android, in-app purchases and analytics.

[Portfolio](https://avinir-nikolaev-unity.devotedfluke8.chatgpt.site/) · [LinkedIn](https://www.linkedin.com/in/avinir-nikolaev-4804b1261/) · **Open to remote work**

## Switchyard · railway puzzle

[![Switchyard · three trains on a single line](https://raw.githubusercontent.com/avinir-nikolaev/switchyard/main/board.svg)](https://avinir-nikolaev.github.io/switchyard/)

**[Play in your browser](https://avinir-nikolaev.github.io/switchyard/)** · [C# rules and architecture](https://github.com/avinir-nikolaev/switchyard) · [Replay tests](https://github.com/avinir-nikolaev/switchyard/blob/main/test.cjs)

A C# compiler maps all 210 train arrangements and 720 legal moves. The browser uses that map to show the shortest route from any position, even after a detour. Undo a move or replay the whole shift.

## Tidebound · two-player harbour

**[Download for Windows](https://github.com/avinir-nikolaev/orchard-drift/releases/tag/tidebound-v1.0.0)** · [Gameplay and source](https://github.com/avinir-nikolaev/orchard-drift/tree/main/Tidebound) · [Raw timings](https://github.com/avinir-nikolaev/orchard-drift/blob/main/Tidebound/comparison.csv)

Two skiffs share a warehouse and race the tide to fill orders. The host owns scoring and cargo. Players can share a keyboard or connect over TCP on a trusted LAN. Unity Addressables loads two trade routes.

For a school of 2,048 fish, I compared an all-pairs search with a spatial grid in Unity Entities. Both produced the same neighbour counts across 2,867,200 checks.

[![Median ECS update time dropped from 21.566 ms to 0.437 ms. Peak allocated memory stayed near 268 MiB.](https://raw.githubusercontent.com/avinir-nikolaev/orchard-drift/main/Tidebound/results.svg)](https://github.com/avinir-nikolaev/orchard-drift/tree/main/Tidebound#before-and-after)

The speedup applies to the ECS update. The [six-run breakdown](https://github.com/avinir-nikolaev/orchard-drift/blob/main/Tidebound/runs.md) includes rendering and memory measurements.

## Orchard Drift · single-player WebGL

[![Orchard Drift · time-lapse recorded in Unity](https://raw.githubusercontent.com/avinir-nikolaev/orchard-drift/main/Docs~/growth.gif)](https://avinir-nikolaev.github.io/orchard-drift/)

**[Play the island demo](https://avinir-nikolaev.github.io/orchard-drift/)** · [Source and architecture](https://github.com/avinir-nikolaev/orchard-drift) · [Performance report](https://github.com/avinir-nikolaev/orchard-drift/tree/main/Bench)

Pick apples, leave and come back to a new harvest. Injecting the clock and save store lets the same C# model drive the playable scene, this accelerated preview and the offline progression tests.

<details>
<summary>Windows render benchmark · frame times and memory</summary>

![900 measured frames at each resolution on an RTX 3060](https://raw.githubusercontent.com/avinir-nikolaev/orchard-drift/main/Bench/results.svg)

The camera renders into a texture with synchronous GPU readback. These numbers describe offscreen throughput on Windows. Browser performance depends on the device and display.

</details>

<a href="https://avinir-nikolaev.github.io/lumen-relay/">
<picture>
  <source media="(max-width: 650px)" srcset="Docs~/relay-mobile.svg">
  <img src="Docs~/relay.svg" width="100%" alt="Play Lumen Relay in your browser">
</picture>
</a>

**[Play Lumen Relay](https://avinir-nikolaev.github.io/lumen-relay/)** · [Unity project](https://github.com/avinir-nikolaev/lumen-relay) · [Board logic](https://github.com/avinir-nikolaev/lumen-relay/blob/main/Assets/Board.cs)

A single 32-bit integer holds all 25 lights. Each move flips a tile and its neighbours. Repeat the move to undo it.

## Unity packages

Install each package with Unity Package Manager. Every project includes C# tests that run on GitHub Actions.

| Project | Engineering question |
| --- | --- |
| [Checkpoint journal](https://github.com/avinir-nikolaev/unity-save-system) | How do you recover the previous save after a write is interrupted? |
| [Lease pool](https://github.com/avinir-nikolaev/unity-object-pooling) | Can an old callback accidentally release an object that has been rented again? |
| [Stack inventory](https://github.com/avinir-nikolaev/unity-inventory-system) | How do you keep both inventories consistent when a transfer fails? |
| [Signal graph](https://github.com/avinir-nikolaev/unity-state-machine) | What happens when an observer requests another transition mid-dispatch? |

## Selected shipped work

- **[Obby All Games: Dash or Die](https://play.google.com/store/apps/details?id=com.grab.dash&hl=en)** · Designed Android quality presets based on RAM and CPU cores. The game lowers quality on low-memory warnings and saves the choice.
- **Grow a Garden: Plant & Harvest** · Saved plant state and UTC timestamps so crops could grow between sessions. Integrated purchases and restoration.
- **[DarkLight: Platformer](https://store.steampowered.com/app/2649040/DarkLight_Platformer/)** · Contributed to a 2D platformer with 150 levels across five biomes.
- **[Morgman](https://store.steampowered.com/app/2926350/Morgman/)** · Worked on a first-person survival horror game built around exploration and puzzles.
