LOCK IN
=======
INSTALL (or UPDATE - same thing, your data is safe):
  1. Unzip this folder anywhere (Downloads is fine).
  2. Double-click  install_autostart.bat
     - copies the app to  %LOCALAPPDATA%\LockIn\app   (you can delete the unzipped folder afterwards)
     - your events live in  %APPDATA%\LockIn           (never touched by installs, updates or deletes)
     - opens Lock In at login + puts a "Lock In" shortcut on your Desktop
  Needs Python and Microsoft Edge or Chrome. No pip installs.

AUTO-UPDATES (optional): Settings > "Update address". Point it at the web folder that holds version.txt and lockin.zip.
  With "Install updates automatically" on, Lock In checks every few hours, installs the new version and restarts itself.
  Settings > Check for updates does it on demand. Settings > Backup / Restore a backup copies your data in and out.

Day to day: press N to drop anything in. Close the window any time - reminders keep working in the background and the
window pops back open when a reminder fires or when you wake the laptop.
stop_lockin.bat quits it. remove_autostart.bat stops it opening at login (data is kept).

QUICK-ADD EXAMPLES (top bar, Enter)
  EVERY WEEK TUESDAY S&C Hallam 4.15pm to 5.15pm
  every other week thursday physio 6-7pm      every 3 weeks fri review 5pm
  every mon and wed gym 7pm   daily standup 9am   every weekday commute 8:30
  fri 3pm call X #jobs r30    film ep 22 sat 3pm?   (? = pencil it in, confirm later)
Click a repeating event to delete just that day, that day and all after, or the whole series; pick an emoji + colour there too.

POKEMON IN THE ARENA (v2.0)
- Finishing tasks, focus sessions, clearing your Top 3 and beating bosses can bring a wild Pokemon.
  Click "Catch" (or the Pokemon) to throw a ball - 3 tries before it flees.
- Rare forms: shiny (about 1 in 40) and shadow (about 1 in 60). Legendaries are very rare.
- Open the Dex, tap a Pokemon to make it your partner. It fights beside the knight,
  or switch "Fight as" to Partner to let it lead the battle.
- Sprites load from the PokeAPI sprites repo on GitHub, so they need internet. Pokemon art belongs
  to Nintendo / Game Freak - personal use only.

CLAUDE CONNECTOR (v2.1)
Lets the Claude desktop app read your Lock In plan and add / move / complete things for you.
- Setup: install_autostart.bat does it automatically. Or run connect_claude.bat. Then FULLY quit and reopen Claude.
- Try: "what's on my Lock In this week?", "find me a free 90 minutes on Saturday", "pencil in Lars lectures Sat 10am".
- It only talks to Lock In on THIS computer (127.0.0.1) using a private key stored in %APPDATA%\LockIn\agent.token.
  Nothing is sent to the internet by the connector. Claude only sees what you ask it about in a chat.
- Lock In has to be running. If the window is closed when Claude adds something, Lock In opens it to apply the change.
- Manual setup / Claude Code:  claude mcp add lockin -- python "%LOCALAPPDATA%\LockIn\app\mcp_lockin.py"

NO MORE OVERWRITING (v2.2)
Lock In now notices when your plan was changed from somewhere else (another window, Claude through the connector,
a restored backup) and picks the change up within a few seconds instead of overwriting it. If you edit something at
the same moment, your edit and the other change are merged item by item.

AUTO-SLOT + NOTES (v2.3)
- Inbox > "Auto-slot into my free time": Lock In finds gaps in your week (9am-9pm, 15 min clear of other events,
  max 3 a day), shows you the plan, and pencils the ones you keep. Nothing is final until you confirm.
- Notes (left menu): a scratchpad with autosave. Start a line with [] and press "Turn [] lines into Inbox tasks".

CONTENT + EP STUDIO (v2.4)
- Content view: "New episode" makes "EP. N turning my followers into cards" with a 7-step checklist (follower, cut-out,
  spin+record and render in EP Studio, accept card, post, log after 24h). Ticking "Post it" moves it to Posted.
