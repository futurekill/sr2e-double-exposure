# Changelog

## 0.7.1 — 2026-12-19

- Verified on Foundry v14 (14.369): every compendium entry loads there. Both the scenes and the Adventure import were checked. Foundry v13 still works. No content
  changes.

## 0.7.0 — 2026-11-20

### Added
- **The DocWagon courier's Jackrabbit** (Six Feet Under, p.14): a Chrysler-Nissan Jackrabbit in DocWagon livery
  (white, red stripes, roof lettering, light bar) in the Cast compendium and the Adventure, with the book's stats,
  seating, access and the modified rear for the cooled storage box. The Six Feet Under journal points to it.

### Fixed
- **The DocWagon Courier's attributes** follow p.14: Body 4, Quickness 2, Strength 3, Charisma 2, Intelligence 3,
  Willpower 3, Reaction 2, Initiative 2 + 1D6 (they were transposed).
- **The Adventure** now carries the item citations added in 0.6.0 (it was assembled before them).

## 0.6.0 — 2026-11-15

Requires sr2e 0.156.0 (citations).

### Added
- **Citations**: every catalog item (and vehicle) records the page it's printed on (`system.citation`), shown as a badge on its sheet (needs sr2e 0.156.0+). `npm run validate` now fails an entry without one.

## 0.5.5 — 2026-11-04

### Changed
- **Soundboard sound effects remade with ElevenLabs' newer sound model** (`eleven_text_to_sound_v3`; v2 is
  retiring 2027-02-01): 9 of the 12 effects, picked by ear against the old ones, each matched to the old
  clip's loudness so the mix doesn't change. q-sfx-hive, r1-sfx-gunports and r6-sfx-breach keep their old sound. Voiced lines are unchanged.
  The files keep their names, so playlists already in a world play the new sounds without re-importing.

## 0.5.4 — 2026-10-28

### Changed
- **The soundboard plays on the Environment audio channel** (it was Music). Players who turn
  the music down or off still hear the NPC lines and sound effects. Playlists already imported
  into a world keep their old channel: re-import them from the compendium, or set **Environment**
  on each playlist by hand.

## 0.5.3 — 2026-10-16

### Fixed
- **Concealability on two cast weapons** now matches the core Street Gear list (p.254–255):
  the DocWagon courier's Colt America L36 is 6 (was 7) and the FBI sniper's Ranger Arms
  SM-3 can't be concealed (was 2).

## 0.5.2 — 2026-10-16

### Fixed
- **The cast's AK-97s and Ranger Arms SM-3 had the wrong range brackets** (copies of
  core weapons from before sr2e 0.103.2). They now use the Weapon Range Table (SR2E
  p.88): assault rifle 15/40/100/250 m (Aztechnology guard, PEOs, PEO shaman), sniper
  rifle 40/80/200/400 m (FBI sniper). With sr2e 0.104.2 or later, copies already in your world are corrected automatically when it loads (unless you edited the range by hand).

## 0.5.1 — 2026-10-16

### Changed
- **4 soundboard lines are re-performed** with fuller direction (the Aztechnology
  convoy's radio call, the DocWagon courier, Juárez's "you're deniable", Montagu's
  welcome): each opens with a cue and gets more where the delivery turns. The words
  are unchanged.

## 0.5.0 — 2026-10-14

### Fixed
- **Scenes taken from the Scenes compendium would have lost their walls, doors and
  regions.** The pack build stored them inline, which Foundry drops; it now writes them
  as separate records, as Queen Euphoria's does since 0.6.1. Today's placeholder scenes
  have no walls, so nothing was lost yet, but real maps would have been. `npm run
  validate` now fails a scene whose walls, regions or behaviours lack unique ids.
- Pulling edits made in Foundry back out (`npm run extract-packs`) dropped journal page
  content; it now re-nests the pages.

### Added — a soundboard
- **Double Exposure — Soundboard** compendium: six playlists in run order, 61 clips.
  Import one, and each sound plays for everyone when the GM clicks it (Soundboard
  Only, so nothing plays by itself).
- Designed voices for Special Agent Simon Juárez, Jonathan Tung, Ms. Montagu and the
  Hive Queen; the read-alouds use the campaign narrator from Queen Euphoria. Stock
  voices play the bit parts: Aztechnology guards, the DocWagon courier, the PEOs, the
  Butchers, the stranger at breakfast.
- The Hive Queen speaks as many voices at once: each line is layered with three
  pitch-shifted copies of itself.
- Sound effects and looping ambience: McHugh's, the enrollment centre, the camp by
  day, New Dawn's sludge hall and the Hive.
- Lines are performed (ElevenLabs v4 with direction such as [whispers]) and are
  original text, not the book's boxed text. The team's fixer is left to the GM.

## 0.4.0 — 2026-07-28

### Changed
- **The two intro battle maps are now 8200x4700 WebP.** *Digging Their Own
  Graves* (Cyber Shipment — Warehouse & Route) and *Six Feet Under* (Courier
  Intercept), the maps needed to run the opening adventures.

  This also **fixes their scale.** At the estate's 100 px = 1 m convention a
  1792 px map is only **17.9 m across**, while both maps plainly depict 60–90 m
  of ground — a semi-trailer rendered ~3.5 m long, a four-lane road ~2 m wide.
  They are now **82 x 47 m**, which matches what the art shows, and the
  dimensions are whole multiples of the grid so cells land on the map edges.

