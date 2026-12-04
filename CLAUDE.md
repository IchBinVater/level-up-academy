# Level Up Academy (v8)

A homeschool hub website with a built-in pixel-art party auto-battler called **"lol Up"**.
Everything lives in one self-contained file: `index.html` (vanilla HTML/CSS/JS, no build step, no dependencies).

## Running it
Open `index.html` in a browser. Nothing to install.
Inside the site, "TRY A SAMPLE ADVENTURE" loads demo data, then the arcade opens from INSERT COIN.

## Saving
Progress is kept in the `S` object (site data) and `S.arcade` (game data). It saves to `localStorage`.
The original was hosted as a Claude artifact that also had a small database for per-user saves. Running locally, only localStorage is used.

## How the code is organized (search for these names)
- **Site (homeschool hub):** students (`S.heroes`), subjects, quests and EXP. Studying levels up a student, and their level carries into the game as a stat bonus (`lvXp`).
- **Quest resources:** each quest has a Free Resources button. Sites are in `RES_SITES`, chosen per subject by `RES_BY_SUBJ`; `resTopic` picks the search words, `openResources` shows the panel. Parents add their own links (`q.links`) or a search topic (`q.topic`) in the quest form or the Quest Forge.
- **UI wiring:** clicks go through `data-act="name"` → the `ACT` table; inputs go through `data-chg` → `CHG`. Panels open with `setPanel(html, cls, keep)`.
- **Sprites:** drawn in code with the `Pix` pixel painter and `ramp()` color ramps. Hero poses come from `heroPose`/`CPOSE`. Monster painters are the `draw*` functions in `FOE_DRAW`, with frame lists in `FOE_FRAMES`.
- **Battle:** `newRun` → `arcUpdate` / `arcDraw` each frame. Heroes use the AI in `heroAI`, the formation and roles in `TAC_ROLE`, and the if/then tactics in `TACTICS`. Monsters are listed in `FOES`, and the zones in `ZONES` (7 zones; the last repeats forever).
- **Zone maps (v8):** `genMap`, `arcMapOpen`, `arcPickNode`, `arriveNode` and `openNode`. Node types are in `NODE`, and random events in `EVENTS`. The merchant is `MERCH`/`arcMerchant`, and the field armory is `arcFieldArmory`.
- **Gear:** `TIERS` (5 qualities), the 3 slots (weapon/armor/trinket) and the special abilities in `AFFIX`. Also see `makeItem`, `gearStats`, `rollTier`, the Shop (`genShop`) and the Blacksmith (salvage, upgrade, forge). The currency is crowns.
- **Tavern hub:** `paintTavern`/`drawTavern`, with clickable spots in `TAV_SPOTS`. These open the Shrine, Shop, Blacksmith, Armory, Tactics board and the quest board.
- **Classes:** `CLASSES`, which has 15 classes, including Dragoon, Dark Knight and Time Mage (v7).

## Conventions
- Keep it a single file with no external assets. Fonts and audio are generated in code.
- Original art only. No copyrighted characters or logos.
- Test with a quick browser run (Playwright works well): start a run, click through the map, and watch the console for errors.

## History
Full rebuild notes for v1–v7 (with the complete source of each version) are kept in the user's Claude Project "Homeschool Website".
