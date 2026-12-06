# Dimension Gate for BG2
Gamemacik's Dimension Gate mod for BG2EE &amp; EET saved from Spellhold Studios!

Preserved on GitHub for posterity, and because Spellhold Studios has become inaccessible for weeks or months at a time.

## 1.6.0 (maintenance update, 2026-12-06)

- New component 9230 (recommended): scrolls of all divine spells, from the base game and every mod as far as they can be found, at temples and scroll sellers: spell levels 1-5 in BG1 areas, 1-6 in SoD areas and 1-7 in BG2 areas. The amount follows the scroll stock choice (9003, 9200-9203), or 1 of each without one. It covers every priest spell of levels 1-7 in SPELL.IDS, SFO's extended spell list (m_dw_sxd.lua) and Olvyn's Class Spell Tool list (M_MEEXSP.lua); hidden (HIDESPL.2DA) and kit-only spells are left out. A sellable scroll that already casts or teaches the spell is used, and with the Spell Tool option this mod's own _!SCP100-_!SCP116 are used for its 17 priest spells; otherwise a new cast-only scroll is made (_!DPnnn, _!DEnxx or _!DC + 4 characters). It uses the shared library es_divine (Dimension_Gate/es_divine), the same code as in the Interplan, The Darkest Day, OlvynSpells, Made in Heaven, Spellbook of the First Wizard and Semitic's Expanded Classes; installing it in several mods adds no duplicates.
- The stock choices 9003 and 9200-9203 also sell the mod's 17 divine scrolls (_!SCP100-_!SCP116) when the Spell Tool option (20, 21 or 22) has made their spells priest spells: at the arcane scroll sellers of their level and at the temples (BG1 up to level 5, SoD up to 6, BG2 up to 7). 9210 also places them where priest scrolls of the same level are sold, and 9215 puts them in random scroll rows holding a priest scroll of the same level (lib/dg_divine_scrolls.tpa). Their levels come from the Spell Tool option, because the SPL files say level 1.
- New group 9020-9022: icon styles for the mod's spells (Normal keeps the mod's own icons; Remastered BG and Remastered IWD styles are new art in the style of Pecca's Remastered Spell Icons, HD sizes when Remastered Spell Icons is installed). New 9023: the same remastered icons without the grey background (needs 9021 or 9022). lib/dg_icons.tpa and icons/ are new.
- Fix: Dimension Gate 2 showed Dimension Gate 3's spellbook icon (_!SPGT3C); it now uses _!SPGT2C.
- Fix: the projectile _!GSPK.PRO is renamed _!DGSPK.PRO. Sub-Zero adds a projectile of the same name with a different blast, so whichever mod was installed last changed the other mod's spell.

## 1.5.0 (maintenance update, 2026-11-28)

- New component 9001: the ammunition the Dimension Trader sells (AROW02, BOLT02, DART01) is unlimited.
- New group 9002 / 9205-9208: stock of the potion in the Dimension Trader's shop (Infinite Stock, Mod Default, Mod Default Minimum 1, Small Number, Enter a number).
- New group 9003 / 9200-9203: the five learnable scrolls (_!SCR51-_!SCR55), and with component 20-22 the 24 wizard scrolls it makes learnable (_!SCW100-_!SCW123), at Thalantyr and Sorcerous Sundries (levels 1-5), Belegarm (1-6), Lady Yuth, Sister Garlena, the Arcana Archives and the Underdark drow scroll merchant, with the same five stock choices. The copy of the game's Dimension Door scroll (_!SCR402) is left out.
- New component 9210: those scrolls are also sold where scrolls of the same level and type are sold (BG2:EE test: 21-29 shops per scroll).
- New component 9215: those scrolls go into random treasure rows that hold scrolls of the same level, where a row has room (few rows do).
- The main component sets bit 0x800 of the area type of PR0529 and PR0602 (the parallel-reality maps, left only through the mirror), which marks them as no-teleport for OlvynSpells and Teleport without Error. Also proposed for Teleport without Error's list as BLOCK.
- Components 1, 2 and 9000 now need the main component; 1 and 2 now refuse to install with 20-22 (20-22 already refused 1 and 2).
- es_maint/es_maint.tpa updated to the shared copy of 2026-11-28.
- Readme: vendor spoiler with the placement found in the test installs (full lists in shop_placement_report.txt), areas and teleporting, credits and maintainer, translations.
- Tested: see TESTING.txt.

