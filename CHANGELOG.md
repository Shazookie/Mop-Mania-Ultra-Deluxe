# Mop Mania Ultra Deluxe changelog

Changes compared with the original Mop Mania.

## Edition 1
- Title screen and web page now say "Mop Mania Ultra Deluxe".

## Edition 2 — bug fixes and polish
- **Fixed the crash** when typing a direction that isn't on the menu (like `l` in the Cellar or `b` at Home).
- **Wrong keys on the map** now just show the room's menu again, instead of replaying the room's event
  (which reopened Putrid's shop or replayed the Rusty Bucket intro).
- **Putrid Python's shop:** you can always get in. He only throws you out ("get outta here ya broke boy!!!")
  when you try to buy something you can't afford, and he checks before handing it over.
- **Putrid Python's shop:** [3] Play Game shows the "no game yet (DLC)" message instead of kicking you out.
- **Putrid Python's shop:** typing a letter no longer loops forever; it gets the "not even an option" line once.
- **Putrid Python's intro:** after "Do we got ourselves a deal?", the usual `type: [y/n]` flashes for a second
  (the player can't type during it), then "That was rhetorical".
- **Map menu:** the back option reads `[b]: Return to <room>`.
- **Pause menu:** "Go back to beginning" is now "Return Home" and "Go back" is now "Resume Game" (same order).
- **Rusty Bucket drinks:** [4] Exit goes back to the Rusty Bucket menu (the code used to check for 5).
- **Wax-coat** now has the same pause after buying as the other potions.

## Edition 3 — moves, voices, Rusty Bucket
- **Every move does something different now** (see `game/UltraDeluxeMoves.cpp`). The Attack Descriptions
  screen lists each move's damage, accuracy and effect.
  - Broomba: Vacuum Vortex (100%, heals you 25% of damage dealt), Turbo Takedown (80%, 35% daze),
    Debris Dash (90%, ignores half of enemy defense), Dust Buster Blitz (160%, then a turn to recharge)
  - JetWet: Mop'n Drop (110%, enemy defense −10%), Jittery Jetstream (80%, 30% daze),
    Foam Frenzy (50%, enemy attacks 40% likely to miss for 2 turns), Scrubbing Surge (100% + bubbles 3 turns)
  - Byson: Filth Flurry (3 hits × 40%, 80% accurate each), Turbo Tornado (90%, 30% daze),
    Particle Pulse (70%, enemy attack −15%, stacks), Dust Storm Surge (60% + dust storm 4 turns)
  - Effects reset at the start of every battle.
- **Wrong way voices:** typing a direction or key that isn't on the map menu gets a short line from
  Janitorius, then Mom, then something Rusty once told you (they take turns).
- **Rusty Bucket:** the full walk-in description only plays on your first visit. Later visits show
  two quick lines, then the options.

## Edition 4 — Putrid's snake game
- **[3] Play Game in Putrid Python's shop is a real snake game.** Purple snake (`SS` head), dead rats
  (`r~`) to eat, and it speeds up with every rat. Arrow keys or WASD; Q quits. On phones, on-screen
  arrows appear during the game.
- **Rewards:** the first game is free and pays 1 rat per 5 points. After that every game costs 1 rat
  (spent either way). Beating your high score pays 2 rats + 1 for every full 5 points above it.
- Putrid's 7 lines are placeholders like `[PUTRID: taunts you for losing your rat]` until Seamus writes them.
- The high score is kept on the character so it can be saved once saving exists.
- The web page header shows the version ("Version 4"). It comes from the newest "Edition" heading in
  this file, so it updates by itself.

## Edition 5 — Putrid Python's shop entrance
- **The Cellar menu always has `[s]: Enter Putrid Python's Shop`.** Walking back into the Cellar no
  longer opens the shop by itself; the shop opens from `[s]`.
- **Putrid's shop menu:** [1] Potions, [2] Specialty Items, [3] Play Game, **[4] Talk** (new; his lines
  are a placeholder `[PUTRID: talks with you]` until Seamus writes them), [5] Exit.
- **Text size** picker on the web page (Small / Medium / Large), remembered by your browser. Until you
  pick one it uses small on narrow screens and medium elsewhere.

## Edition 6 — character art
- **ASCII art for Broomba, Swifter JetWet and BysonV8** (from `art/mopmania_sprites_v3.txt`):
  - Character select shows each character's **large front** art above its description. On screens too
    narrow for it (phones), the small front art is shown instead so it doesn't wrap.
  - Battles show your character's **small front** art above your stats, and the **small attack** art
    every time you attack.
  - The back views (and the large attack art) are stored for later animation but not shown yet.
- The art lives in `game/CharacterArtData.cpp` as raw string literals (no escaped backslashes, every line
  within 80 columns). `tools/gen_art.py` regenerates it from the art file.

## Edition 7 — title, attack animations and credits
- **Animated title** at launch (`art/mopmania_title_and_credits.txt`): 23 frames at their listed hold
  times; the last 4 loop until you press Enter. **Enter skips the intro at any point.** Then the
  Janitorius "void" story starts as before. (Replaces the old one-line title + "Press any key".)
- **Attack animations** (`art/mopmania_attack_animations.txt`): picking any of the four attacks clears
  the screen and plays your character's small attack animation (about 120 ms a frame, the hit held
  about half a second), then goes back to the usual battle screen, attack text and damage. This
  replaces the still attack art from Edition 6.