- "Reels posted this week x/6" counter (also on Today). Set your goal and the next EP number in Settings.
- "Open EP Studio" button: in Settings it defaults to http://127.0.0.1:5055 (EP Studio must be running: double-click its run.bat first).

GYM + VERTFORM (v2.6)
- Today > Momentum card: "Gym this week n/goal", "+ Gym session" (makes a Gym item you can time and remind) and "Open VERTFORM".
- Anything with gym, lift or workout in the title counts when you tick it done (repeating ones count per day).
- Settings: gym sessions per week goal, and your VERTFORM web address.

PHONE + ONLINE SYNC (v2.7)
- Lock In now keeps an online copy of your plan (a private store only your key can open) so your laptop and iPhone share it.
- Settings > "Online sync key": paste the key, Save. "Phone link" gives you the link to open on your iPhone (Safari > Share > Add to Home Screen).
- Edit on either: the other picks it up within a few seconds. If one is offline it keeps your changes and syncs when it's back.
- The phone version has the calendar, Inbox, Content, Jobs, Notes and Focus (no Arena game, no laptop-only buttons).
- Reminders on the phone only pop up while the app is open; use the laptop or your phone's calendar for alerts.

PHONE LAYOUT (v2.8)
- On a phone: bottom tab bar (Today, Calendar, Inbox, Notes, More), a "More" sheet (Content, Jobs, Focus, Settings), a compact Today page (Next up and Your 3 first), bigger tap targets, pop-ups as bottom sheets, toasts above the tab bar.
- Tap the "Synced" label to refresh. Dragging blocks on the timeline is off on touch so scrolling works; tap a block to edit its time.

AUTO-PLACE NEW TASKS (v2.9)
- Add a task with no date (top bar) and Lock In pencils it into the earliest free gap: 9am-9pm, 15 min clear of anything else, max 3 pencilled a day. Today first, then the next 7 days.
- Add "for 30m" or "for 2h" to the title to set how long it takes (default 60 min; jobs 45).
- It's only pencilled in, so move or confirm it. Dated items, #jobs / #content items, repeats and "?" items are left alone.
- Settings: "New task with no date": best time in 7 days / today only / leave in Inbox.

NEW POKEMON FORMS + GRADES (v3.0)
- New forms: 🌟 Super Shiny (gold glow), 🌈 Prismatic (rainbow holo, rarest), ◆ Mega (87 species, real Mega sprites incl. X/Y/Z), 💎 Tera (any of 18 types + Stellar, crystal crown).
- Odds per encounter (doubled for focus sessions and wins): Mega 1/60, Tera 1/55, Super Shiny 1/250, Prismatic 1/800. Harder to catch the rarer they are.
- Every catch gets a GRADE out of 100 (rank S/A/B/C/D). Average is 50; special forms get bonuses and a minimum. Catching a duplicate keeps your best grade.
- Your partner's power scales with grade: grade 10 = x0.86, 50 = x1.10, 100 = x1.40 (on top of the form bonus). Older catches count as grade 40.