## 1.4.2 (maintenance update, 2026-11-27)

- Dimension Mark and Dimension Gate no longer work in the Throne of Bhaal (AR6200, where the game plays the "Mana Forge" movie) or in Crucible's Gehenna areas (MOBHA0-MOBHA9, MOBHAA). New file `lib/dg_no_teleport_areas.tpa`, included by the main component:
  - Mark (`_!stMK0`-`_!stMK9`): the AR6200 block is removed from the list of areas where a mark can be set. Crucible's areas were never on it. As in every other area not on the list, casting Mark there clears that rank's mark and shows "This spell cannot be used here."
  - Gate (`_!ptGT0C`-`_!ptGT9C`, the step that chooses between travelling, a jump within the area and "Mark not set yet"): every block now also needs the party to be outside those 12 areas, and a new block shows "This spell cannot be used here." there.
  - AreaCheck on an area that isn't in the game is false, so this works with or without Crucible and in any install order.
  - Install-tested on the EET v15 test copy: the Mark lists lost only AR6200, the Gate steps of all ten ranks have the check, and uninstalling restored the override folder. Not tested in game.
  - Known gap: a save where a mark was already set in AR6200 keeps that mark, so Gate can still travel there. The party can't leave AR6200 by normal means, so I left it.
- The same block now also covers the Black Pits I (OH9310, OH9350, OH9360; on BGEE and EET, including the trip the mod BP in BG adds to BG1), the Black Pits II (OH8000-OH8400, OH9000, OH9100) and the tutorial dungeon (Shadows of Amn's AR0015-AR0018 and EET's Tutorial campaign TU0015-TU0018): 30 areas in all, the same list as More Style for Mages' stones and Teleport without Error. (2026-11-27)
  - All 18 of the new areas were on Mark's list before, so a mark could be set there; they are now removed (each rank's Mark script went from 1017 to 998 blocks on EET).
  - Gate's "already patched" check now looks for every listed area, not only MOBHAA.
  - Known gap, as above: a mark already set in one of these areas in an older save stays, so Gate can still travel there once. Gate can't be cast from inside them.
  - Install-tested on the EET v15 test copy (install and uninstall). Not install-tested on BGEE, where the main component also installs. Not tested in game.