- **Battle menu:** your character's small front art now sits to the right of the menu (above it on
  screens too narrow for both), instead of above your stats.
- **Ending + credits:** the 53-frame animated sequence replaces the old end credits screen.
- **80 x 30 screens:** the title and credits are drawn for 80 columns x 30 rows. The web version
  shrinks the text while they play if needed (phones), and the terminal version asks the window to
  grow, or asks you to make it bigger. Phones also shrink the text for the wider attack animations.
- The large attack animations and back views are stored for later but not used yet.
- Animations ignore the web page's Text speed setting, so they play the same on Instant.
- All art is raw string literals (`game/CharacterArtData.cpp`, `game/AnimationData.cpp`, generated by
  `tools/gen_art.py` and `tools/gen_animations.py`); playback is in `game/Animations.cpp`.

## Edition 8 — Seamus's art files
- **Art and animations now come from `game/mopmania_art.h` / `game/mopmania_art.cpp`** (generated by
  Seamus; not edited here). The hand-copied art and playback from Editions 6 and 7 are removed
  (`CharacterArt*`, `Animation*`, `art/`, `tools/gen_*.py`).
- Hooks: `playTitleIntro()` at launch (ends on the title screen and waits for Enter),
  `showSelectArt()` on character select, `showCombatArt()` by the battle menu, `playAttackAnim()` on
  every attack (then the usual battle screen and damage), `playEndingCredits()` in `EndCredits()`.
- **Putrid Python:** `playPutridFirstMeeting()` replaces the first-visit lines from "What is this??"
  through the slitted eyes (the BAH sound and the dead rat are kept), and `playPutridReturnVisit()`
  plays each time you open his shop.
- The title and credits get at least 80 x 30 in both builds (`screenFit`).

## Edition 9 — art fixes
- **Animations play on every Text speed**, including Instant: `playAnim()` in `mopmania_art.cpp` now
  waits with `frameSleep` instead of `MSdelay` (the one local edit to that file; re-apply it after
  regenerating).
- **Title:** Enter skips the intro at any point again, and the last 4 frames loop ("PRESS ENTER TO
  MOP" blinks) until Enter.
- **Battle menu:** your character's art is back beside the menu (above it only on narrow screens), so
  the battle screen fits in short windows again.
- **Phones:** the attack animations and Putrid's two scenes shrink the text to fit instead of wrapping.
- These live in `game/UltraDeluxeArt.cpp` and only use the art from `mopmania_art`.

## Edition 10 — sound is back, select colors
- **Sound:** the team's 27 original sound files were found in the old repo's history (they had been
  committed in 2024, then removed). They're converted to MP3 (24 MB instead of 406 MB of WAV) in
  `dist/sounds/`. The web page plays them (use the Sound button to mute); the terminal version plays
  them too (`afplay` on Mac; `ffplay`/`mpg123` on Linux), or `game/sounds/*.wav` if you have the WAVs.
- Fixed the Linux sound command, which had never worked.
- **Character select:** each character's art is drawn in white so it doesn't blend into the yellow
  descriptions.

## Edition 11 — mailbox art and letters
- **New `mopmania_art` files** with mailbox animations, item pictures and letters (the `playAnim` timing
  edit is re-applied: `frameSleep` instead of `MSdelay`).
- **Every mailbox visit opens with an animation**: a letter (visits 1–3), a rat (4), a mirror (5),
  mucus (6) and an empty mailbox after that.
- **The three letters are drawn as letters:** Janitorius on a gold scroll, Latherus on a notepad, Sir
  Mopsworth on formal paper, with the same words as before.
- **Putrid Python's note** replaces "Sincerely, Putrid Python"; **the Mirror** shows your own character's
  reflection; **the boxes** after the Mucus Maw and Grime Cleaner fights are drawn.
- All existing lines, delays, rewards and battles are unchanged.

## Edition 12 — centered on wide screens
- **Web page:** on wide screens the console is capped at 90 columns and centered, so the game
  no longer hugs the left edge (the widest art is 80 columns). Phones and narrow windows are unchanged.
