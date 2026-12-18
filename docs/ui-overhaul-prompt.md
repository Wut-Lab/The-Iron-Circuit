# Prompt: UI overhaul for The Iron Circuit

You are working on `index.html`, a single-file three.js armored racing game (no build step).
Overhaul the menu UI for **simplicity and ease of use**. It must look good and feel good to use
on desktop (mouse, keyboard, gamepad) and phones (touch, landscape and portrait).
Keep the existing industrial / military look (riveted steel panels, hazard stripes,
Black Ops One + Oswald, amber `--y` accent). Do not change gameplay.

## Reference games and what to borrow

| Game | Borrow |
|---|---|
| Mario Kart 8 Deluxe | Few, large choices per screen. Pick a course from picture tiles, not a word list. One obvious button moves you forward. |
| Forza Horizon 5 | A hub of big mode tiles. A persistent top bar with rank and money. A bottom bar showing which keys / buttons do what. |
| Gran Turismo 7 | Calm layout and clear type hierarchy. The Start button is always in the same place. A short summary card before the race. |
| Trackmania | The fastest path to driving is one click. Minimal chrome, snappy transitions. |

## Requirements

1. **Main menu = hub.**
   - Header: game title on the left; rank chip (rank name + XP bar) and bank chip on the right.
   - One large primary tile: **Quick race**.
   - A grid of mode tiles below it, each with an icon and one short line:
     Championship, Time trial, Combat race, Free roam, Split screen (hidden on touch), Tutorial.
   - A row of icon buttons: Garage, Shop, Contracts (with badge), Settings.
   - Credits becomes a small text link at the bottom. The controls hint is
     shown only on desktop, as small text.
2. **Shared screen frame.** Every menu screen gets the same frame: a header with a Back
   button (with an Esc hint) on the left and the title, a scrolling body, and a footer
   action bar with the primary action on the right. The footer stays visible while the
   content scrolls, so Start is always reachable, even on a phone.
3. **Race setup.**
   - Tracks are picture cards: an outline of the circuit drawn from its control points,
     the track name, and medal / best lap. Mirror mode flips the outline. Locked tracks show a lock.
   - Tank: chip row plus the existing stat bars.
   - Laps, Difficulty, Opponents, Mirror and Rubber-banding sit in a compact grid of
     segmented controls instead of a long column.
4. **Results.** A big placement banner (1st / 2nd / 3rd in medal colours, otherwise plain),
   then the table and payout. Actions in the footer bar.
5. **Settings.** Split into tabs: General, Audio, Controls.
6. **Feel.** Screens fade and slide in (about 180 ms; none with `prefers-reduced-motion`).
   Tiles lift on hover and press down on click. Arrow keys and the gamepad d-pad move focus
   between buttons in the open screen; Enter / A selects; Esc / B goes back.
   A focused element always has a clear amber ring.
7. **Phones.** Menus fill the screen. Tap targets are at least 44 px. No horizontal page scroll.
   Short landscape screens use tighter spacing so the hub fits without scrolling.

## Constraints

- Keep every existing element id, `data-go` route and function the game logic uses, or
  update every reference.
- Keep the garage / shop 3D stage layout as is; only give its panel the shared frame.
- Leave the in-race HUD alone.
- No new external libraries. Organized, commented CSS sections.
- Verify with Playwright screenshots at 1280×760 and an emulated phone, plus a full race
  through to results, with no console errors.
