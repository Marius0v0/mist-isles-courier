# Mist Isles Courier（雾屿邮差）

An original open-world courier game. Sail and walk freely across 16 misty islands, deliver letters in any order, take 16 side quests from islanders, trade crops and goods at markets and merchant ships, upgrade your boat, and brave pirates and a sea monster in dangerous waters.

## World

- **16 islands, 17 NPCs** — post office, lighthouse, windmill, market, farm, port and more, connected by docks and a mist bridge you can walk across (your boat passes underneath).
- **Main route** — pick up 5 letters at the post office and deliver them in any order; an orange arrow points to your target with its distance. After a round you return to the post office for the next batch, or just keep roaming.
- **16 side quests** — deliveries, collecting, crop trading, escorting and visiting, tracked in the side-quest panel. Talk to NPCs by pressing E when close; nothing auto-triggers.
- **Economy** — earn star-shell coins, grow crops on the farm (90 seconds to mature), sell at markets and neutral merchant ships with fluctuating prices, and buy a faster sail, bigger backpack, night lamp, sea chart and repairs.
- **Day/night cycle** — a full 8-minute cycle (5 min day, 1 min dusk, 2 min night) with a rotating lighthouse beam.
- **Danger** — pirates chase and fire cannons in red waters; a sea monster surfaces with tentacle warnings. Neutral waters are safe for trading.
- **Save system** — autosave every 5 seconds plus a manual save button; position, coins, backpack, quests, upgrades and time of day persist in your browser (localStorage), with Continue / New Game on the title screen.

## Play

Open `game/index.html` in a browser, or run `node serve.ts` and open http://localhost:8080. Online: https://marius0v0.github.io/mist-isles-courier/game/

- Desktop: WASD to move, Shift to run, E to interact / board / leave the boat, Ctrl+S to save.
- Touch: virtual joystick, run button, and E interact button. The canvas keeps a fixed 720×900 logical resolution and scales proportionally, so islands stay round on phones.

The game is a single static HTML file (Canvas 2D, synthesized sound), fully offline with no external resources.
