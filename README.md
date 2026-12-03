<p align="center">
  <img src="docs/images/hero-banner.jpg" alt="A 90s-anime reaper with a glowing scythe on a Neo-Tokyo rooftop, a character sheet floating beside him" width="100%">
</p>

<h1 align="center">
  <img src="docs/images/app-icon.png" alt="" width="56" align="center">&nbsp;
  BESM Character System
</h1>

<p align="center">
  Character sheets and a searchable rules reference for <b>Big Eyes, Small Mouth 4th Edition</b>, built with Rails 8 and Hotwire.
</p>

<p align="center">
  <img alt="Ruby 3.4" src="https://img.shields.io/badge/Ruby-3.4.2-CC342D?logo=ruby&logoColor=white">
  <img alt="Rails 8" src="https://img.shields.io/badge/Rails-8.0-D30001?logo=rubyonrails&logoColor=white">
  <img alt="Hotwire" src="https://img.shields.io/badge/Hotwire-Turbo%20%2B%20Stimulus-5CD8E5">
  <img alt="Tailwind CSS 4" src="https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white">
</p>

---

## What it does

BESM is a point-buy tabletop RPG. Every character is a pile of Character Points spent on Attributes, refunded by Defects, and modified by gear, and keeping that straight on paper gets messy over a campaign. This app keeps the whole sheet in one place and does the arithmetic:

- Tracks a character's Body, Mind and Soul, derived combat values, attributes, defects and equipment.
- Works out CP spent and CP left, including points earned between sessions.
- Applies stat modifiers from attributes, defects and gear, and shows where each bonus comes from.
- Includes the BESM 4E rules reference (attributes, defects, enhancements and limiters) with search, so you can look up a rule without leaving the sheet.

The example character in the screenshots is **Renji Sato**, a Reincarnated Human Reaper from Neo-Tokyo.

## Screenshots

<p align="center">
  <img src="docs/screenshots/renji-sato-sheet.png" alt="Renji Sato's character sheet: CP summary, identity, core stats, derived values, attributes and defects">
  <br><sub>Renji's sheet: CP budget, core stats, derived values with modifier badges, attributes and defects.</sub>
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/renji-sato-gear.png" alt="Renji Sato's armour, weapons and items"></td>
    <td width="50%"><img src="docs/screenshots/character-list.png" alt="Character Sheets index with stat cards for each character"></td>
  </tr>
  <tr>
    <td><sub>Gear: items and weapons, with enhancements and limiters.</sub></td>
    <td><sub>Character list: the whole party at a glance.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/reference-dashboard.png" alt="BESM Reference dashboard with entry counts"></td>
    <td><img src="docs/screenshots/reference-search.png" alt="Reference search results for Teleport with level effects table"></td>
  </tr>
  <tr>
    <td><sub>Reference dashboard: 195 rules entries across six categories.</sub></td>
    <td><sub>Reference search: an attribute with cost, stat and level effects.</sub></td>
  </tr>
</table>

## Features

**Character sheets**
- Identity (race, occupation, habitat, size), player and GM names.
- Core stats (Body, Mind, Soul) and derived values: Health, Energy, Melee/Ranged ACV and DCV, Armour, Absorb and Damage Multiplier.
- Attributes with level, points and notes; Defects with rank and bonus points.
- Equipment grouped as armour, weapons, companions, items, vehicles and NPCs.
- Each attribute, defect or piece of equipment can carry **adjusters**: modifiers to any stat, with an optional condition such as "when charged". The sheet shows the base value next to the total so you can see what changed it.

**Points and money**
- CP budget = base CP + earned CP. Spent and balance are calculated from attributes, defects and equipment.
- Earned CP and money changes are logged with a reason, so you have a history of rewards and purchases.
- Money is stored as a single amount and shown as gold, silver and copper.

**Game notes**
- Markdown notes with an EasyMDE editor.
- Quick-add notes get a timestamp, which gives you a running session log.

**Rules reference**
- 86 attributes, 34 defects, 5 attribute enhancements, 22 attribute limiters, 35 weapon enhancements and 13 weapon limiters, each with costs and level effects.
- Search across every category from the sidebar.
- Reference entries can be edited in the app to fix wording or add house rules.

**Interface**
- Server-rendered Rails with Turbo and Stimulus: modals for adding and editing, with no page reloads.
- Dark theme built on Tailwind CSS 4 and [Rails UI](https://railsui.com).

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | Ruby on Rails 8.0 (Ruby 3.4.2) |
| Database | SQLite 3, with Solid Cache, Solid Queue and Solid Cable |
| Frontend | Turbo, Stimulus, Tailwind CSS 4, Rails UI |
| JS/CSS build | Bun (`jsbundling-rails`, `cssbundling-rails`), Propshaft |
| Editor | EasyMDE, marked, sanitize-html |
| Deploy | Docker + Kamal, Thruster in front of Puma |

## Getting started

### Prerequisites

- Ruby **3.4.2** (see `.ruby-version`)
- [Bun](https://bun.sh)
- SQLite 3

### Setup

The rules reference data comes from the [`besm-attribute-viewer`](https://github.com/rubymatrix/besm-attribute-viewer) submodule, so clone with submodules:

```bash
git clone --recurse-submodules https://github.com/rubymatrix/besm-character-system.git
cd besm-character-system
```

If you already cloned without them:

```bash
git submodule update --init
```

Install dependencies and set up the database:

```bash
bundle install
bun install
bin/rails db:prepare
```

`db:prepare` creates the SQLite database in `storage/` and runs `db/seeds.rb`. The seeds load every reference entry from the submodule's JSON files and create the example character, Renji Sato.

### Run it

```bash
bin/dev
```

`bin/dev` uses foreman to run `Procfile.dev`: the Rails server, `bun run build --watch` for JavaScript and the Tailwind CLI in watch mode for CSS. Open http://localhost:3000.

### Useful commands

| Command | What it does |
| --- | --- |
| `bin/rails test` | Run the test suite |
| `bin/rubocop` | Lint (rubocop-rails-omakase) |
| `bin/brakeman` | Static security scan |
| `bun run build:css` | Rebuild Tailwind once |
| `bin/rails db:seed` | Re-run seeds. Reference entries are matched by name and updated; Renji is created again each run |

## Deployment

The `Dockerfile` builds a production image, and `config/deploy.yml` deploys it with [Kamal](https://kamal-deploy.org). Production uses SQLite files under `storage/`, so mount that directory as a persistent volume.

```bash
docker build -t besm .
docker run -d -p 80:80 -e RAILS_MASTER_KEY=<value from config/master.key> -v besm_storage:/rails/storage besm
```

The app has no user accounts or authentication. Anyone who can reach it can edit every sheet, so run it privately or put it behind an auth proxy.

## Project layout

```
app/models/            CharacterSheet, CharacterAttribute, CharacterDefect, EquipmentEntry,
                       Adjuster, point and money adjustments, BESM reference models
app/controllers/       Character sheets and their nested resources, BESM reference pages
app/javascript/        Stimulus controllers for the modals and Markdown editor
db/seeds/              Loaders for the reference JSON
besm-attribute-viewer/ Git submodule with the BESM 4E reference data (JSON)
```

## Credits

*Big Eyes, Small Mouth* is a tabletop RPG by Mark C. MacKinnon, published by Dyskami Publishing Company. This is an unofficial fan project, not affiliated with or endorsed by the publisher. See the [official BESM page](https://www.dyskami.ca/besm.html).

Illustrations in `docs/images/` were generated with Google Gemini.