- More places (2026-11-27), from the same shared list and rules (`lib/dg_no_teleport_rules.tpa`, written by `C:/a/2.7/_tools/noteleport/gen.py`):
  - Always: The Longer Road's Abyss (ARHELL) and Elysium (LR6603). The Black Pits II tavern (OH8000) was already on the list.
  - The Forest of Tethyr (AR4000) until the party has been in the Pocket Plane: Mark there needs the new global `NTPocketPlaneSeen`, set by a block this mod adds once to the top of `AR4500.BCS` (`lib/dg_pp_flag.baf`; More Style for Mages and Teleport without Error add the same block only if it is missing).
  - Saradush (AR5000-AR5016) while `MelissanJob` is not 1, that is before the siege that destroys it.
  - The Pocket Plane (AR4500) while a challenge is running (`BeginChallenge1`-`BeginChallenge5` between 1 and 12, 3, 3, 6, 4).
  - Mark keeps these areas on its list, but each of their blocks now also needs the rule not to apply. Gate refuses both from these places and towards a mark in them (it reads the rank's `_!gtAR#`, for example 14500 for AR4500), so "in" is blocked as well.
  - Checked against Throne of Bhaal Revisited: nothing more needed. If Gromnir is talked down it sets `MelissanJob` 2 and Saradush is not sacked, so Saradush stays blocked.
- New component 31, "Shorter Dimension Gate travel": in the travel and short-jump cutscenes (`_!ptGT#*`, `_!ptLT#*`) every SmallWait lasts at most 2 ticks. Every step (spells, fades, moves) stays.
- Install test of the 2026-11-27 changes (private EET copy, with More Style for Mages, Teleport without Error and Sub-Zero): components 0 and 31 installed and removed cleanly. Not played.

## 1.4.1 (maintenance update)

- Documentation only: README.md (a Markdown copy of this readme with real section headings) and CHANGELOG.md (one block per version, the maintenance notes' changes included). No game files changed.

## 1.4 (maintenance update)

- Dimension Gate and Dimension Mark are now menus with the ranks I to X (always in order, left to right); a rank can be cast once it has been learned from its scroll. Old saves: reading a rank scroll again removes the old separate rank button.
- New optional components: SpellFix (merged and corrected, recommended), destination tooltips for Gate and Mark (requires EEex), and Olvyn's Spell Tool, with a choice of spell levels (comparable to vanilla spells, one level lower, or the original levels). Bards, paladins and rangers can learn every spell of their list.
- The Boo quest and the magic mirror now also require Boo to be carried by someone in the party (BG2 Unfinished Business can take Boo away for a while). Using the cure scroll when Boo is not there no longer wastes it, and it cannot be used again after Boo is cured.
- The demon-wheel lever messages showed the TV texts (two strings shared the same number).
- Druid/shaman scroll usability fixed (see above).
- Removed two warnings during installation; installation on EET is much faster (the dialogue and script files were compiled together with the whole override folder).
- Fixed file-name case so the installer also works on macOS and Linux.
- Cooldown feedback of the Dimension spells now shows on EE 2.6 (opcode 206 only displays two engine strings there).
- Full English spelling and grammar pass of the game text and this readme; descriptions spell out percentages ("20% + 5d4% of maximum Hit Points").
- New optional components: ITEM SOURCE / SPELL SOURCE tags (install it after the other components).
- The setup program was replaced with the current WeiDU release (Windows build of 1 March 2026).
- Source tags (es_maint, 2026-11-25): The ITEM SOURCE / SPELL SOURCE component also tagged vanilla items and spells that this mod edits, when those files were only in the game's BIFF archives (WeiDU keeps no backup of such files, and the shared es_maint library took "no backup" to mean "made by this mod"). es_maint/es_maint.tpa now looks each such file up in chitin.key: a file listed there is vanilla and gets no tag. Checked on EET with a test mod (edited BIFF-only CLCK04, SPWI209, UDSVIR04: not tagged; new files: tagged). Vanilla files that the old version could tag, from a scan of this mod's code (it misses copies with computed file names, so the list may be incomplete): items/spells SIMULACR.
- Source tags (es_maint, 2026-11-26): A description that already had an ITEM SOURCE or SPELL SOURCE line after a line break could get the line a second time when the source-tag component was reinstalled: the check in es_maint/es_maint.tpa used a regular expression in which "." does not match a line break. It now looks for the text "ITEM SOURCE: " and "SPELL SOURCE: " anywhere in the description (the same check as Check the Bodies 3.3, tested on EET: no description tagged twice).
- Source tags (es_maint, 2026-11-26): The source tags and the shop options looked only at components 0 to 199 of this mod, so items and spells made by its components numbered 200 or more were not tagged. They now look at components 0 to 9999.
- Tested: installation on BG2EE/EET only; the changes were not play-tested.
- Olvyn's Class Spell Tool (2026-11-26): the tool's placeholder priest spells SPPR149-SPPR749 are now hidden (IS_HIDDEN 1 in HIDESPL.2DA), so priests no longer get unnamed "Nothin'. Not a thing." spells (`_tools/cst_hide_placeholders.py`).