### Fixed
- **`gen-scenes.mjs` would have reverted a finished map to a placeholder.** It
  hardcoded 1600x1200 and a `.png`, so re-running it silently replaced the
  Warehouse scene's real art — the same pattern that cost the Rigger Black Book
  all 69 vehicle portraits. It now keeps the background and dimensions of any
  scene already pointing at real art, and reports which scenes are still
  placeholders.

### Notes
- **These are enlargements, not re-generations.** The image generator exposes no
  size parameter and cannot produce 8K natively — it lands around 1792x1024,
  exactly what these maps already were, so re-rolling risked two good top-down
  maps for zero resolution gain. Enlarging runs in 2x Lanczos steps with light
  unsharp between, which holds edges together far better than one 4.6x jump, but
  it adds no detail that was not in the source.
- **Five scenes are still placeholders** reading "replace with final art":
  Hope Relief Camp (Compound and Registration), The Hive — Queen's Lair, New
  Dawn Environics — Research Lab, and Seattle Streets — The Meet. Those need
  real maps commissioned or generated, not enlarged.

## 0.3.0 — 2026-07-24

### Added
- **Battle maps for the first two runs.** *Digging Their Own Graves* (the
  Aztechnology cyberware-truck hijack) now uses a night-industrial map with a
  rail level-crossing chokepoint, and a new **Six Feet Under — Courier Intercept**
  scene gives the DocWagon snatch a daytime Seattle-arterial map. Both are
  top-down 1792×1024, generated to match each run. The Adventure bundle imports
  them.


## 0.2.0 — Cast portraits

All 12 Double Exposure cast members now have custom painterly portraits
(square 1024px, rotation-locked) instead of placeholder silhouettes —
9 people and the 3 insect spirits (Worker/Soldier Ant, Hive Queen).

## 0.1.2

- **Cast wear their armor as items** (Armor Jacket, Armored Vest, etc.) instead of
  a flat value, so a GM can swap/modify it on the fly. Requires the system build
  that sums equipped armor items into NPC armor (≥ 0.11.3). Natural armor on the
  insect spirits stays in the flat field.

## 0.1.1

- **Cast NPCs now carry their weapons as items** (were named only in the bio), so
  they can roll attacks: AK-97, Uzi III, Colt America L36, Ranger Arms SM-3, Ares
  Predator, Foresight 500, knife — stats from the core weapons (SR2E p.94),
  applied to the 7 armed cast members. Jonathan Tung stays unarmed.

## 0.1.0

The adventure is playable end-to-end and one-click importable.

### Module
- Scaffolded the `sr2e-double-exposure` module: `module.json` requiring the
  `sr2e` system (≥ 0.9.0), four packs (Adventure + Scenes/Cast/Journals), and
  pack-build tooling (with JournalEntry page-splitting). Generators for actors,
  scenes, journals, and the Adventure bundle.

### Cast (`de-actors`, 12)
- Named NPCs: Jonathan Tung, the Hive Queen (Force-10 boss), Special Agent
  Simon Juárez, and the FBI Sniper.
- Opposition: true-form soldier & worker insect spirits, the Peace-Enforcement
  Officer and PEO Shaman (flesh-form camp security), Aztechnology security guard
  and rigger-driver, a DocWagon courier, and a Butcher ganger.
- All SR2E `npc` actors with skills, armour, initiative, and GM bios,
  transcribed from the page renders. Each wired to a placeholder portrait in
  `assets/portraits/` (swap for final art).

### Journals (`de-journals`, 14)
- **GM Overview** (premise, plot synopsis, how it runs, a Run Index mapping
  every encounter to its scene/cast/handout, and key cast).
- **Encounters 1–8** + **6b. Camp Life — Events** (the Butchers raid, the
  decker keystroke-trap, the snooping stranger): Digging Their Own Graves ·
  Six Feet Under · The Worst Kind of Mail (recruitment + leads/branch hub) ·
  The Big Interview · A Glimmer of Hope (camp infiltration & gate search) ·
  Hope Relief Camp · The Medical Center · Picking Up the Pieces (resolution).
- **New Dawn Environics** — the alternate investigation branch.
- **GM references:** Insect Spirits & the Hive (possession/transformation,
  summoning); Awareness & Detection (Awareness Points, chem-sniffer table).
- **Player Handouts** — an original Project Hope enrollment form and an
  original "found document" in Tung's voice.

### Art
- `docs/art-prompts.md` — Midjourney prompts for every cast portrait and scene
  map, with style/aspect guidance and Foundry drop-in paths.

### Scenes (`de-scenes`, 6)
- Placeholder maps with labeled grid backgrounds for the major locations
  (swap each background for final art).

### Adventure (`double-exposure`)
- One-click Adventure document bundling all of the above for world import.

### Remaining for 0.1.0
- Final portrait and map art (placeholders are wired and ready to swap; see
  `docs/art-prompts.md`).
