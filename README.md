<picture>
  <source media="(max-width: 650px)" srcset="Docs~/skyline-mobile.svg">
  <img src="Docs~/skyline.svg" width="100%" alt="Avinir Nikolaev | Unity game developer">
</picture>

I build gameplay systems for mobile and PC games. My work includes offline progression, rendering budgets on Android, in-app purchases and analytics.

[Portfolio](https://avinir-nikolaev-unity.devotedfluke8.chatgpt.site/) · [LinkedIn](https://www.linkedin.com/in/avinir-nikolaev-4804b1261/) · **Open to remote work**

<a href="https://megaaivantrack-commits.github.io/lumen-relay/">
<picture>
  <source media="(max-width: 650px)" srcset="Docs~/relay-mobile.svg">
  <img src="Docs~/relay.svg" width="100%" alt="Play Lumen Relay in your browser">
</picture>
</a>

**[Play Lumen Relay](https://megaaivantrack-commits.github.io/lumen-relay/)** · [Unity project](https://github.com/megaaivantrack-commits/lumen-relay) · [Board logic](https://github.com/megaaivantrack-commits/lumen-relay/blob/main/Assets/Board.cs)

A single 32-bit integer holds all 25 lights. Each move flips a tile and its neighbours. Repeat the move to undo it.

## Unity packages

Install each package with Unity Package Manager. Every project includes C# tests that run on GitHub Actions.

| Project | Engineering question |
| --- | --- |
| [Checkpoint journal](https://github.com/megaaivantrack-commits/unity-save-system) | How do you recover the previous save after a write is interrupted? |
| [Lease pool](https://github.com/megaaivantrack-commits/unity-object-pooling) | Can an old callback accidentally release an object that has been rented again? |
| [Stack inventory](https://github.com/megaaivantrack-commits/unity-inventory-system) | How do you keep both inventories consistent when a transfer fails? |
| [Signal graph](https://github.com/megaaivantrack-commits/unity-state-machine) | What happens when an observer requests another transition mid-dispatch? |

## Selected shipped work

- **[Obby All Games: Dash or Die](https://play.google.com/store/apps/details?id=com.grab.dash&hl=en)** · Designed Android quality presets based on RAM and CPU cores. The game lowers quality on low-memory warnings and saves the choice.
- **Grow a Garden: Plant & Harvest** · Saved plant state and UTC timestamps so crops could grow between sessions. Integrated purchases and restoration.
- **[DarkLight: Platformer](https://store.steampowered.com/app/2649040/DarkLight_Platformer/)** · Contributed to a 2D platformer with 150 levels across five biomes.
- **[Morgman](https://store.steampowered.com/app/2926350/Morgman/)** · Worked on a first-person survival horror game built around exploration and puzzles.
