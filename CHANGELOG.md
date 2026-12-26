# Changelog

## 0.2.9 (2026-12-27)

- Fixed: dark text on buttons, active filters and card badges could show as a black smear. That happened with EllesmereUI's
  font set to an outline and a light accent colour. Dark text now goes without the outline, on the light themes too; light
  text keeps it.

## 0.2.8 (2026-12-26)

- Works with Attune 16001-54: the new dragon frame of dungeon steps no longer floats on our cards.

## 0.2.7 (2026-12-24)

**Merry Christmas, and thank you for using BeautifulAttune!** Have a wonderful holiday season.

- Options: everything is in our own window now, sorted by topic. The section in EllesmereUI's options is gone; accent,
  font and language still follow EllesmereUI.
- Resetting the options reloads the interface reliably.
- New icon.

## 0.2.6 (2026-12-21)

- Works with Attune 16001-52, including its colour-blind mode: progress and dungeon colours follow Attune's setting at once.

## 0.2.5 (2026-12-08)

- Options in EllesmereUI: the page "General" under General is now "Language & integration". Fixed: with another
  pack loaded, that page could show the other pack's options instead of its own.

## 0.2.4 (2026-12-02)

- Works with Attune 16001-46. Dungeon and raid steps, which Attune now tints orange and red, keep their state colour
  instead of falling back to the neutral look, and show Attune's orange or red edge. The new "Follow up" box under
  dungeon chains gets the same frame as the "Inside the dungeon" box.

## 0.2.3 (2026-11-19)

- Works with Attune 16001-43. Search finds the quests of the new dungeons (The Drowned City, Krol'dok Stronghold,
  Alcaz Prison, Blackmaw Hold, The Shaper's Terrace).

## 0.2.2 (2026-11-10)

- Works with Attune 16001-39.
- Search: attunements in a category you switched off in Attune's options (new in 16001-39) are no longer found, as
  they are no longer in Attune's list.
- Search: with Attune's new "Deadmines as DM" option, the short code shown and searched follows it (VC or DM, and
  "Dire Maul" for the two Dire Maul entries).

## 0.2.1 (2026-11-06)

- Tested with Attune 16001-37.
- Attune's new "Will not do" checkbox at the bottom right of the chain has the same flat look, and attunements you set
  aside are greyed in the list.
- Character Progression chains: the cards show the name of each goal, and their counts update while the chain is open.
- Fix: a character without a second name is recognised.

## 0.2.0 (2026-11-05)

- Built from the same source as BeautifulSkins: the Attune skin now lives in the folder `BeautifulAttune_Skin`, which
  BeautifulAttune loads. Both folders belong together. Your settings are kept.
- **Attune: Next**, Attune's second window with the next step of every attunement, has the same flat look.
- Two new buttons in the window header, next to the settings button: one switches the "Attune: Next" window on and off
  (its own close button switches it off for good, this brings it back), one opens Attune's own options.
- Tested with Attune 16001-35.
- **Thirteen themes** (instead of seven) with a theme gallery and a **theme editor** for your own themes, with live
  contrast check and export / import. New installs without EllesmereUI start with the Midnight theme.
- Options pages: General (appearance, language, minimap, EllesmereUI) and Attune (look, search and zoom, parts).
- With BeautifulSkins installed as well, BeautifulAttune steps back (BeautifulSkins contains the same skin).
- The minimap button opens the settings; Attune is in its right-click menu. `/battune minimap` became
  `/beautifulattune minimap`.
- Fix: dragging the list's scroll bar follows the mouse.

## 0.1.0 (beta)

First public version, built for WoW: Forever (Interface 16001) and tested with Attune 16001-34.

- Flat window in the active theme: header with the switch between attunements and results, settings and close; status
  bar, survey menu and resize grip in the same style; window scale 70–130 %.
- List with section headings, icons, level ranges and progress; Attune's icon grid hidden (optional).
- Chain cards with status strips, modern or classic status colours, three line weights, head card with the dungeon
  picture (banner, background or off).
- Zoom bar from 10 to 150 %, fit the whole chain, Ctrl + mouse wheel, remembered between sessions.
- Search with filters for attunements, quests, NPCs, items and zones; IDs and short names; keyboard control; jump to the
  step with a highlight; marks in the open chain.
- Quest detail panel, rewards, quest giver hint and results table in the same style.
- Settings window (Appearance, Search & zoom, Modules, Info) and, with EllesmereUI, the section "Attune Skin" in its
  options window; minimap button and addon compartment entry.
- Seven themes, accent colours, bundled fonts; readable light themes without text shadows.
- English and German.
