# Changelog

## 1.2.3

- Fix: some texts of the window could still stay empty at the first opening (this addon refreshes every second while item names load, which used up the font redraws before the window opened). The fonts are now redrawn each time the window opens.

## 1.2.2

- Fix: some texts of the window still stayed empty the first time it opened after launching the game. The window now switches its texts to the game's font for an instant and back to its own font, which makes the game draw them (tested in game).
- Fix: the "Camp objects" and "Reputations" titles of the Camp tab now show.

## 1.2.1

- Fix: the first time you opened the window after logging in, some of its texts could stay empty until a /reload. The window's fonts now load as soon as you log in, and its texts are written again once the fonts are ready.

## 1.2.0

- New **Camp** tab: the camp objects of the profession, whether you know each one, where to learn it and its materials: Faction Banner (trainer, skill 20), Spinning Wheel (blueprint from the Unstable Sentinel, skill 140) and Loom (blueprint from Baroness Anastari, Stratholme, skill 300; its Bottled Screams also drop from her).
- Reputations in the Camp tab: every reputation your recipes ask for, your standing, how much you still need for the highest standing asked, and how to gain it (repeatable turn-ins with the items and how many, quests and zones).
- Recipes sold against a reputation now show how much reputation you still need, or "reached".
- Shorter tab names (Step, Shopping) so the four tabs fit.
- Fix: Pattern: Bloodvine Leggings asks Zandalar Tribe Honored and Pattern: Bloodvine Boots asks Friendly (they said Revered).

## 1.1.2

- Merchant's Favor help updated for the 8 December 2026 hotfixes: the new one-time camp quests "You're Hired!" (3 more crates: 25 Favor, 3000 reputation) and "Special Deliveries" (3 Craftsman's Writs: 30 Favor, 4000 reputation), and Craftsman's Writs, now one-time quests worth 175 / 225 / 300 reputation and up to 1g / 2g 50s / 6g (Journeyman / Expert / Artisan; Expert from level 20, Artisan from level 35).
- Mooncloth Boots (quest "Sacred Cloth", Meilosh) now shows for Alliance players too; it was wrongly listed as Horde only. The 8 December 2026 hotfixes make the quest teach the recipe again; if it is missing, the addon reminds you to speak with Meilosh with more than 240 Tailoring to learn it again.
- Fix: the patterns sold by Meilosh (Timbermaw Hold, Felwood) now show their vendor to Alliance players too; they only showed for the Horde.

## 1.1.1

- French client: the Nightclaw Druids and Barkskin Burrow reputations now show their French names (Druides et druidesses de la Noctegriffe, Terrier des Peau-d’écorce), now that Wowhead has them.
- Pattern: Scarlet Augur's Vestments checked again on 3 December 2026: Wowhead still lists no monster, only a drop in the Scarlet Enclave.

## 1.1.0

- New "To craft and wear yourself" list on the step page: up to 3 pieces to craft for your level, one per slot (cloth armor for Mages, Priests and Warlocks, cloaks for every class), with where to get the pattern.

## 1.0.0

- First version: current Tailoring step from 1 to 300 (Wowhead's WoW Forever guide), shopping list to 300 with the extra bolts to make, all Tailoring recipes of WoW Forever with their materials and where to get each pattern (trainer, vendor and zone, monster with zone and level, quest, container, reputation), trainers of your faction for each rank, Merchant's Favor patterns of the camps, minimap button and settings. English and French.