THE MAP + ENCOUNTERS (v3.1)
- Your fighter now WALKS through an area (scrolling scenery) and meets mobs, instead of mobs marching down a lane.
- 🗺 Map button in the Arena bar: 3 areas. 🌲 Forest (start): shinies x1.5. ⛰️ Cave (10 tasks + 2 focus sessions): Shadow x2, Megas x1.3, mobs x1.4 tougher. 🌊 Coast (30 tasks + 6 focus sessions): Tera x1.6, shinies x1.2, mobs x1.9 tougher. Tougher areas pay more gold and XP. Players who already had some progress start with the Cave open.
- Each area favours certain Pokémon types (about 65% of encounters), e.g. Rock/Ground/Dark in the Cave, Water/Ice/Electric in the Coast. New mobs: crabs on the Coast.
- Every finished task or focus session now earns a THROW. They queue up (up to 6) instead of being lost, and the next wild Pokémon appears after you catch or lose the last one.
- A wild Pokémon is fought one-on-one: your fighter weakens it (it can't be knocked out). Weakened Pokémon are about 35% easier to catch. Then press Throw ball.
- Next: the Tower (a floor per focus session) and the weekly Raid boss.

THE TOWER (v3.2)
- 🗼 Tower button in the Arena bar. Every finished focus session gives you 1 🔑 key (max 9; you start with 1).
- A key climbs one floor: one fight against a tougher mob each floor, in a dark tower. If you win, the floor is cleared and you earn gold and XP. If you get knocked out, the key is refunded and you stay on your floor, so a bad day never costs you.
- Every 5th floor is a Boss (3x gold, bonus encounter). Every 10th floor is a big Boss that guarantees a strong Pokémon (grade 70+, better odds of rare forms).
- Your best floor syncs between devices.

WEEKLY RAID (v3.3)
- 🐉 Raid button in the Arena bar. One legendary boss per week, with 60 HP. Each finished task hits it for 2, a focus session for 8, a cleared Top 3 for 10.
- Defeat it before Monday for a guaranteed strong Mega (or Tera, if it has no Mega) version of that Pokémon: grade 70+, 70% catch chance per throw. This reward always jumps the throw queue.
- It resets every Monday with a new boss. Progress syncs between devices.

STACKED FORMS + FAIR GRADES FOR OLD CATCHES (v3.4)
- Shadow, Shiny, Mega and Tera now STACK. A Pokémon can be Shadow Mega, Shadow Tera, Shiny Tera, Shiny Shadow Mega and so on (Super Shiny and Prismatic stay on their own). Legendaries too, e.g. Shadow Mega Mewtwo X.
- They're separate rolls, so stacking is rare: about 1 in 1000 per focus encounter for Shadow Mega or Shadow Tera, and about 1 in 10,000 for three effects at once. Each effect also makes it harder to catch.
- Power multiplies, so a Shadow Shiny Mega with a top grade is about x3. Looks stack too (dark aura, Tera crown, Mega ring, sparkles). New 👑 count in the Pokédex header and a purple tint on stacked cards.
- Pokémon you caught before grades existed no longer all sit at grade 40: each got a one-time fair roll (same bell curve and form bonuses as a new catch). From now on grades never change.

BALLS + MOVESETS (v3.5)
- Every Pokémon now has 4 moves from its own types (e.g. Pikachu: Thunder Shock / Thunderbolt / Thunder / Thunder Wave). Your partner casts them automatically with cooldowns; big moves hit harder and recharge slower. Tera Pokémon get a Tera Blast of their Tera type, Megas hit 15% harder. The moves are listed in the Pokédex under your partner.
- Type effectiveness: moves hit harder against mobs and wild Pokémon that are weak to them (the usual 18-type chart), and softer against resistant ones. Mobs have types too: Slime Grass/Poison, Bat Poison/Flying, Skull Ghost/Dark, Crab Water/Rock, Boss Dragon/Dark. Gold damage numbers = super effective.
- Status moves: Sleep 💤 (mob can't act; wild +50% catch), Freeze 🧊 (+40%), Paralyse ⚡ (mob slowed; wild +30%), Burn 🔥 and Poison ☠️ (damage over time; wild +10%).
- Weakened wild Pokémon now give you ~6 seconds before mobs return, so you have time to throw.
- Balls in the 🛒 Upgrades shop: Great ×1.5 (60🪙), Ultra ×2 (160🪙), Master (900🪙, never fails). A new ball picker appears next to the Catch button. New upgrade: 🎯 Catching skill, +4% catch chance per level.
- Raid win: +2 Ultra Balls. Tower boss floors: +1 Great Ball (+1 Ultra every 10th floor).

BALANCE (v3.6)
- Tera form power raised from x1.2 to x1.4 (now equal to Mega).
- Legendary and mythical Pokémon get a +10% power bonus as partner.

ENEMY SCALING (v3.7)
- Mobs and Tower enemies now scale with YOUR power, not only the wave number. Their HP follows your damage per second (partly, so upgrades still help) and their damage follows your max HP.
- Rough result: a mid-game hero (lvl 10) gets stuck around wave 9, a lvl 25 hero with a Mega around wave 19, a lvl 40 hero with a top partner around wave 26. When you get knocked out you drop a wave and keep going, so you settle where it's a fair fight. Upgrades and better partners push that wave higher.
- Tower floors are tougher still. Wave 5+ bosses are about 3.5x a normal mob.
- Tuning knobs in the code: DMUL (enemy damage) and HEX (how fast enemy HP grows with your damage).

LOOT, CANDY AND THE BAG (v3.8)
- Mobs now drop things straight into your 🎒 Bag (button in the Arena bar): 🍬 Candy (about 22% of mobs; bosses always drop 3 and sometimes a 🍭 Big Candy worth 5) and gear (about 7% of mobs; every boss drops one).
- Candy levels up your partner Pokémon, Lv 1 to 50. Each level adds +1.2% power (+59% at Lv 50). Level n costs about n/4 candy. Level 1 to 50 is about 325 candy in total.
- Gear has 4 slots: 🎩 Hat (max HP), 🧤 Gloves (attack), 👢 Boots (attack speed), 🧿 Charm (catch chance and gold). Rarities: Common, Rare (Fine), Epic (Royal), Legendary (Mythic). A full Legendary set is about +50% HP, +40% attack, +30% speed, +10% catch, +15% gold.
- Better gear equips itself automatically (switch off in the Bag). The bag holds 30 pieces; when full, the worst spare is sold for gold. Sell all spares with one button.
- Better areas drop better gear (Coast above Cave above Forest). Tower mobs drop a bit more, Tower bosses on floor 5 and 10 drop Epic and Legendary gear.
- Everything syncs with your save. You start with 5 candy.

POKÉ ITEMS AS DROPS (v3.9)
- Balls are no longer sold in the shop. They drop from mobs and bosses: 🔵 Great (about 5% of mobs, 35% of bosses), 🟡 Ultra (about 1% of mobs, 12% of bosses, 40% of Tower bosses), 🟣 Master (bosses 1.5%, Tower floor 10 bosses 8%, and 1 for beating the weekly Raid). The Cave and Coast drop a bit more.
- 🍓 Razz Berry (+25% catch) and 🍍 Golden Razz Berry (+50%) also drop. They are used automatically on rare, special and legendary throws (switch off in the Bag). A legendary at 30% becomes 39% with a Razz and 48% with a Golden Razz.
- New 5th gear slot: held items from the games: 🍱 Leftovers (HP regen), 🥚 Lucky Egg (+XP), 🪙 Amulet Coin (+gold), 🔭 Scope Lens (+catch), 🔮 Life Orb (+attack). Same rarities as other gear.
- The Bag now shows your balls, berries and all 5 gear slots.

MYTHICALS (v4.0)
- Mythical Pokémon (Mew, Celebi, Jirachi, Deoxys, Phione, Manaphy, Darkrai, Shaymin, Arceus, Victini, Keldeo, Meloetta, Genesect, Diancie, Hoopa, Volcanion, Magearna, Marshadow, Zeraora, Meltan, Melmetal, Zarude, Pecharunt) now get +20% power as your partner. Other legendaries keep +10%.

BOTTLE CAPS (v4.1)
- 🥈 Silver Bottle Cap and 🥇 Gold Bottle Cap reroll your partner's grade. Use them in the Bag.
- Silver: takes the better of two fresh rolls. Gold: best of three rolls with a boost, and always at least +8. Neither can lower a grade.
- Drops: Silver from mobs (rare), bosses and the Tower. Gold from bosses, Tower boss floors (every 10th is best) and every Raid win.
