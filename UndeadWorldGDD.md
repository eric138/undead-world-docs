# Game Design Document — *Undead World*

**Version:** 0.23
**Genre:** Text-based MMORPG (browser, PVE/PVP hybrid, progression-driven)
**Inspiration:** SimpleMMO
**Tech Stack:** JavaScript — Node.js + Express backend, React frontend
**Status:** Pre-production (M1 COMPLETE — all twelve cells; CI green on both repos; v0.19 setting & world cut + v0.20 crafting redesign & repo verification + v0.21 gear crafting, recipe acquisition & trap/trick check model + v0.22 client UI base view + v0.23 chat drawer, notifications, hostile zone view & requests — M2 build unblocked)

## Repositories & Infrastructure

- **Client (frontend):** https://github.com/eric138/undead-world-client
- **Server (backend/API):** https://github.com/eric138/undead-world-api
- **Supporting docs:** https://github.com/eric138/undead-world-docs *(this file)*
- **Database (Neon Postgres, dev):** https://console.neon.tech/app/org-broad-river-11770585/projects
- **Production domain (owned, unused):** undeadworld.io — **decision locked: this URL IS the game.** A visitor with a valid token lands in the game at `/`; invalid/expired/no token bounces to `/login`. No separate marketing/portal site at launch.
- **Dev environments:** Termux on Android (primary) + Windows desktop — Node 26, ESM everywhere

---

## 1. Vision Statement

A text-driven zombie apocalypse MMORPG where players survive, fight, loot, and level their way through a hostile world — one choice, one event, one battle at a time. Simple to play in short sessions, deep enough to chase for months. Think SimpleMMO, but you're fighting the walking dead instead of swinging swords at goblins.

**Core pillars:**

1. **Low-friction play** — playable one-handed, in a browser tab, in 5-minute bursts.
2. **Text as atmosphere** — rich flavor text, random events, and narrative tension instead of graphics.
3. **Persistent progression** — levels, gear tiers, achievements, leaderboards.
4. **Social survival** — friendships, guilds, trading, cooperative world events.

---

## 2. Core Gameplay Loop

The heartbeat of the game is the **walk** — every activity is a trip along a **path** of event cards. The player experiences the walk as it resolves; the path itself is generated hidden (§3.7):

1. Player starts a trip: **Salvage Trip**, **Hunt-Gather**, **request travel** (request-tile journeys, §8), or **zone travel** (a change-zone world path, §3). Tutorial trips — the two authored beginner paths — are the special case, generated from fully authored card sequences rather than deck draws (§3).
2. Server generates a **hidden card path** — a sequence of event cards drawn from the zone's decks via rarity-weighted selection (§3.5, §3.6). The player never sees which cards are coming.
3. Each step of the walk resolves one card — combat, flavor (text or loot), resource node, player encounter, entrance, etc. (§3.6). Every card costs both **energy** and **thirst** (§3.7).
4. A trip ends at its **destination payoff** — the terminal card that justified the walk (§3.6, terminal family).
5. Trips can be aborted mid-walk (free; distance debt applies on world paths) or ended via extraction item (§3.7). The dual health/energy gate governs what the player can attempt (§3.7).
6. Repeat. Loot → gear up → explore zones for items you need → repeat.

**Secondary loops:**

- **Session loop:** spend energy scavenging → craft/repair → check market → log off.
- **Weekly loop:** guild objectives, world events, leaderboard resets.
- **Long-term loop:** complete achievements, maintain many friendships, become the strongest survivor, or have the strongest guild.

---

## 3. Setting & World

**Premise:** Some time ago, a lab experiment went horribly wrong, creating an uncontrollable virus, causing the dead to walk the earth. State governments and pharma companies all promised solutions but a solution never arrived. Society collapsed, survivors holed up in fortified camps around the nation, while the infected roam everywhere in between. You're one of the "lucky" ones — a survivor in a Wilderness Camp, scraping by one scavenging run at a time.

**Player start — onboarding (v0.19):** new characters spawn into **Wilderness Camp** with a **welcome popup**: the premise recap (above) followed by an amnesia wake-up line — *"You wake up in an unfamiliar place with only scattered memories of what even happened that led you to this camp. Running, screaming, sharp pain, fear, darkness, silence..."* (final wording: creative content, authored later). Being scraped up and short on food/water is **popup flavor only** — normal gauges, no injuries; it exists to motivate the first two actions. **No starter kit:** beginner paths hand items via flavor_loot and resource cards.

Onboarding proceeds as a **sequenced button reveal**, each prior button greying out as its step completes:

1. **Hunt/Gather** (the only action available at spawn) — a **fully authored beginner path** (~4 cards + authored terminal) granting specific hand-picked items.
2. **Salvage Run** (appears after step 1) — same shape: authored ~4 cards + terminal.
3. **Change Zone** (appears after step 2) — the zone-selection popup shows **exactly one protected zone** (possibly randomized); selecting it generates a **normal world path** (§3 travel, below) to that zone.
4. **Arrival** — a tutorial-goodbye popup (sentiment: *"you're one of the lucky ones — a survivor scraping by one scavenging run at a time; go explore and thrive"* — final copy: creative content). Onboarding is done; the game itself is meant to be explored, not tutored.

**Wilderness Camp is a one-way newbie holding zone.** The second a player leaves for their first protected zone, the camp is gone to them — it never appears in any zone list ever again (dev/tester access aside, maybe). The camp is **shared** but must feel empty: **no player-encounter cards draw there**, other newbies are **fully invisible** (no names, no population), and **chat is unavailable** — the chat level gate is a global anti-bot-spam rule for brand-new characters (§7; threshold: `[OPEN — tuning pass]`), and the camp hosts only brand-new characters.

**Beginner paths are authored, not generated:** both tutorial walks are fixed, fully authored card sequences (specific cards in specific order, specific grants) — a walk-engine mode distinct from deck-draw generation (§3.7). The purpose is control: the player is handed exactly what the tutorial intends, through flavor_loot and resource-gathering cards.

*Implementation note:* the `users` table stores `zone` as a string — the name of the zone the player is currently in (start value: `'wilderness camp'`). **Zones carry no tier concept**; a zone is just its biomes/themes and the players doing actions there, so the name is all the column needs. Naming pass pending (§12).

- **Zone unlock (v0.19):** there are no zone gates. After onboarding, **all zones are open to all players** — no level thresholds, no clearance requests; the level-scaling doctrine (§4.2) does the balancing work. **Event zones** are the exception to permanence: time-limited zones (holiday/special) toggled by an **active boolean** — when active they appear in travel lists and their decks draw; when deactivated they vanish, and any player found in an inactive zone is quietly relocated to a **random protected zone** on their next touch (login or next action — nothing fancy, no penalties).
- **Event content model (v0.19):** `event` is a **fifth biome band** on the card rarity object, mechanics identical to the other four. Purpose: limited-time holiday/special events. Event cards are scoped by the same two dials as everything else — **biome band rarity** and the **`zones` restriction array** — so a generic event card (`zones: []`, event band populated) travels to any active event zone, while a card can be locked to specific event zones by name. A dedicated **`content/cards/events/`** deck family holds event content in two files — **`holidays.json`** and **`special.json`** — with a new rarity value, **`very common`** (rarely used; reserved for genuinely ubiquitous things and event cards; enum: `very common / common / uncommon / rare / very rare`). Event cards are **pulled into the world decks when they fit** (band/zone eligibility) — event terminals, entrances, buildings, etc. make as much of the game feel the event as possible. **Dual-use is allowed:** event-band cards may also populate standard bands so some event content appears outside event zones — events should never feel tacked on or isolated to one corner of the game.
- **Travel (v0.19):** there are **no deeper zones** — no difficulty ladder, no tier ordering. Zones are just different biome combos: some zones combine urban bands (salvage-rich, squirrel-hunting), some combine wilds bands (deer and richer hunting), etc. **Choosing a zone is choosing by activity.** Enemy difficulty scales off the player's level, never the zone (§4.2 doctrine). **Changing zones is itself a normal world path**: select a destination → the walk engine generates a standard card path → path completes → the player is moved to the new zone. Deck source: **leaving a hostile zone, the path draws from the current (departure) zone; leaving a protected zone, it draws from the destination zone.** Abort mid zone-travel follows the standard world-path abort rules (§3.7 — keeps loot, stays put, distance debt applies).
- **Zone descriptions (v0.19):** every zone carries a **brief description** shown in the zone-selection window — on mouse-over or built into a friendly table/card-group of zones. The picker also **surfaces each zone's biome bands** so players can choose by activity. **Zones are content files**: `content/zones/` with per-family JSON (`protected.json`, `hostile.json`, `holidays.json`, `special.json`) — JSON is the source of truth, a `zones` DB table (if any) is a generated mirror (§9.4 mirroring question). Zone copy is creative content (LycanEric's).

---

## 3.5 Zones System (v2)

Zones are *places* with personalities, not a difficulty ladder — and there is no ladder at all: no tiers, no depth ordering (v0.19). In v2, each zone is first a **class** — **Protected** or **Hostile** — and second a **theme manifest**: the data record that composes the zone's card decks (§3.6) and gates available actions. Zones are authored as content JSON (`content/zones/`, §3).

### Zone data model

| Attribute | Type | Notes |
|---|---|---|
| `name` | string | e.g. "Wilderness Camp" |
| `class` | enum | **Protected** (safe ground — hubs/camps) or **Hostile** (walk territory — decks active) |
| `type` | enum | dictates available actions (see capability gating) |
| `theme_manifest` | data ref | composes the zone's card decks (§3.6 directory families) and sets the biome rarity band used for draws |
| `biomes` | array | the zone's biome bands (§3.6) — surfaced in the zone picker (choose by activity); event zones may carry the `event` band alongside standard bands |
| `active` | bool | zone toggle; inactive zones vanish from travel lists and don't draw; occupants are relocated to a random Protected zone on next touch (event zones, §3) |
| `description` | string | brief zone blurb shown in the zone-selection window (creative content) |

**Superseded (v0.16):** the v1 four-chance columns (`combat_chance`, `player_chance`, `salvage_chance`, `text_loot_chance`, and the sum ≤ 100 / quiet-step constraint) are retired — deck composition + card rarity replace the percentage-slider model. Exact deck composition per zone lives in its theme manifest (data, not code).

### Resolution model — deck composition + card rarity

Every step of a walk (§3.7) resolves one card from the zone's composed decks: **eligibility** (biome band matches the theme manifest; `zones` restriction permits; the `event` band additionally requires an **active** event zone, v0.19 — inactive event zones draw nothing) filters the deck, then **rarity-weighted selection** picks one card (§3.6). What a zone feels like is *which decks its manifest composes and how rare each card is* — not percentage sliders. Tuning a zone is a data change, zero code.

A calm stretch of a path is an emergent property of deck composition and rarity — there is no designed quiet mechanic or quiet-step value. The only designed non-interactive cards are flavor-only and flavor+item cards (read-and-imagine events, §3.6). Draw weight per rarity value: `[OPEN — tuning pass]`.

**Superseded (v0.16):** the v1 weighted-single-roll model no longer applies. Enemy difficulty no longer rides zone tiers either — combat scales off the **player's level** so every zone stays relevant for every player (doctrine, §4.2).

### Encounter types

- **Combat** — undead, bandits, wild animals, armored undead (combat decks) → §5 battle flow.
- **Player encounter** — real online players in the same zone only. Enablers: wave, trade, message. **Fallback: if no players are present in the zone, the encounter resolves as a flavor (text/loot) card instead.** Excluded from Wilderness Camp — newbies never meet each other; the camp must feel empty even though other newbies may be there (§3, onboarding).
- **Resource** — flavor-framed discoveries (dropped cell phone, salvage sites) with `uses` / `item_pool` payloads granting named items. Salvage grants name concrete **salvage materials** from the fixed material list (§6.3, v0.20) — the four-way typed-salvage abstraction (Mechanical/Electronic/Chemical/Textile) is retired.
- **Flavor (text/loot)** — atmosphere cards that optionally grant small items. Plain flavor/flavor_loot cards never damage or injure the player (v0.21 — that moved to flavor_damage).
- **Trap / Trick (v0.21)** — flavor text + one action button; the player makes an escape check — traps vs. AGI, tricks vs. WIT (check model, §3.6). Failure applies the card's authored consequence (damage / injury / condition).
- **Flavor damage (v0.21)** — flavor text + an authored consequence (damage / injury / condition); no check.
- **Entrance** — doors into interiors (buildings, caves) → §3.8.
- **Terminal** — destination payoff cards ending a walk (§3.7), e.g. bonus salvage on a completed Salvage Trip.

### Capability gating by zone type

`type` controls what actions exist in the zone. Working set (extensible enum):

- **Camp / Hub** — requests, shops, markets, crafting, banking. Safe or near-safe.
- **Wilderness** — scavenge/travel only; no shops or crafting.
- **Urban Ruins** — requests + scavenge; no shops, no crafting.
- **Containment** — shops and markets available; **no requests**. High-risk trade hubs.

**Class-level action rules (v0.19):** **Protected zones offer no world actions** — no hunt/gather, no salvage runs, no request paths; each Protected zone lists its available services instead (requests are picked up at the **Request Board**, v0.23). Regular Hunt-Gather and Salvage trips and request paths happen in **Hostile zones**. **Change Zone is available in both classes** (otherwise a player would be stuck forever). Wilderness Camp is its own case: sequenced onboarding actions only (§3), chat level-gated, no encounters, invisible players, one-way exit.

**Protected-zone services (v0.19):** the **market and the vault are shared across all Protected zones** (deposit here, collect there). Each Protected zone has its **own shops/stores, its own player population, and its own zone chat** — which makes guild chat, whispers, and global chat the only real ways to communicate across zones (§7).

The client renders/hides action buttons based on the zone's type; the server validates capability on every request (server-authoritative, per §9.5). Onboarding sequencing (button greying on the first trips) is an onboarding overlay, not zone-type gating.

### Request travel (tiles)

**"Quest" is retired (v0.23, LycanEric) — replaced by "request" everywhere.** Requests send the player through **X tiles** to a destination. In v2 the tiles are **hidden card paths** generated and resolved by the walk engine (§3.7) — the request declares path length and destination; every step draws from the zone's decks exactly like any other walk. On arrival: enter the destination (entrance card + interior per §3.8) or return to the zone hub for turn-in. Path length per request is request data, tunable for pacing.

**Request flow (v0.23):** requests are taken from the **Check Request Board** action in Protected zones. In a Hostile zone, if the player holds a request for **the zone they are in**, a **Complete Request** action appears there; it generates a path that ends at a terminal tile or an interior (building, cave, etc.), and completing the path rewards the request.

### Data model ripple (new tables/columns)

- `zones` — the v2 record set above (class, type, theme manifest, biomes, active, description), authored as **`content/zones/` JSON** (protected/hostile/holidays/special files — JSON is the source of truth); a `zones` DB table, if built, is a generated mirror loaded at boot / on demand (folds into the §9.4 cards/templates mirroring question). Flavor content now lives inside the card decks (§3.6), not in zone-level pools.
- `users.zone` stays a string name → joins to `zones.name` (or migrate to FK later; naming pass pending).
- Salvage: stored in a `player_salvage` table (one row per type per player) rather than columns on `users` — keeps `users` clean and extends without migrations.
- Request system (M4): requests declare destination + path count; live per-walk progress lives in `walk_states` (§3.7, §9) rather than tile counters on request rows.

---

## 3.6 Card Content Model

**Doctrine:** everything a player meets in the world is an **event card** — a JSON data record in the API repo under `content/cards/` (live tree, repo-verified v0.20: `world/ , buildings/ , caves/ , combat/ , terminal/`; interior templates live under `content/templates/` — `buildings.json` + `caves.json`, currently empty reserved files). Decks ARE the repo's directory tree: `world/` (surface travel), `buildings/` + `caves/` (interiors, §3.8), `combat/` (battle starters), `terminal/` (destination payoffs), and **`events/`** (planned, not yet authored) (limited-time holiday/special content in **`holidays.json`** + **`special.json`** — event cards are **pulled into the other deck families when their band/zone eligibility fits** so event terminals, entrances, buildings, etc. make the whole game feel the event; v0.19, §3). Naming care: the card `event` *field* and the `events/` deck *family* are unrelated — one is the encounter-type field, the other is the time-limited content family. **Deck membership follows the directory** — the folder name is the list type; the per-card `list_type` field mirrors its directory and is informational, not the source of truth.

Player-facing language rule: cards are never called "cards" in the game UI (Appendix A).

### Rarity bands

Every card carries a rarity value per **biome band** — canonical everywhere (they replace the v1 zone-percentage model, §3.5):

| Band | Territory |
|---|---|
| `wilds` | deep wilderness |
| `rural` | countryside |
| `suburban` | town edges |
| `urban` | city cores |
| `event` | active event zones only — limited-time holiday/special content (v0.19, §3) |

Values (v0.19): `very common` / `common` / `uncommon` / `rare` / `very rare`. **`very common` is rarely used** — reserved for genuinely ubiquitous things and event cards. An **empty string means exclusion** — the card cannot appear in that biome at all (observed: commercial entrances carry `"wilds": ""`). **Dual-use is allowed:** a card may populate the `event` band alongside standard bands so some event content appears outside event zones (events must never feel tacked on, §3). Draw weight per rarity value: `[OPEN — tuning pass]`.

### Card anatomy

Common fields:

- `name` — snake_case, unique within its deck file.
- `description` — creative prose; authored by LycanEric (the content pipeline never generates it).
- `event` — one of `combat` / `flavor` / `player_encounter` / `resource` / `entrance` / `trap` / `trick` / `flavor_damage` (last three added v0.21). Terminal cards instead carry `list_type: "terminal"` + an `action`.
- `rarity` — the four biome bands above.
- `zones` — array restricting the card to named zones; `[]` = unrestricted within its biome rarity.
- `button_label` — player-facing action button text (required on interactive cards).

Per-event payloads:

| Event | Payload fields |
|---|---|
| `combat` | `family` (undead / bandits / wild_animals / armored_undead), `armored` (bool), `drops`: array of { `item`, `qty` { `min`, `max` } }. **Naming care (repo-verified v0.20):** combat drops key as `drops`, not `grant` — the two field names coexist in the live schema by design. |
| `flavor` | optional `grant` { `items`: [{ `item`, `qty` }], `caps` { `min`, `max` }, `bonus`: [{ `item`, `qty` }] } |
| `player_encounter` | `button_label` (e.g. "Interact") → Interact modal (§7) |
| `resource` | `uses` { `min`, `max` }, `qty_per_use` { `min`, `max` }, `item_pool` [item names], `base_rewards` { `xp`, `caps` } |
| `entrance` | `interior` { `type`: building/cave, `style` } → §3.8 |
| `trap` (v0.21) | `button_label` (one action button); escape check vs. **AGI**; authored per-card consequence on failure (damage / injury / condition) — payload field shape `[OPEN — spec pass]` |
| `trick` (v0.21) | same as `trap`, escape check vs. **WIT** |
| `flavor_damage` (v0.21) | authored per-card consequence (damage / injury / condition); no check — payload field shape `[OPEN — spec pass]` |
| `terminal` | `action` (e.g. `salvage_trip`), `button_label`, `grant` (same shape as flavor grants, plus a `bonus` items array — the destination-payoff bonus haul, e.g. Salvage Trip bonus salvage, repo-verified v0.20) |

**New card types (v0.21):** `trap`, `trick`, and `flavor_damage` are full event types (not tags) with their own anatomy and deck participation, and run the **standard rarity pipeline** (biome bands, two-stage selection, no-repeat). Their deck files live under `content/cards/world/` (file names: LycanEric's call, not yet authored). Their consequences exist to force med usage (§6.3).

**Normalized (v0.17):** all grant entries — items and bonuses alike — key as `item` (fixed in code; repo wins). The validator enforces the single key.

### Selection — two stages, no repeats

1. **Eligibility** — a card is eligible when its biome rarity band is populated for the zone's manifest band (§3.5) and its `zones` restriction permits the current zone.
2. **Selection** — among eligible cards in the deck, exactly one is drawn, rarity-weighted.
3. **No-repeat** — a card already drawn on the current path is not drawn again on that path.

### Trap & trick checks (v0.21)

Working model — LycanEric: "will work for now, needs more attention and love."

**success% = 10 + 60 × I + G**

- **I** = (stat − starting stat) / (P × level) — the player's lifetime investment fraction in the checked stat (AGI for traps, WIT for tricks). **P** = stat points granted per level (working anchor 1/level, `[OPEN — tuning pass]`; feeds from the stat-points-per-level economy, §4.1). Written against the starting stat so it holds whichever way the starting-stats ruling (1 vs 5, §12) goes.
- **G** = gear rarity bonus as **flat percentage points**, rarity ladder: Crap 0 / Decent 5 / Good 10 / Great 15 / Legendary 20.
- **Bounds 10–90 fall out of the formula** (floor 10 + 0 + 0; ceiling 10 + 60 + 20). Doctrine: **nobody caps on skill alone (max 70) or gear alone (max 30)** — 90 requires both, and both decay independently if neglected (slack on points → level inflates → I shrinks; downgrade gear → a capped investor drops back to 70).
- **Ratio survives gear by construction:** G is flat points and never re-inflates I. Worst case full-Legendary = +20 flat; no tier can gear into the tier above.
- **Example on record:** L20, quarter investor (AGI 5 from a starting 1, 4 of 20 points spent → I = 0.20), kit 3× Decent (+5) + 2× Legendary (+20) → bare 22%, kitted 42%.
- **Gear-term aggregation across pieces** (sum capped at 20 vs. best single piece vs. diminishing): `[OPEN — ruling pending]` (the example saturates at 20 either way).
- **Low-level noise (known wart):** below ~L10 the integer-point ratio spikes (an L1 player spending 1 point has I = 1.0 → 70% barefoot). Mitigation candidate: a denominator floor (spent / max(earned, 10)) `[OPEN — tuning/spec pass]`.

### Canonical cards (all nine live)

| Card | Deck file | Event | Role |
|---|---|---|---|
| `clown_near_slide` | combat/undead.json | combat | undead encounter (armored: false); drops: Bonk Bonk, Water, Fabric Scraps |
| `schitts_away_van` | terminal/destination_salvage.json | terminal | Salvage Trip payoff — bonus salvage + caps grant |
| `abandoned_campsite_newspaper` | world/flavor_text.json | flavor | atmosphere, no grant |
| `cloth_on_branch` | world/flavor_loot.json | flavor | small Fabric Scraps grant |
| `casual_against_tree` | world/player_encounters.json | player_encounter | real-player meet, "Interact" button |
| `dropped_cell_phone` | world/resources_salvage.json | resource | multi-use salvage node (1–5 uses; pool: Electronic Part, Plastic Piece, Wire; base 1 XP / 10 caps) |
| `old_zamora_house` | world/entrance_buildings.json | entrance | residential interior (style: house) |
| `rundown_laundromat` | world/entrance_buildings.json | entrance | commercial interior (style: small business; excluded from wilds) |
| `curl_up_and_dye` | world/entrance_buildings.json | entrance | commercial interior (style: small business; excluded from wilds) |

Empty placeholder files (combat: armored_undead / bandits / wild_animals; all buildings/ room decks; caves: tunnels / chambers / splits; world: entrance_caves, resources_ingredients; content/templates: buildings.json, caves.json) are **reserved deck slots** awaiting authored cards — content backlog, not design gaps. **Item-key migration pending (v0.20; updated v0.21):** live cards still grant legacy display strings ("Fabric Scraps", "Electronic Part", "Wire", "Mechanical Part") — these convert to canonical snake_case item keys against the constants list when the constants file lands. **Wire is dead (v0.21):** retired as a crafting material with no mapping; LycanEric removes Wire grants from live cards himself.

### Content pipeline & validation

- **Creative ownership:** names, descriptions, item names, and button labels are LycanEric's; sessions provide structure, schema, and placeholders only (Hard Rule 2).
- **Formatting:** card JSON nests every object multi-line — one key-value pair per line, including short ranges like `{ "min": 1, "max": 5 }`; top-level arrays stay compact with per-object field lines.
- **Validation rules** (loader / pre-commit): known `event` (incl. `trap` / `trick` / `flavor_damage`, v0.21) or terminal `action`; rarity values restricted to the five-value enum (incl. `very common`, v0.19) or empty string; `qty.min ≤ qty.max` everywhere; `zones` is an array of known zone names; interactive cards require `button_label`; names snake_case + unique per file; grant payload keys consistent — every grant entry keys as `item` (normalized, v0.17); grant/item-pool values are **canonical item keys** (snake_case, validated against the constants file's salvage/ingredient lists, v0.20) — display names live only in the item catalog, never in card JSON.
- Rarity weights, path lengths vs. deck size, and per-zone manifest composition are data-only tuning: `[OPEN — tuning pass]`.

---

## 3.7 Walk Engine

**The walk engine is the pure game-logic module** (§9 — server-authoritative, unit-testable, isolated from Express routes). All trips — Salvage Trip, Hunt-Gather, request travel (§3.5), and interior exploration (§3.8) — resolve through it. The client renders; it never decides outcomes (§9.5).

### Path generation

- A trip declares a **trip type**, a **destination**, and a **path length** (request trips: request data; standard trips: trip-type data). On start, the server generates a **hidden card path** — an ordered sequence of cards drawn from the zone's decks via two-stage rarity-weighted selection with no-repeat (§3.6).
- **Hidden paths:** the player never sees the path ahead. Progress reveals itself one card at a time; the path itself lives server-side.
- **M2 scoping note (v0.17):** until the M3 battle engine exists, path generation excludes the combat decks entirely (§11); combat cards become eligible only once battles can resolve.
- **Authored paths (v0.19):** the two beginner paths are a distinct generation mode — fixed, fully authored card sequences (specific cards in a specific order, with specific grants), bypassing deck-draw selection. The mode exists for tutorial control (§3 onboarding); no other trip type uses it today.
- **Zone-travel paths (v0.19):** changing zones is a standard generated world path (§3), not a special flow. Deck source follows the departure zone's class — **leaving a Hostile zone, the path draws from the current (departure) zone; leaving a Protected zone, it draws from the destination zone.** Abort mid zone-travel follows the standard world-path abort rules (below).
- Path length vs. deck size and per-trip-type lengths: `[OPEN — tuning pass]`.

### Universal actions (v0.18)

Exactly two actions are universally available at every walk step:

- **Continue down path** — advance to the next card (per-step costs apply, below). The button label draws from a phrase pool; pool wording is creative content, authored later (placeholder slot in scaffolds until then).
- **Abort** — cancel the current zone action, at any step, anywhere; a confirmation popup/warning comes first. Free (no energy, no thirst). Consequences below.

Everything else a player does mid-walk goes through the **inventory**: drinking water, eating, and treating injuries all happen by opening the inventory and using items directly — there is no separate use-item button outside combat. A **use-item button exists only in combat** (§5). Using items never causes thirst; touching new cards and using card actions do.

### Per-step costs

- Every card walked costs both **energy** and **thirst**. Amounts per card, per trip type: `[OPEN — tuning pass]`.
- **Thirst↔energy coupling (v0.18 — replaces the v0.16 soft-cap pressure-gauge model):** thirst is a **percentage** that determines how much of maximum energy the player currently has access to — dehydration throttles usable energy. Directional shape (exact mapping curve: `[OPEN — tuning pass]`): ~50% thirst → performing at ~75% of normal energy; ~25% thirst → access to only ~25% of max energy. Quenching uses water items (§6). The v0.16 zero-thirst-floor question is superseded by this model — no separate floor mechanic exists (§12 updated).
- **Dual health/energy gate (v0.18):** moving requires ≥1 health AND enough energy — a walk cannot be started or continued below the gate thresholds (thresholds: `[OPEN — tuning pass]`).
- **Regen interplay (v0.18):** health regen rides the energy-regen clock. While energy sits at its (thirst-limited) soft cap, regeneration that would have landed **just disappears** — the energy would have been regenerated is lost at cap, and no health regen accrues there. Staying hydrated keeps the accessible-energy ceiling high so the regen keeps flowing into health. Energy regen itself stays as-is, live (`users.energy` / `energy_updated_at`, §9.4); exact regen rates: `[OPEN — tuning pass]`.

### Abort, distance debt & extraction (v0.18 — supersedes the v0.16 extraction-cost economics)

- **Abort (world paths):** free, available at any step — in combat it renders as fleeing (§5). A confirmation popup/warning comes first. Aborting cancels the current zone action; the player **stays in the zone** and is free to pick a new one (Salvage Trip, Hunt-Gather, request travel, …). The player **keeps everything** collected so far.
- **Distance debt:** cards touched on the aborted path convert **1:1** into distance debt — the distance already traveled toward the abandoned goal makes the next trip longer. The **next generated path's random length grows by the current debt**; debt keeps accumulating across aborts and clears **only by completing a world path**. Debt-added cards are fresh draws and pay full touch XP (§4.2).
- **Interior abort (buildings/caves):** aborting inside an interior returns the player to that interior's entrance with **no penalty and no distance debt**; re-entering resumes at the last card touched, with **no rewards and no event re-triggers** on resumed cards (§3.8).
- **Extraction:** performed from the inventory by using the **extraction item** — consumed and destroyed on use. The extraction device is **craftable** via Consumables Crafting (§6.3; renamed from First Aid & Rescue v0.21 — its recipe is vendor-bought for caps) — it is a made consumable, not a granted or purchased given (shops `[OPEN — ruling]`). Extraction removes the player from the zone action entirely and relocates them to a **random Protected zone** (§3.5), with **no penalty and no distance debt**. Mid-combat extraction is treated like fleeing for XP: **no combat XP** (§4.2). Abort and extraction are distinct mechanics.
- Abort and extraction both cost zero energy and cause zero thirst.
- Request trips aborted mid-path resume from saved progress rather than restarting the path (see **resume**, below).

### Health floor & injuries (v0.18 — maimed flow retired)

- **No death (doctrine, §5):** reaching **0 HP does not kill the character.** At 0 HP the player simply **cannot move** — moving requires at least 1 health plus the energy to do it (dual gate, above). At 0 HP the player can still heal themselves (items, §6.3) or wait out slow health regeneration (regen interplay, above). There is no special maimed state, no recovery timer, and no penalties beyond the injuries themselves (term retired, Appendix A).
- **Player injuries (v0.18 families):** `bleed`, `arm`, `leg` — arm and leg each in two severities:
  - **Bleeding** — lose health each combat turn while bleeding; outside combat, lose health **per card touched** while still bleeding. Stops when bandaged/healed (§6.3).
  - **Sprained leg** — everything that costs energy costs **25% more**. **Broken leg** — **50% more** instead.
  - **Sprained arm** — **25% strength lost**. **Broken arm** — **50% strength lost**.
  - No player-side armor-damage family exists. More injury types may come later; this is the founding set.
- **Arm/leg stacking (v0.22):** one arm state and one leg state at a time. A player with a sprain **can't get another sprain**; a sprain **can** be upgraded to a break, and the **break replaces the sprain** (never both). While a break is on that limb, **no new sprain** can land on it until the break is healed. Arms and legs follow the same rule.
- **Additional conditions (v0.22 — added, mechanics `[OPEN — spec pass]`):** **Sick** (illness — see the illness concept, §12), **Infection** (a wound infection — named so it doesn't read as the zombie virus; current lean, unconfirmed: lowers STR and TOU, and the lower TOU is what pulls the HP cap down), **Concussion** (details later). **Traps, tricks and flavor_damage cards can all deal health damage, physical injuries, and illness** (§3.6).
- **Enemy injuries:** enemies can suffer `bleed` and `arm` injuries, plus **armor damage** in two stages mirroring sprain/break — **armor damaged** = the enemy's armor only adds **75%** of its defense; **armor broken** = only **50%** (§5).
- **Acquisition:** being hit in combat can trigger an injury (odds: `[OPEN — tuning pass]`); **flavor_damage cards** and failed **trap/trick** checks can injure the player and/or damage health (§3.6, v0.21 — plain flavor/flavor_loot cards no longer do).
- Injuries persist on the character until **treated** via medical crafting (§6.3) or instantly at a **medical facility in a Protected zone** (§3.5).

### Persistence & resume

- Active walks are persisted in a `walk_states` table (§9 — player, path, current step, per-step state), so an interrupted session (refresh, disconnect) resumes mid-walk, not from scratch.
- **Visited-dead rule (span ruled v0.18):** cards/rooms already visited on a walk are dead for that walk — the engine does not redraw them, they pay no XP, and they do not re-trigger events (interior re-entry follows the same rule, §3.8). Across walks it is **fresh every walk**: a new path is a new draw, and cards seen on earlier walks resolve normally. Event/trigger memory is scoped to the current walk; XP scoping is per-path (§4.2).

---

## 3.8 Interiors

Interiors are entered through **entrance cards** (§3.6 payload: `interior { type, style }`). Inside, the walk continues — the same engine (§3.7) runs it; the deck set changes from `world/` to the interior decks.

### Interior templates & pins

- An entrance card **pins** a concrete interior: template (layout structure) + style (residential / commercial, building / cave). The pin binds the run — re-entering the same pinned interior yields the same template, not a fresh roll.
- **Templates** are composed from the repo's interior deck families: `buildings/` (rooms — attics, basements, bathrooms, bedrooms, foyers, garages, kitchens, pantries, utility rooms; residential and commercial variants per file) and `caves/` (tunnels, chambers, splits).
- Residential vs commercial is a **deck composition** difference (different room pools + rarities), expressed via the theme manifest — no code change (§3.5). *(Repo shape v0.20: the `buildings/` deck is a flat directory; style variants are carried by filename — `bathrooms_residential.json` vs `bathrooms_commercial.json`, `basement_rooms_residential.json` vs `basement_unfinished_residential.json` — rather than subdirectories.)*

### Structure: buildings linear, caves branching

- **Buildings are linear** — rooms advance in sequence (front → deep), one card per room, terminal payoff at the end.
- **Caves branch** — `splits` cards fork the path; the player chooses a branch, unchosen branches are lost for that run. Branch counts / depth budgets per template: `[OPEN — tuning pass]`.

### Unified resume / visited-dead rules

- Interiors share the walk engine's persistence (§3.7): an interrupted interior run **resumes** at the current room; `walk_states` holds the pinned template and step.
- **Visited-dead applies inside:** rooms/cards already visited in this run don't redraw, don't re-pay XP, and don't re-trigger events. Interior run + surrounding walk count as one continuous walk for resume purposes.
- **Interior abort (v0.18):** aborting inside a building or cave returns the player to that interior's entrance with no penalty and no distance debt (§3.7); re-entering resumes at the last card touched, with no rewards and no event re-triggers on resumed cards.

---

## 4. Character & Progression

### 4.1 Core stats

- **Strength (STR)** — melee damage, carry capacity
- **Agility (AGI)** — evasion, flee success, initiative; trap escape checks (§3.6, v0.21); makes the player harder for enemies to hit and lets them hit moving targets more easily (§5, v0.21)
- **Toughness (TOU)** — max HP, damage reduction
- **Wits (WIT)** — crit chance, loot quality, crafting speed; trick escape checks (§3.6, v0.21)

Players gain **stat points** on level-up and allocate freely (build variety: tank, glass-cannon, scrapper, etc.).

*Implementation note:* every combat stat in the live schema carries a paired `*_bonus` column (e.g. `strength` + `strength_bonus`, `armor_value` + `armor_value_bonus`, `attack_power` + `attack_power_bonus`) — base value from allocation, bonus value from gear/buffs. Combat math (§5) will use base + bonus as the effective value.

### 4.2 Levels & XP

**XP award model (ruled v0.18):** players earn XP for nearly everything **except social actions** — social actions award friend points instead (§7).

- **Awards XP:** first touch of each card (bad outcomes included); each combat fought — win or lose, regardless of injuries; completing a path, cave, building, or terminal card (the completion bonus **stacks** with the terminal card's touch XP); crafting gear, consumables, or food (§6.3); request turn-in; item breakdown; healing an injury or yourself — including a use-item in combat that heals (the healing pays even though the use-item action itself doesn't).
- **No XP:** card actions — use item, abort, enter cave/building, continue path; eating and drinking; social actions; fleeing/aborting combat; extracting mid-combat (bail-outs pay no combat XP).
- **Per-path scoping:** within one path — including branch-backs, entrances, and parent/child paths — only the **first touch** of a card pays XP (and triggers its event, §3.7 visited-dead). The same card drawn on a later path pays again. Cards added to a path by distance debt are fresh draws and pay full touch XP (§3.7).
- XP amounts and level-curve interaction: `[OPEN — tuning pass]`.
- Level curve tuned like SimpleMMO: fast early levels, steep tail.
- **Level-scaling doctrine (v0.16):** enemies and rewards scale to the *player's level* — **every zone stays relevant for every player**, nothing is ever "outgrown." **Soft caps are removed** (supersedes this v1 line). Scaling formulas for enemy stats (§5) and reward values: `[OPEN — tuning pass]`.
- Live schema includes `xp_to_level` (current threshold) alongside `xp` — leveling logic updates both on level-up.

### 4.3 Prestige / Rebirth (stretch)

- At max level, "restart" at level 1 keeping a permanent perk token.
- Longer-term retention mechanic — decide scope in Phase 2.

### 4.4 Achievements

- Kill milestones, loot rarity collections, zone clears, social actions (trades, guild contributions). Grant cosmetic titles first; keep power rewards minimal to avoid pay-to-win feel.

---

## 5. Combat System (Turn-Based, Text-Driven)

**v2 (v0.16)** — turn-based, text-driven, with a deterministic damage core:

1. **Encounter:** combat cards start battles (§3.6 combat decks). Enemy stats come from per-family stat templates.
2. **Damage model:** damage = **attacker output − defender DEF: deterministic subtraction, no damage dice.** Variance enters through a **miss chance** (each strike lands or whiffs). Damage formula constants and miss-chance curve vs. AGI: `[OPEN — tuning pass]`. **AGI ruling (v0.21):** a player's AGI makes them harder for enemies to hit (enemy miss chance rises slightly with the defending player's AGI) and makes it easier for them to hit moving targets — agility works both ways but **only the player's AGI is used, never the enemy's**. Weapon **attack power** adds to damage dealt along with strength (§6.3).
3. **Player actions (v2):**
   - **Attack** — default strike; resolves via the miss chance.
   - **Power attack** — heavier hit with a cost/penalty (successor to the v1 heavy attack; exact cost `[OPEN — tuning pass]`).
   - **Heal via equipped items** — in-combat healing draws on items carried on the character, consumed on use (not an abstracted heal-menu).
   - **Abort** — bail out mid-combat via the abort/extraction mechanic (§3.7); rendered as fleeing in the combat UI.
4. **Injuries (v0.18 families, §3.7):** being hit in combat can trigger an injury. Players suffer `bleed`, `arm` (sprain −25% STR / break −50%), `leg` (sprain +25% energy costs / break +50%). Enemies suffer `bleed`, `arm`, and **armor damage** (damaged = armor adds only 75% of its defense; broken = only 50%). Acquisition also extends beyond combat: flavor_damage cards and failed trap/trick checks can injure the player or damage health (§3.6, v0.21). Injuries persist until medically treated (§6.3). Infliction odds: `[OPEN — tuning pass]`.
5. **No death (v0.18):** hitting 0 HP triggers no special state — the player simply **cannot move** below 1 health (0-HP health floor, §3.7) and heals via items or slow health regeneration. No respawn timers, no XP penalties. (Supersedes the v1 death penalty and the v0.16 maimed flow.)
6. **Enemy families = the combat decks (§3.6):** `undead`, `bandits`, `wild_animals`, `armored_undead` (the `armored`-flag family). Per-family stat templates are the content backbone: `[OPEN — stat-block authoring]`.
   **Superseded (v0.16):** the v1 specials (*Spitter* ranged, *Brute* tank, *Runner* speed, *Alpha* group-buffs) are retired as hardcoded enemy types — special abilities return only as authored family data once stat blocks exist.
7. **Retired v1 actions (v0.17 ruling):** **block/parry are DEAD** — removed from the combat action set entirely. **Flee is not a separate action** — aborting mid-combat is the flee; the abort/extraction mechanic (§3.7) applies, rendered as fleeing in the combat UI (exact button label is creative content). The combat v2 action set is exactly: attack, power attack, use item, abort.

---

## 6. Items, Gear & Economy

### 6.1 Item categories

- **Weapons:** tiers 1–6 (zip ties and pipes → machetes → tactical rifles). Rarity (v0.21): **Crap / Decent / Good / Great / Legendary** — one ladder for all gear, crafted and dropped alike (replaces Common / Uncommon / Rare / Epic / Legendary).
- **Armor:** slots — head, chest, hands (gloves), legs, boots, trinket — each slot matched by a gear-crafting recipe (§6.3, v0.20; renamed v0.21).
- **Consumables:** food/water (water is the thirst-quench supply, §3.7), medkits, grenades, ammo. **Cooking ingredients (v0.20, fixed list, extensible):** Egg, Fish, Meat, Milk, Cheese, Grain, Sugar, Spice, Water (singular display names, v0.21) — cooking's own input economy; ingredients and salvage materials never cross over between the two crafting economies.
- **Materials/junk:** crafting inputs. **Salvage materials (v0.20, fixed list, extensible):** Wood Chunk, Plastic Piece, Scrap Metal, Fabric Strip, Adhesive, Mechanical Part, Electrical Part, Medicine (v0.21: singular display names; Medical Supplies → Medicine; Wire retired). Keys: `wood_chunk`, `plastic_piece`, `scrap_metal`, `fabric_strip`, `adhesive`, `mechanical_part`, `electrical_part`, `medicine`. Junk doubles as vendor trash.
- **Cosmetics/titles:** no stat impact (potential monetization later — ethical F2P model).

### 6.2 Inventory

- **Capacity (v0.16):** on-person inventory ~**2k**; **vault** ~**20k**, accessible in **all Protected-class zones** (§3.5). Capacity measure (weight/slots/units) to pin in the tuning pass: `[OPEN — tuning pass]`.
- **Stacking:** identical items stack; stack caps and unique-item behavior: `[OPEN — tuning pass]`.
- Equip, scrap, sell, or trade.

### 6.3 Crafting & cooking (v0.20 redesign; v0.21 rulings)

**Three crafting types (renamed v0.21)** — **Gear Crafting** (was General), **Consumables Crafting** (was First Aid & Rescue — it covers first-aid items since they are consumables), and **Cooking**. Gear and Consumables share one item pool: both consume the eight salvage materials (§6.1); Cooking consumes ingredients only — the two economies never cross. Simplification ruling (v0.20): the four-way typed-salvage abstraction (Mechanical/Electronic/Chemical/Textile, v0.8) is **retired**; recipes consume concrete salvage materials in specific quantities. The v0.16 "water crafting" recipe family is retired with it — water is a cooking ingredient (§6.1), not a crafted product line.

**Recipes are content files:** all crafting recipes live as JSON in the API repo (`content/recipes/`) so they can be edited and added without code changes — same doctrine as cards and zones (§3.6, §3). Recipe scaffolds carry structure and quantities; item names/descriptions remain LycanEric's creative content.

**No recipe gates (v0.21):** any player can craft any recipe they possess.

**Display rule (v0.21):** no plural machinery anywhere — quantities render as "4 x Electrical Part"; display names are singular.

#### Gear Crafting (v0.21 walkthrough)

- **Recipes:** one per gear slot — **Helmet, Gloves, Chest, Pants, Boots, Trinket, Weapon** (v0.20's "Armor" slot is Chest). **Every player knows all gear recipes from the start.**
- **A recipe defines a slot and its material cost**, not a product. Material cost is fixed per recipe — the same price whatever tier rolls (the gamble) — and differs by slot (e.g. gloves and boots cost less salvage than the others; quantities `[OPEN — tuning pass]`).
- **Gear templates:** gear items are authored JSON templates (names/descriptions = LycanEric's creative content). A craft picks a **random template for the recipe's slot** `[pool OPEN — content]`.
- **Roll order at craft time (server-side, saved to the DB on the item):**
  1. **Rarity** — rolled on the drift table (below), keyed to **Gear Crafting Level**.
  2. **Item level, relative to player level** — Good ≈ the player's level ± a range; Decent slightly below; Crap far below; Great slightly above; Legendary far above (example: an L20 player rolling Crap gets ~an L5 item; Legendary ~L50). Ranges/modifiers `[OPEN — tuning pass]`.
  3. **Stat boost** — one of the four stats (STR/AGI/TOU/WIT) is picked at random and gets the rarity-ladder bonus: **Crap 0% / Decent 5% / Good 10% / Great 15% / Legendary 20%, calculated off the base stat score** (for combat/power purposes). *(For checks, the same ladder applies as flat points instead — §3.6, the anti-exploit design.)*
  4. **Armor value** (armor slots) — random within a rarity-based range `[ranges OPEN — tuning pass]`. **Weapons roll attack power instead** — attack power adds to damage dealt along with strength (§5) `[ranges OPEN — tuning pass]`.
- **Crafted items can be** sold on the player market (§6.4), listed in **personal shops** (from the player's inventory — new system, parked `[OPEN — spec pass]`), or **scrapped** for a partial material refund (~20%, `[OPEN — tuning pass]`).

#### Consumables Crafting

- Recipes produce a **specific, fixed item** every craft — no tiers, no rarity rolls, **no skill level** (v0.21). Effects per v0.18 rulings: splint cures sprains, cast cures breaks, bandage cures bleeding, health kit heals a % of health (rate `[OPEN — tuning pass]`). The §3.7 **Extraction Device** is a consumables recipe.
- **Recipe acquisition (v0.21):** every player knows **Bandage, Splint, and Cast** from the start. **Every other consumables recipe** (e.g. Health Kit, Extraction Device) is **bought from a vendor for caps** `[vendor spec + prices OPEN]`.
- Example quantities (v0.20): Bandage = Fabric Strip ×1 + Adhesive ×1 + Medicine ×2 (quantities `[OPEN — tuning pass]`).
- Trap, trick, and flavor_damage consequences (§3.6) exist partly to force med usage.

#### Cooking

- Consumes cooking ingredients only (§6.1). Cooked food **restores energy** when eaten, and some dishes grant **timed stat bonuses** (durations/magnitudes `[OPEN — tuning pass]`).
- **Recipe acquisition (v0.21):** every player starts with **one** cooking recipe (example: "blackened meat and 'potatos'"). All other cooking recipes are **find or share only** — found on world flavor_loot cards and in certain building rooms, or shared by another player (below). Many recipes exist by design; distribution is slow on purpose.
- **What rarity does for cooked food** (does the drift table drive buff strength? an item-level analog? does Cooking rarity mean anything?) `[OPEN — cooking walkthrough owed next]`.

#### Skill levels & the rarity drift table (v0.21 — supersedes v0.20's "Legendary from 0% up to a hard cap")

**Gear Crafting Level** and **Cooking Level** are tracked separately from player level and advance much slower, rising with use. **Level cap = 500** — deliberately a lifetime grind ("a craft takes a lifetime to master"). Consumables Crafting has no level. A **Guild Level** track arrives with crews (§7) `[rules OPEN — social pass]`.

Tier chances by level L (0–500) — two paired linear drift channels, Good constant between, sum always 100:

| Tier | L0 | Per level | L500 |
|---|---|---|---|
| Crap | 38% | −0.07 | 3% |
| Decent | 25% | −0.04 | 5% |
| Good | 23% | 0 | 23% |
| Great | 14% | +0.04 | 34% |
| Legendary | 0% | +0.07 | 35% |

Crap funds Legendary; Decent funds Great. The cap is **strictly ascending** by requirement (Decent ends at 5 because 4 would tie Great and Legendary at 35). Crap never reaches 0 (floors at 3). Applies to Gear Crafting and Cooking; Consumables are fixed products and never roll.

#### Recipe sharing (v0.21 — supersedes v0.20's discovery-sharing rules)

- **Cooking recipes only.** Showing a recipe from your book gives the other player **one random cooking recipe you know that they don't**.
- **Once daily, per pair, per direction** — I can share to each friend once a day, and each friend can share to me once a day.
- **Relationship tier strictly above Acquaintance** required (Unknown/Acquaintance cannot share, §7).
- **Proximity:** both players must be in the **same zone** (any zone) — Protected zones have a player list to interact from; player encounters happen only within the same zone anyway.
- **The sharer earns the friendship point** (§7). **Fizzle rule:** if the sharer knows no cooking recipe the recipient lacks, the share fizzles — but the daily slot is still consumed and the point still stands (generosity rewarded regardless). This makes daily shares a steady (tame) point tick — flag for the friend-points spec pass.
- Storage/tracking `[OPEN — spec pass]`.

**Constants doctrine (v0.20; v0.21):** the API and client each maintain a **constants file** — canonical item keys for salvage materials and cooking ingredients, plus every other magic-string vocabulary (tiers, categories, slots). **Constants hold key + display name only** — no plural field (v0.21). Content JSON references keys; the loader/validator checks them against the constants list. *(JSON cannot import JS constants — validation, not interpolation, is the anti-drift mechanism.)*

- Gear durability decays with use; repair costs currency (materials sink).
- Crafting awards XP (§4.2); further recipe sets `[OPEN — content + tuning pass]`.

### 6.4 Economy

- **Currencies:** Caps (main), maybe a premium token deferred to Phase 3.
- **Player market:** listing/auction house with tax (currency sink). Goods are **collected at the market** — in-person pickup in a market-capable zone, no remote delivery (v0.16). Scope details land with the M5 market spec.
- **Sinks:** repairs, crafting fees, market tax, consumables.
- Anti-RMT basics: trade logging, listing caps at launch.

---

## 7. Social Systems

- **Guilds/Factions ("Crews"):** shared chat, crew bank, crew perks, territory-free at launch (avoid feature bloat).
- **Chat channels:** global, trade, crew. **Chat is level-gated for brand-new characters** (v0.19 — anti-bot-spam: fresh accounts cannot chat; threshold: `[OPEN — tuning pass]`; notably this covers Wilderness Camp, where every character is brand-new, §3). **Zone chat is per-zone** — each Protected zone has its own channel, population, and shops, so guild chat, whispers, and global chat are the only real cross-zone communication (§3.5). Moderate with profanity filter + report tools.
  - **Status: GLOBAL CHAT IS LIVE** (v0.14) — JWT-bound sockets end-to-end (§9.5), history + live messages, player flagging, per-player blocks, admin bans with live kicks. **Zone chat and whispers are designed but deferred:** the drawer renders Global / Zone / Whispers tabs (Zone + Whispers disabled placeholders); `zone_chat_messages` table already exists in the schema; a `whisper`-family table arrives with the whisper feature. Trade/crew channels come with their owning systems (markets, crews).
  - **Moderation model** (three distinct mechanisms, all live at M1 scale):
    - **Flag** — any player can flag any message (`POST /chat/messages/:id/flag`); flags accumulate in `chat_messages.flagged` for admin review. No unflag route yet — admin tooling is M7 scope. Flags are also exempt from chat retention purges (evidence survives the 90-day window).
    - **Block** — personal mute; per-player, unilateral, no permission needed (`user_blocks` table, reason optional, doubles as an admin investigation signal: "who's getting blocked and why"). Client-side enforcement: block list fetched into `blocksSlice`, blocked users' messages filtered from the drawer. Server-side enforcement becomes mandatory when whispers arrive (silent-failure semantics for the blocked sender).
    - **Ban** — account-level access removal, admin-only (`POST /admin/bans`, `requireAdmin` via `ADMIN_UUIDS` env var). Enforcement is three-layered: ban check in `requireAuth` (403 on every authenticated REST call), ban check in the socket handshake middleware, and an immediate live kick of all the banned user's connected sockets via the connection registry. The client socket singleton detects server-initiated disconnects (`io server disconnect`), clears the token, and dumps the user at `/login`. Banned users cannot post anywhere; JWT statelessness means "deactivation" is simulated by query checks rather than token revocation (revisit `token_version`-style revocation only if non-ban logout-everywhere semantics are ever needed).
- **Player encounters (zone-based, v2):** see §3.5 — real online players in the same zone, surfaced through encounter cards (e.g. `casual_against_tree`, §3.6). Encountering a player opens the **Interact modal** (v0.16) offering **proximity actions**: wave, trade, message (the v1 enablers) plus the friend-economy interactions below. **Proximity rule (v0.21):** waving and recipe sharing (§6.3) require both players in the **same zone** (Protected zones offer a player list to interact from); whispers work anywhere in the world. Fallback when the zone is empty: flavor text/loot, unchanged. *(Still supersedes "virtual survivor" ideas — the world's player density is whatever it is, honestly.)*
- **Friend-point economy (restated v0.17; all numbers `[OPEN — tuning pass]`):** social interactions between two players accrue **friend points** on a friendship scale. **Tiers (v0.22, LycanEric — supersedes "unknown … bestie faces"):** **Strangers → Acquaintances → Friends → Besties → BFFs Forever** (plural names: a tier describes both parties' level with each other). Governing mechanics: **caps** (accrual is capped); **decay floor** — once a friendship passes **Acquaintances**, decay can never sink it below Acquaintances (once you know someone, you can't unknow them; the floor is whatever value Acquaintances maps to); **two-ledger average** — each direction of the relationship is its own ledger, the relationship score is the average of the two, and both players must participate to keep the friendship strong; **dividends** — passive reward sharing: while both players are online, a share of any XP or caps earned by one is awarded to the other at no cost to the earner, scaled by the relationship's average score (first tier ~5% — rates `[OPEN — tuning pass]`).
- **Chat drawer & channels (v0.23, client — LycanEric rulings):**
  - The chat drawer goes **full screen on phone**. Tabs across the top: **Global, Zone, Guild, Whisper**. Global, Zone and Guild share one layout; a tab shows an **unread dot** when that channel gets new messages while you're on another tab.
  - Each message shows the sender's **portrait with the friendship-tier ring**, the guild badge where it applies (not in Guild chat, where everyone is a guildmate), and a **green online dot to the right of the sender's name** (no dot when offline; not shown on whisper messages — the pinned whisper card carries it).
  - **Tapping a sender's name or avatar opens the options menu** (replaces the per-message "…" button); compact menu, 34px rows. **Flag** in that menu flags **that specific message** — the one whose name/avatar was tapped.
  - **Block** opens a pop-up asking for the reason as **free text** (the existing optional reason field).
  - **Display windows:** **Global** — a rolling 24 hours. **Zone** — only messages since you entered the zone; it clears only when you **travel out** of the zone (disconnects / dropped service never clear it — "I don't want players punished for disconnects or dropped service"). **Guild** — one week. **Whispers** — one week. Every channel (and each whisper conversation) shows the **newest 100** messages.
  - **Whisper tab:** a scrollable list of players you've whispered or been whispered by. Each card: avatar with friendship ring (and guild badge), **name**, green online dot (online only), **level**, **current zone name**, and a **blue unread dot** at the avatar's top-right when they've sent unread whispers. Tapping a card moves it to the top under the chat tabs with a close control on the right; the whispers between the two players fill in below.
  - **Timestamps:** the server stamps every message in **UTC**; the client shows it in each player's **local time zone**. Same day: time only. Not the same day: the weekday abbreviation (Mon, Tue, Wed, Thu, Fri, Sat, Sun) before the time, e.g. "Tue 9:12".
  - **Retention (v0.23 — supersedes the 90-day window, §9.4b):** the server keeps every message **one week**; a cleanup job runs **daily** and deletes unflagged messages older than 7 days. **Flagged messages are kept until admins deal with them.**
- **Notifications (v0.23, client):** the bell opens the **Notifications** view (name set). Header row: **Swipe to clear** hint on the left, **Clear All** on the right. **Swiping a notification deletes it** from the stored list (not a read/unread toggle); Clear All deletes all. **No unread dot:** new notifications have a **highlighted row**; once the player closes the view, or leaves it by tapping a notification into another view, they switch to the unhighlighted (viewed) color and stay listed until cleared. The server keeps the **last 100** notifications and dismisses anything older. The list scrolls. Icons: notifications tied to a player (friendship, social interactions — including getting sick from someone) show **that player's avatar with friendship ring**; market notifications get a **market-themed icon**; condition notifications use **that condition's chip icon and color** from the status bar.
- **Social view (v0.22, client):** tabs **Near Me, Friends, Guild, Social Score**. Players in the same zone are surfaced on the Explore view's Survivors Nearby strip, ordered by social score (§9.2b).
- **Social points → cosmetic uses only:** accumulated social standing spends on **cosmetics** (titles, flair, social-status display — never power; aligns with §10 monetization ethics).
- **Reactions (concept, undeveloped):** lightweight non-verbal reactions to players/messages. Parked at concept stage; spec arrives with the v0.17 social pass.
- **PvP Arena:** opt-in 1v1 ladder with seasons and rankings; no loot-drop PvP at launch (toxicity control).
- **Leaderboards:** XP, kills, arena rating, rarest loot.
- **World events (Phase 3):** server-wide horde invasions — collective kill-goal events with reward tiers. Strong retention driver; ship after core is stable.

---

## 8. Requests & Narrative Content

- **Tutorial chain** (~10 guided steps).
- **Repeatable missions:** bounty board (kill N of X, collect N of Y) — cheap content with high reuse.
- **Tile-travel requests:** per §3.5 — travel X tiles through the zone (each step draws a card from the zone's decks) to a destination building; enter it or return to the hub for turn-in.
- **Story arcs:** zone-clearing request lines unlocking each tier; short lore drops as reward text.
- **Daily/weekly challenges:** modest rewards, drives login habit.

---

## 9. Technical Architecture

### 9.1 Overview

```
[React SPA] ⇄ HTTP/JSON (REST + WebSocket) ⇄ [Express API + socket.io] ⇄ [Neon PostgreSQL (Knex)]
                                                                ⇄ [Redis: sessions, cooldowns, cache — later]
```

- **Frontend:** React 19 + Vite, plain JavaScript (ES Modules). **Material UI (MUI) 9** — `slotProps` API always (legacy `InputProps` is removed and silently ignored; lesson §9.6). **Redux Toolkit** for state management. **react-router-dom 7** for routing. **socket.io-client 4.8** for realtime — **live since v0.14** via `src/api/socket.js` singleton (connects direct to the API origin with the Bearer token in the handshake `auth` payload; `VITE_SOCKET_URL` env var selects prod URL; dev connects to `http://localhost:3000` bypassing the Vite proxy, which is HTTP-only). **Redux slices:** `authSlice`, `blocksSlice` (block list + block/unblock/fetch thunks).
- **Routing model (v0.14, locked):** **`/` IS the game.** `GameView` (renamed from HomeView) renders at `/`, wrapped in a `RequireAuth` guard. The guard runs `fetchMe()` as a proof-of-life when a token exists but user state doesn't; no token → `<Navigate to="/login" replace />`; an expired/garbage token fails the proof-of-life, the API client clears it, and the guard ejects on next render. Logged-out visitors see nothing of the game.
- **Backend:** Node.js + Express **5** + socket.io, **ESM** (`"type": "module"`). **helmet** security headers and **express-rate-limit** (global 100 req/15 min per IP, plus dedicated auth limiters per §9.5) active. CORS configured for the Vite dev origin (localhost:5173). **Auth is LIVE:** JWT access tokens via `jsonwebtoken`, hashing via `bcryptjs` (cost 12). Endpoints: `POST /auth/register`, `POST /auth/login`, protected `GET /users/me`. Token expiry is env-driven (`JWT_EXPIRES_IN`, default `7d`); refresh tokens and revocation deferred to the socket.io auth pass. Client session model: Bearer token in `localStorage` (stay-logged-in on same machine; XSS tradeoff accepted at M1).
- **App structure:** `app.js` builds and exports the Express app (helmet, CORS, `express.json`, route mounts for `/auth`, `/users`, `/health`, `/chat`, `/blocks`, `/admin`; `import 'dotenv/config'` as the **first** import so import-time env checks pass); `index.js` is entry-only: create HTTP server, attach socket.io (CORS for Vite origin), **chat retention sweeper** (90-day daily purge, non-flagged rows only), listen. Supertest imports `app.js` port-free for tests.
- **Database: LIVE.** **Neon PostgreSQL** (serverless, free tier — 1 GB storage/project, scale-to-zero) accessed via **Knex** (`pg` driver, pooled connection string from `.env`). Chosen over MongoDB for relational fit with GDD data models; free cloud tier removed the local-hosting blocker.
- **Game logic layer (planned; v0.16 doctrine — the walk engine IS the pure module):** the **walk engine** (§3.7) — path generation, two-stage card selection (§3.6), per-step energy+thirst costs, combat resolution (§5), abort/extraction, injuries — is pure, unit-testable game logic, separate from Express route handlers. The v1 "event roller" is subsumed by it (§3.5 supersede note). Decision pending: keep flat repo with growing directories (`routes/`, `db/`, `middleware/`, `socket/`, `services/`) vs. npm-workspace packages (repo-layout question, §12).
- **Redis:** deferred until energy/cooldowns or battle state exist (M2/M3).
- **Testing:** jest **pinned to 29.7.0** (jest 30.5.2 fails config validation on Node 26/Termux — see §9.6) via `cross-env NODE_OPTIONS="--experimental-vm-modules --disable-warning=ExperimentalWarning" jest` (cross-platform for Termux + Windows). Suite: sanity test + full auth suite (10 tests total, see §9.3). Broader tests arrive with game-core logic (M2/M3) — chat routes are currently untested (acceptable: proven by probe round-trips and two-browser end-to-end tests; CI live as of v0.15 — chat route tests remain queued).

### 9.2 Client repo structure (current, from https://github.com/eric138/undead-world-client)

```
undead-world-client/
├── public/
├── src/
│   ├── api/
│   │   ├── client.js          # token lifecycle (localStorage key uw_token), bearer auth,
│   │   │                      # normalized errors (err.status + server message), endpoint wrappers
│   │   └── socket.js          # socket.io singleton (v0.14): connect/disconnect/getSocket;
│   │                          # token re-read at every connect() (fresh tokens win);
│   │                          # ban-kick detection (io server disconnect → clear token → /login);
│   │                          # URL from VITE_SOCKET_URL ?? http://localhost:3000
│   ├── components/
│   │   ├── Header.jsx         # MUI AppBar; wordmark RouterLink to /; ChatBubble icon (opens chat
│   │   │                      # drawer); AccountCircle icon opens profile menu with WORKING logout
│   │   │                      # (dispatch logout → navigate /login); hamburger menu REMOVED (v0.14)
│   │   ├── ChatDrawer.jsx     # right-anchored MUI Drawer (v0.14): Global/Zone/Whispers tabs
│   │   │                      # (Zone+Whispers disabled); history fetch on open (REST, camelCase
│   │   │                      # from API); live messages via socket; Enter-to-submit + send button;
│   │   │                      # 280-char cap; author names colored (red = you, toxic green = others);
│   │   │                      # per-message "..." menu: Flag (live) + Block-with-reason dialog (live);
│   │   │                      # blocked users filtered client-side; autoscroll
│   │   └── RequireAuth.jsx    # route guard (v0.14): fetchMe proof-of-life on token-present-no-user,
│   │                          # <Navigate to /login> when no token; wraps the game route
│   ├── store/
│   │   ├── store.js           # configureStore with auth + blocks reducers
│   │   ├── authSlice.js       # registerUser/loginUser/fetchMe thunks (own setToken),
│   │   │                      # logout/clearError reducers, isAuthenticated derived at boot
│   │   └── blocksSlice.js     # (v0.14) fetchBlocks/blockUser/unblockUser thunks; block list state
│   ├── theme.js               # dark post-apocalyptic MUI theme (blood-red primary,
│   │                          # toxic-green secondary, near-black backgrounds)
│   ├── views/                 # naming convention: *View (NOT *Page)
│   │   ├── GameView.jsx       # (renamed from HomeView in v0.14) — the game shell at /;
│   │   │                      # placeholder content until M2 loop work
│   │   ├── LoginView.jsx      # controlled form → loginUser thunk → navigate('/');
│   │   │                      # error Alert (server strings); spinner-in-button;
│   │   │                      # password visibility toggle (crimson eye, slotProps.input)
│   │   └── RegisterView.jsx   # 3-field form → registerUser thunk; same patterns + helperTexts
│   ├── App.jsx                # routes / (RequireAuth>GameView), /login, /register; chatOpen state
│   │                          # owns drawer; Header gets onOpenChat; boot hydration effect:
│   │                          # token && !user → dispatch(fetchMe())
│   └── main.jsx               # BrowserRouter > ThemeProvider > CssBaseline > Provider > App
├── eslint.config.js
├── index.html
├── package.json               # React 19, MUI 9 + icons, react-router-dom 7, socket.io-client,
│                              # Redux Toolkit; ws override ^8.23.2 (security); .env.* gitignored;
│                              # NO socket.io server-lib (removed, audit 0 vulns)
└── vite.config.js             # react plugin + /api proxy → http://localhost:3000
                               # (rewrite strips /api, changeOrigin; proven live; HTTP only —
                               # sockets deliberately bypass the proxy, see §9.1)
```

**Client M1 status:**
- [x] Router skeleton (react-router-dom 7.18.7; three routes)
- [x] Vite `/api` dev proxy (same-origin API access, no CORS in dev)
- [x] API client module (token lifecycle, bearer auth, normalized errors)
- [x] `authSlice` (thunks own token ceremony; register=login; boot-derived isAuthenticated)
- [x] Dark MUI theme (blood-red/toxic-green; CssBaseline)
- [x] Header wordmark → home via RouterLink
- [x] LoginView + RegisterView (dispatch + fulfilled.match + navigate; error Alerts; spinner buttons; eye toggle)
- [x] Session hydration at boot (`fetchMe` on token) — close-tab/reopen stays logged in with name
- [x] Dependency hygiene (ws override, stray server-lib removed, audit 0 vulns, install-scripts allowlist)
- [x] **RequireAuth route guard** (v0.14 — `/` protected, no-token → `/login`)
- [x] **Post-auth landing decision** (v0.14 — locked: `/` IS the game, GameView; undeadworld.io renders the game for valid tokens)
- [x] **Authenticated chat restoration** (v0.14 — socket JWT binding + ChatDrawer + blocks + flags; §7)
- [x] **CI** (v0.15 — GitHub Actions: checkout@v5, setup-node@v5, Node 26, npm ci, lint + build; badge in README)

### 9.2b Client UI layout — base view (v0.22)

**Base example view:** the **"protected zone view"** artboard (named "lycaneric's mashup" at v0.22; renamed by LycanEric v0.23) on the layout canvas (https://claude.ai/artifact/7Yoh4ruL1A6puMBUBvuxWB) — a Protected zone's Explore screen. **Every other view matches it:** the header, status bar and tab bar stay put; only the **middle section** between the status bar and the tabs changes. Direction: mobile-first bottom tabs (left rail on desktop), chosen as the guide for designing each screen — not frozen pixel-for-pixel.

```
HEADER     Undead World ............ [chat •] [bell 3]
STATUS     Health cur/cap/max        Energy cur/cap/max
           Thirst %                  Experience Level N
           [Fracture] [Sprain]  [Bleeding]
           [Sick]     [Infection] [Concussion]     (active only)
---------- middle section: changes per view ----------
           <Zone name> (i)                     [Travel]
           ACTIONS
             Visit Shops     · Buy survival essentials
             Browse Market   · Buy and Sell with other players
             Access Vaults   · Personal and guild vaults
             Seek Treatment  · Get yourself fixed up
           (room for more actions)
           SURVIVORS NEARBY · N                 See all
           (o) (o) (o) (o) (o) (o) ->  swipe
-------------------------------------------------------
TABS       Explore | Backpack | Craft | Social | Profile
```

- **Header:** wordmark, **chat** icon (small **blue dot**, top-right, when there are new messages) and **notifications bell** (count badge offset up/right so it covers little of the bell). **No profile icon in the header.** Notifications use the **chat drawer** (double duty): the bell opens a **separate notifications view** in it.
- **Status bar:** **Health** and **Energy** each show **current / cap / max** with a cap marker on the bar (thirst lowers the energy cap, §3.7); **Thirst** (%); **Experience** with **Level**. Below the gauges, **condition chips** — visible chips (not tiny), **active conditions only**, each with an icon or custom art; tapping a chip explains its effect. Max set to fit: one leg, one arm, Bleeding, Sick, Infection, Concussion — 6 chips in a **3 × 2** grid. Arm/leg chips read just **Fracture** / **Sprain**; the icon (foot with part of a leg; hand with part of an arm) shows the limb and the color shows severity. Colors: Bleeding red, Sprain yellow, Fracture orange, Sick purple (biohazard icon). Infection and Concussion colors are placeholders (green, blue).
- **Tabs:** **Explore** (compass icon), **Backpack** (backpack icon), **Craft** (hammer icon), **Social**, **Profile**. **Profile** shows what your profile looks like to others; a small **gear** icon in its top corner opens **settings**, which holds **logout**.
- **No duplicate buttons:** anything that already has a tab or an icon gets no extra button elsewhere (e.g. no crafting buttons on Explore — Craft has a tab).
- **Explore — Protected zone (the base view):** the **zone name** is colored by class (**green = Protected, red = Hostile**) and is tappable → small popup with zone info (name, description, biomes present, current active player count). No class badge. A small **Travel** button (change zone) sits top-right beside the name. **ACTIONS** list (each opens its view inside the middle section): **Visit Shops** — *Buy survival essentials*; **Browse Market** — *Buy and Sell with other players*; **Access Vaults** — *Personal and guild vaults*; **Seek Treatment** — *Get yourself fixed up*; **Check Request Board** — *Help out a local* (v0.23, §3.5). Free space under the list is room for more actions. **Survivors Nearby · N** (N = zone population, shown green) sits at the bottom with **See all** → Social view, Near Me tab. The strip is a horizontal swipe/scroll of every player in the zone, **ordered by social score**. Each portrait's **ring color = your friendship tier with them**: Strangers grey, Acquaintances white, Friends blue, Besties pink, BFFs Forever gold (blue/pink/gold fine for now, may change). **Bottom-left badge** = same guild as you, sitting mostly outside the ring. **Sick players' names show in purple.**
- **Explore — Hostile zone (v0.23, "hostile zone view" artboard):** same shell; zone name in **red**; **Travel** kept. **ACTIONS:** **Salvage Trip** — *Find crafting materials*; **Hunt and Gather** — *Search for ingredients*; **Complete Request** — *Head to the target area* (shown only when the player holds a request for this zone, §3.5). The bottom strip becomes **Friends and Guildies Nearby · N**: only players at **Friends tier or above** plus **guildmates** are visible (Strangers and Acquaintances are not). Mock zone: **Schitt's Sluegh** — *"An old backwater river town. Smells as bad as the name sounds."* — biomes Rural, Wilds.
- **Zone info popup (v0.23, "zone info popup" artboard):** tapping the zone name or its info icon opens a small dialog: zone name (class color) with a close X, the zone **description**, **Biomes** as tags, and the **Survivors Nearby** count.
- **Guild badge everywhere (v0.23):** every avatar that may belong to a guildmate (strips, chat, whisper list, notifications) carries the bottom-left guild badge — except in Guild chat.
- **Chat drawer, whispers, block dialog and notifications:** specified in §7 (v0.23); mockups on the canvas ("Chat drawer", "Block dialog", "Whispers list", "Whisper conversation", "Notifications view").
- **Current repo state:** the client still has the v0.14 header (chat + profile-menu logout) and placeholder GameView (§9.2 tree); the base view above is the target for M2 client work.

### 9.3 API repo structure (current, from https://github.com/eric138/undead-world-api)

```
undead-world-api/
├── __tests__/
│   ├── sanity.test.js        # jest canary
│   └── auth.test.js          # 10 tests: register/login/me + reservation guard;
│                             # __uw_ test namespace, 20s hook timeouts
├── app.js                    # builds & exports the Express app (helmet, CORS, json, routes);
│                             # mounts /auth, /users, /health, /chat, /blocks, /admin;
│                             # dotenv FIRST import — no listen here
├── db/
│   ├── migrations/
│   │   ├── 20261206044747_create_users_table.js    # users table — LIVE (see §9.4)
│   │   └── 20261211120000_chat_moderation.js       # chat + moderation tables — LIVE (see §9.4b)
│   ├── seeds/                 # empty, reserved
│   └── connection.js          # exports `db` (knex instance)
├── knexfile.mjs               # repo root; reads DATABASE_URL from .env;
│                             # defines development + test environments
├── middleware/
│   └── auth.js                # signToken(user) + requireAuth (JWT verify + BAN CHECK → 403,
│                             # attaches req.user) + requireAdmin (ADMIN_UUIDS env gate)
├── routes/
│   ├── auth.js                # POST /auth/register, POST /auth/login; per-route rate limiters;
│   │                          # dummy-hash timing defense; reserved-name guard (§9.5)
│   ├── health.js              # GET /health → { status, db, uptime } (DB ping)
│   ├── users.js               # GET /users → live DB count (smoke-tested) + GET /users/me (protected; explicit safe-column select)
│   ├── chat.js                # GET /chat/messages?limit=N (history, newest-last, joined to users
│   │                          # for characterName + userId aliases — camelCase to the client);
│   │                          # POST /chat/messages/:id/flag (any player)
│   ├── blocks.js              # GET /blocks (my block list) · POST /blocks/:userId (block w/
│   │                          # optional reason, idempotent upsert) · DELETE /blocks/:userId
│   └── admin.js               # POST /admin/bans (requireAdmin): insert ban row + live-socket kick
├── socket/
│   ├── socketHandler.js       # auth gate first (socketAuth), then chatHandler; disconnect→unregister
│   ├── socketAuth.js          # io.use handshake middleware: JWT verify from handshake.auth.token,
│   │                          # active-ban rejection, identity → socket.data, register(socket);
│   │                          # try/catch wrapper surfaces middleware errors (lesson §9.6)
│   ├── chatHandler.js         # chat:send → validate/trim (280 cap) → INSERT global_chat_messages
│   │                          # → io.emit chat:message (server timestamps = source of truth);
│   │                          # chat:error on validation/DB failure
│   └── registry.js            # Map userId → Set(socket); register/unregister/kickUser (live ban kicks)
├── index.js                   # entry point only: http server + socket.io attach (CORS for Vite
│                             # origin) + 90-day chat retention sweeper (daily, skips flagged) + listen
├── package.json               # express 5, socket.io 4, cors, knex, pg, dotenv,
│                             # helmet, express-rate-limit, jsonwebtoken, bcryptjs;
│                             # dev: nodemon, jest ~29.7.0, cross-env, supertest; "type": "module";
│                             # test script uses quoted NODE_OPTIONS (--experimental-vm-modules + --disable-warning)
├── .env.example               # committed config template (real .env gitignored); documents JWT_SECRET +
│                             # JWT_EXPIRES_IN; ADMIN_UUIDS documented (v0.15)
└── .env (gitignored) / .gitignore / README.md
```

**M1 server status: ALL ITEMS COMPLETE** (auth/JWT done and smoke-tested, v0.11; test-hardening batch, v0.12):
- [x] ESM conversion, `.env` + PORT config, Neon + Knex connected
- [x] First migration (`users` table) applied; `/users` endpoint returns live data
- [x] Secrets audit passed (no credentials in repo); `.env.example` committed
- [x] Client `.gitignore` hardening: `.env` / `.env.*` entries added
- [x] GitHub secret scanning + push protection enabled on all repos
- [x] `/health` endpoint (DB ping)
- [x] helmet security headers
- [x] Global rate limiting (express-rate-limit, 100 req/15 min) + per-route auth limiters
- [x] Test runner (jest + cross-env) wired; **auth suite: 10 tests, all green**
- [x] Auth/JWT: register, login, protected route, bcrypt — smoke-tested (register → token → `/users/me` 200 → login ok / wrong-password 401)
- [x] Reserved name namespace: `__` blocked, `__uw_*` exempt only under NODE_ENV=test (fail-closed)
- [x] **Chat/moderation backend (v0.14):** JWT-bound sockets, ban checks (handshake + REST), global chat persist+broadcast, history, flag, blocks, admin bans with live kicks, retention sweeper
- [x] **CI (v0.15):** GitHub Actions — checkout@v5, setup-node@v5, Node 26, npm ci; API runs a `postgres:16` service container (runner-local creds uw_test/uw_test_password/undead_world_test, pg_isready health-cmd), explicit `npx knex migrate:latest --knexfile knexfile.mjs` (migration chain from scratch — catches broken chains), then `npm test` (10 tests green). Decision: service container OVER Neon test branch — hermetic, zero secrets in CI.

### 9.4 Canonical `users` schema (implemented, migration 20261206044747)

This is the live table in Neon — replaces the earlier sketch. Auth fields:

| Column | Type / default | Purpose |
|---|---|---|
| `id` | uuid, PK, auto-uuid | identity |
| `character_name` | varchar(32), unique, not null | player name (note: `character_name`, not `username`) |
| `email` | varchar(255), unique, not null | login + contact |
| `password_hash` | varchar(255), not null | bcrypt hash |
| `account_created` | timestamptz, default now() | account metadata |

Progression:

| Column | Default | Purpose |
|---|---|---|
| `level` | 1 | current level |
| `xp` | 0 | accumulated XP |
| `xp_to_level` | 1 | threshold for next level |
| `stat_points` | 0 | unspent allocation points |

Stats — each base stat has a paired `*_bonus` column (gear/buffs), effective value = base + bonus:

| Base | Bonus | Default |
|---|---|---|
| `strength` | `strength_bonus` | 1 |
| `agility` | `agility_bonus` | 1 |
| `toughness` | `toughness_bonus` | 1 |
| `wit` | `wit_bonus` | 1 |
| `hp` / `max_hp` | — | 10 |
| `armor_value` | `armor_value_bonus` | 0 |
| `attack_power` | `attack_power_bonus` | 0 |

World & economy:

| Column | Type / default | Purpose |
|---|---|---|
| `energy` / `max_energy` | int, 10 | scavenge budget |
| `energy_updated_at` | timestamptz, now() | energy regen clock |
| `zone` | varchar(255), `'wilderness camp'` | current location (joins to `zones.name`, §3.5) |
| `caps` | int, 0 | currency |
| `created_at` / `updated_at` | timestamps | row metadata |

Design implications to carry into future systems:
- Registration takes `character_name` + `email` + `password` (no username field). Login is by `character_name` + password (email is contact/recovery, not a login handle — revisit later if desired).
- New registrations write `password_hash` (bcrypt, cost 12); legacy/dev rows with `''` hash cannot log in. Unique-violation on name or email maps to 409 with a distinguishing message.
- **Reserved names:** `__`-prefixed character names are rejected at registration (§9.5). The `__uw_*` family exists solely for automated tests.
- **All user references in every future table MUST be `uuid`** — `users.id` is a uuid, and Postgres rejects FK constraints on mismatched types (this bit the first chat migration attempt; lesson §9.6).
- Combat math (§5) reads `base + bonus` for every stat; gear equipping writes into `*_bonus` columns.
- Stat allocation spends `stat_points`; starting base stats are 1 (tune later — §12 numbers question applies).
- `zone` is a string today; when the `zones` table (§3.5) ships, it joins on name — FK migration optional later.
- **Planned tables (v0.16 design pass; `zones` revised v0.19; salvage/storage reopened v0.20):** `player_salvage` (§3.5; **storage form reopened v0.20** — concrete materials may live as typed rows keyed by the constants list or fold into the general inventory `[OPEN — spec pass]`); **`walk_states`** — walk engine persistence + resume (§3.7); **zone-presence registry** — who is where, powering real-player encounters (§3.5/§7); storage form (table vs. socket-registry reuse, §9.3's `registry.js` precedent) `[OPEN — spec pass]`; **`cards` + `templates`** — card, interior-template, and zone content lives as repo JSON today (§3.6; zones in `content/zones/`, §3.5 v0.19); whether DB tables mirror/cache it for the engine is `[OPEN — spec pass]` — a `zones` mirror, if built, is generated from `content/zones/`, never seeded by hand; **thirst columns (schema gap, logged v0.17; spec resolved v0.18)** — thirst is a percentage that throttles accessible energy (§3.7); tracking + regen-clock interplay with `energy_updated_at` `[OPEN — migration design]`; **`player_injuries` (schema gap, logged v0.17; spec resolved v0.18)** — persistent player injuries: bleed plus arm/leg sprain/break (§3.7; enemy-only armor damage is battle state, not this table) `[OPEN — migration design]`; **distance-debt tracking (schema gap, logged v0.18)** — per-player abort debt (§3.7) needs storage; form (column on `users` vs. `walk_states` adjunct) `[OPEN — migration design]`; **social/friend-point ledgers** — two per-direction ledgers per relationship (§7); plus `items`, `player_items`, `battles`, `market_listings`, `guilds`, `guild_members`, `requests`, `request_progress`, `achievements`, `leaderboard_snapshots`, and the whisper-family chat table (when whispers ship).

### 9.4b Chat & moderation schema (implemented, migration 20261211120000)

Shared message-column set (identical on both chat tables): `id` (bigserial PK — the one table family that could grow large), `user_id` (uuid FK → users, cascade), `body` (varchar 280), `flagged` (bool, default false), `flagged_at`, `flagged_by` (uuid FK, nullable, first-reporter semantics), `created_at` (timestamptz, now()).

| Table | Extra columns | Indexes |
|---|---|---|
| `global_chat_messages` | — (table *is* the channel) | `(created_at)` |
| `zone_chat_messages` | `zone` varchar(255) not null (denormalized string matching `users.zone`; stays denormalized so zone renames don't orphan history) | `(zone, created_at)` |
| `user_blocks` | `blocker_id` uuid FK, `blocked_id` uuid FK, `reason` varchar(280) nullable (admin investigation signal), `created_at` | unique `(blocker_id, blocked_id)` |
| `bans` | `user_id` uuid FK, `reason` varchar(280) not null, `banned_by` uuid FK nullable, `banned_at` timestamptz, `expires_at` timestamptz nullable (null = permanent) | `(user_id)` |

- **Whisper table intentionally deferred** — arrives with the whisper feature (§7), not stubbed now.
- **Retention:** daily sweeper deletes non-flagged chat rows older than 90 days from both chat tables; flagged rows are exempt (moderation evidence survives). **v0.23 ruling (design target, code not yet changed):** window drops to **one week** for every channel, sweeper stays daily, flagged rows kept until admins deal with them (§7). 90-day window chosen for forensic value at negligible storage cost (chat rows ~200 bytes; the free-tier 1 GB is nowhere near threatened at M1-scale volume).
- **CamelCase contract:** REST chat responses alias `character_name` → `characterName` and add `userId` alongside `user_id` so history rows match socket broadcast shapes exactly; the client treats this as the message shape everywhere.

### 9.5 Critical design constraints

- **Server-authoritative:** all RNG, combat math, and energy on the server. Client renders; client never decides outcomes (anti-cheat).
- **Idempotent action endpoints** with cooldown enforcement to stop macro abuse of the scavenge button.
- **Seeded RNG** for battles so battle logs can be replayed/audited.
- **Socket auth (DONE, v0.14):** sockets are bound to the JWT session at handshake — `io.use` middleware verifies `handshake.auth.token`, rejects invalid/expired tokens and banned users, and attaches `{ userId, characterName }` to `socket.data`. Anonymous chat is structurally impossible; every message is attributed. Ban checks also run in `requireAuth` (REST) and live connections are severed on ban via the registry (§7).
- **Rate limiting tiers:** global limiter (100 req/15 min) is the floor; **auth limiters are LIVE** — login 10 attempts/15 min, register 20/hour (both return JSON errors, standard headers). Per-action scavenge limits come with M2 cooldowns. (Chat spam limiting deferred — natural next addition when zone chat/whispers ship.)
- **Enumeration defense (live):** login always performs a bcrypt compare — against a constant dummy hash when the user doesn't exist — so response timing doesn't reveal account existence; uniform `Invalid credentials` error for unknown user / wrong password / empty legacy hash.
- **Reserved names (live):** `__`-prefixed character names are infrastructure-reserved and rejected at registration. The `__uw_*` family is exempt **only** when `NODE_ENV=test` (jest); production cannot register `__uw_*` names without an explicit environment misconfiguration (fail-closed). Automated tests use the namespace exclusively and sweep `__uw_%` before/after runs.
- **Trust proxy:** do NOT enable `app.set('trust proxy')` during local dev — misconfiguration allows IP spoofing. It's a deploy-day concern only (also required then so rate limiters see real client IPs behind a reverse proxy).
- **Secrets hygiene:** `.env` (DATABASE_URL, JWT_SECRET, JWT_EXPIRES_IN, ADMIN_UUIDS) stays gitignored; **secrets audit passed 06 Dec 2026** and re-verified post-auth (`git ls-files` shows no `.env`). JWT_SECRET is per-machine (48 random bytes hex via `crypto.randomBytes`), never committed; `.env.example` carries placeholders only (ADMIN_UUIDS documented, v0.15). Rotate Neon credentials or JWT_SECRET if ever exposed.

### 9.6 Dev-environment notes (Termux + Windows)

Development happens on Android via Termux (primary) and a Windows desktop; gotchas recorded so they don't bite twice:
  - Knex CLI auto-discovery scans up to `/data/data` → EACCES. Fix: explicit `--knexfile` flag (kept in npm scripts).
  - Knex `--esm` flag uses the obsolete `esm` polyfill → crashes on modern Node. Fix: don't use `--esm`; a root-level `.mjs` knexfile works natively (Knex ≥ 2.3).
  - Knexfile must live at repo root (paths resolve relative to it); migrations are plain `.js` files using `export async function up/down`.
  - **Migration helpers must live INSIDE `up(knex)`** — a shared column-builder defined at module scope references `knex.fn.now()` where `knex` doesn't exist → "knex is not defined" at migrate time. Closures over the `up` parameter are the fix.
  - **FK types must match exactly** — `users.id` is uuid; `integer`/`bigIncrements` FK columns referencing it fail at migrate time ("foreign key constraint cannot be implemented"). All user references are `table.uuid(...)`.
  - **Jest sets `NODE_ENV=test` by default** — every knexfile must define a `test` environment block (mirroring dev) or connection resolution crashes.
  - **Jest 30.x is incompatible with Node 26 on Termux** (config-validation phantom: jest-circus `runner.js` "not found" while the same file loads cleanly under plain node; internal jest/Node-26 incompatibility). **Pinned jest@29.7.0** — runs clean. Revisit jest 30 only after upstream fix is verified on this stack.
  - **Quoting in npm scripts:** multiple flags in `NODE_OPTIONS` must be quoted as one value (`cross-env NODE_OPTIONS="--a --b" jest`) or the second flag is silently dropped by the shell. Used for `--experimental-vm-modules --disable-warning=ExperimentalWarning` (the vm-modules flag itself is still required for jest ESM; the disable flag only silences the cosmetic warning).
  - **Supertest pattern:** split `app.js` (build/export app; `import 'dotenv/config'` as the FIRST import, before any module that reads env at import time) from `index.js` (listen + socket.io). Tests import the app port-free.
  - **Hook timeouts:** jest's default hook/test timeout is 5s; DB-touching hooks (especially Neon cold starts) get explicit 20s timeouts as the hook's third argument.
  - **Test data namespace:** tests register `__uw_*` character names only; suite sweeps `__uw_%` in `beforeAll`/`afterAll` (20s budgets), so no code path can mint a player-grabbable test name.
  - **MUI 9 API:** legacy `InputProps` on TextField is REMOVED (silently ignored — renders nothing, no error). Always use `slotProps.input` (e.g. for endAdornment/password-toggle). MUI icons import from `@mui/icons-material`, never from `@mui/material`.
  - **MUI 9 Drawer/PaperProps:** passing `PaperProps` to Drawer triggers a React DOM-prop warning — use `slotProps.paper` (same unified slotProps migration as inputs).
  - **MUI icon naming:** icon component names vary by release — `ChatBubbleOutline` doesn't exist in the installed version (it ships as suffixed variants like `ChatBubbleOutlineOutlined`). When Vite fails to resolve an icon import, `ls node_modules/@mui/icons-material/ | grep -i <name>` is ground truth — pick the actual file name, don't guess.
  - **Vite cache:** after an import-resolution error, Vite's dependency optimizer (node_modules/.vite) can serve stale modules — nuke `node_modules/.vite` + hard reload when a fixed import still misbehaves.
  - **Audit posture:** dev-dependency advisories (jest→glob, nodemon→minimatch) are tracked but never chased via forced downgrades (a suggested "fix" installing jest@25 is rejected outright). Runtime-dependency advisories are fixed by **forward version bumps or targeted overrides** — e.g. the client's high-severity `ws` finding (GHSA-37g9-w4hg-h9qr) was cleared with an `overrides: { "ws": "^8.23.2" }` pin after confirming `socket.io-client` was already current (no newer release carried the fix); never `npm audit fix --force`.
  - **npm install-scripts allowlist:** modern npm asks before letting packages run postinstall scripts — treat new entries as a security review, not noise. Approved so far: `esbuild` (downloads its platform-native binary; legitimate and required by Vite). Blanket approvals avoided.
  - **Dependency hygiene:** stray server-lib in the client (`socket.io` alongside `socket.io-client`) was found via `npm ls ws` during audit work and removed (15 packages gone, audit stayed at 0). Periodically sanity-check that each repo's deps match its role.
  - **Socket debugging:** an async `io.use` middleware that throws inside (e.g. DB call failure) never surfaces as a client `connect_error` — the handshake just hangs to timeout. Wrap the entire middleware body in try/catch that calls `next(new Error(...))` on failure. Also: a silent client timeout with zero server logs usually means the client code isn't what you think it is (stale probe/version) — diff the actual file before theorizing.
  - **node -e and dotenv:** one-off `node --input-type=module -e "..."` scripts do NOT load `.env` — DB-touching experiments must run through a file that imports dotenv, or accept a connection error.
  - **CI lessons (v0.15):** GitHub Actions service containers beat cloud test branches for API DB tests — hermetic, disposable, zero secrets in CI. `npm ci` (not `install`) in CI for reproducible builds from lockfiles. Pin the Node major (node 26); bump actions to v5 to silence Node-20-era deprecation warnings.
  - **eslint-disable syntax gotcha:** `// eslint-disable rule-name extra-text` — any text after the rule name on the same line parses as ANOTHER rule name → "rule definition not found". Fix honestly or delete the suppression entirely; never fight the parser.
  - **Standing test duo:** two deliberately NORMAL (non-`__uw_`) test accounts — `RecklessOne` + `Atreyu` — designated for recurring two-browser end-to-end tests; `_uw_probe_tmp` deleted from Neon (v0.15).
  - **Delivery-tool outages:** when a delivery path fails once, pivot immediately (in-chat deltas or patch scripts); do not retry the failed tool in place — 8/8 retries were burned in one session before this lesson.
  - **Fetch/verification:** GitHub fetch backends have repeatedly served stale content (predating v0.10, v0.11, commit `872e6bf`, and even cache-busted URLs later in the same project). Trust `git log`/`git grep`/`git ls-files` terminal output and LycanEric's direct file pastes over fetched page caches; blob-fetch is a hint at best. Cache-busted blob URLs ARE fresh but *lossy* for code-heavy pages (tables/code stripped in extraction) — fine for spot-checks, never for whole-document reconstruction (upload path is king).
  - Neon scale-to-zero: first query after idle takes ~extra 500ms (occasionally several seconds on wake) — expected, not a bug; hence the generous hook timeouts.
  - nodemon may need `--legacy-watch` on Android filesystems if reload-on-save fails.
  - Git workflow note: local builds can outrun pushes — verify remote freshness when auditing (`git status` before pushing, `.env` must never appear staged). Also: chat-instructed file changes don't exist until saved AND committed — a surprising number of "missing file" mysteries were files that were specced in chat but never written to disk.
  - Jest on ESM: `"test": "cross-env NODE_OPTIONS=\"--experimental-vm-modules --disable-warning=ExperimentalWarning\" jest"` — cross-platform (Windows + Termux); do NOT call `node_modules/.bin/jest` directly (it's a bash shim, breaks on Windows).
  - Shell one-liners: PowerShell-compatible only (`curl.exe` not `curl`; `1..15 | ForEach-Object { ... }`).
  - New-machine bootstrap: clone → `npm install` → recreate `.env` from `.env.example` (DATABASE_URL from Neon console, fresh JWT_SECRET via crypto.randomBytes) → `git check-ignore .env` → smoke test `/health` + `/users` + `npm test`.

---

## 10. Monetization (deferred — record intent now)

- Free to play at launch, no payments until retention is proven.
- Candidate model (ethical F2P): cosmetics, titles, inventory/bank space upgrades, battle-log themes. **No** purchasable power, no loot boxes.
- Decide formally in Phase 3.

---

## 11. Milestones & Roadmap

| Phase | Deliverable | Exit criteria |
|-------|-------------|---------------|
| **M1 — Foundation** | DB schema + connection (**done**), auth/JWT (**done, tested**), .env config (**done**), React router + API client (**done**), health-checked API (**done**), route guard (**done**), landing decision (**done — `/` is the game**), authenticated chat (**done**), CI (**done**) | Deployable skeleton; login/logout works |
| **M2 — Core loop (re-scoped v0.16)** | `zones` (v2 `content/zones/` JSON files + loader; DB mirror optional, no seeds — v0.19), **authored beginner paths** (§3 onboarding), **walk engine** (§3.7 — hidden card paths, per-step energy+thirst, abort/extraction), **card loader + decks** (§3.6 + repo `content/cards/` tree), loot grants, inventory (~2k) + vault (~20k), leveling/stats, XP award model (ruled v0.18, §4.2) — combat decks EXCLUDED from M2 path generation (battle engine is M3, v0.17) | A player can walk, loot, and gear up end-to-end |
| **M3 — Combat** | Turn-based battle engine, 4 enemy templates, item use, no death (0-HP health floor, §3.7; combat actions per §5) | Battles are winnable, losable, and logged |
| **M4 — World** | full zone roster authored in `content/zones/` (no tiers, no travel gates — v0.19 §3), flavor content in card decks (§3.6), **tile-travel requests** (§3.5) | Meaningful progression for ~5 hours of play |
| **M5 — Economy** | Crafting (three types: Gear / Consumables / Cooking — v0.20 §6.3, renamed v0.21; concrete salvage-material consumption), Gear Crafting + Cooking Levels (drift table, cap 500), recipe acquisition (vendor for consumables) + cooking recipe sharing, personal shops, scrapping, durability/repair, player market, currency sinks | Closed-loop economy; no infinite-money exploits |
| **M6 — Social** | Crews, **zone chat + whispers** (channels extended from the live v0.14 chat stack — persistence, auth, moderation infra already shipped), player encounters (wave/trade/message per §3.5), first leaderboard | Friends can group up and compete |
| **M7 — Polish & beta** | Arena PvP, tutorials, achievements, moderation tooling (flag review queue, unflag, ban UI), balance pass | Public beta with retention instrumentation |

*Note: global chat shipped live in v0.14 (JWT-bound sockets, history, flags, blocks, bans, retention) — M6 now extends the channel structure (zone chat, whispers, crew chat) rather than building chat from scratch.*

---

## 12. Open Questions / TODO

- [x] ~~**HIGH-PRIORITY — XP award model (top of the board):** where XP is awarded in the v2 loop, amounts, and level-curve interaction.~~ **Done (v0.18) — ruled: XP for first card touch (per-path scoping), every combat fought win or lose, path/cave/building/terminal completion, crafting, request turn-in, item breakdown, and healing; no XP for card actions, eating/drinking, bail-outs (flee/abort/extract), or social actions (friend points instead). Full model: §4.2. Amounts + level-curve: [OPEN — tuning pass].**
- [x] ~~**Universal actions:** the full set of walk-legal player actions available at every step.~~ **Done (v0.18) — exactly two universal actions: Continue down path + Abort; all other item use goes through the inventory (use-item button exists only in combat, §5). See §3.7.**
- [ ] **Deferred specs (design queue, v0.18+; updated v0.20):** request boards; water sources; zone-presence registry storage form (§9.4); DB mirroring of card/template content (§9.4). *(Cooking removed — specced at v0.20, §6.3.)* *(Resolved v0.18: zero-thirst floor — superseded by the thirst↔energy coupling model, §3.7; armor-% — ruled as enemy-only armor-damage stages, §3.7/§5; visited-dead span — fresh every walk, §3.7; maimed-flow internals — retired with the maimed flow itself, §3.7.)*
- [ ] **Request-trip abort × distance debt** (was "quest-trip", renamed v0.23)**:** does aborting a request trip mid-path accrue distance debt like a world-path abort, or does saved-progress resume exempt request trips from debt? — [ruling pending].
- [ ] Energy/cooldown numbers: how many actions per hour is the target? *(live schema starts at 10/max 10 — tune)*
- [ ] **Tuning-numbers backlog (v0.18 additions; extended v0.19, v0.20):** thirst↔energy mapping curve (§3.7); XP amounts + level-curve interaction (§4.2); injury infliction odds (§3.7/§5); first-aid-kit heal % (§6.3); chat level-gate threshold for new characters (§7, v0.19); abort-confirmation popup copy (creative content); ~~Legendary-outcome increment + hard cap per skill track~~ *(ruled v0.21 — drift table, cap 500, §6.3; base tier weights off the list)*; cook stat-buff durations/magnitudes (§6.3); **v0.21 additions:** crafted-item level ranges per tier (§6.3); armor-value + weapon attack-power ranges per tier (§6.3); scrap refund % (~20%, §6.3); per-slot gear material costs (§6.3); recipe quantities (e.g. Bandage Medicine ×2 vs ×1, §6.3); stat points per level **P** for the check model (§3.6; ties to the stat-points-per-level economy); check-model low-level noise / denominator floor (§3.6); AGI miss-chance and moving-target hit curves (§5).
- [ ] **Crafting open specs (v0.20; updated v0.21):** gear template pools per slot (§6.3, content); ~~tier/rarity weights~~ *(ruled v0.21 — drift table)*; ~~item naming normalization~~ *(ruled v0.21 — singular display names, key + display only, Medicine)*; ~~Wire's fate~~ *(ruled v0.21 — retired, no mapping; LycanEric strips live grants)*; item-key migration of live card grants (§3.6); salvage-material storage form (typed `player_salvage` rows vs. general inventory — `[OPEN — spec pass]`); Gear Crafting/Cooking Level columns (cap 500) + recipe-known tracking storage (§9.4); recipe-share bookkeeping — per-pair, per-direction daily slot, fizzle consumes the slot (§6.3/§7); crafted-item persistence (template + rolled rarity/level/stat/armor or attack power per item); consumables-recipe vendor (location, prices); personal-shop / market / scrap implications.
- [ ] **Condition-chip area when empty (v0.22):** collapse when the player has no conditions and grow by row, vs. always reserve the space (§9.2b) — [ruling pending].
- [ ] **Infection & Concussion mechanics (v0.22):** effects, duration, treatment; Infection's current lean (lower STR + TOU, the TOU drop lowering the HP cap, no separate HP effect) to be confirmed (§3.7) — [spec pass].
- [ ] **Illness system (v0.22 — concept, early planning, NOT ruled):** spreadable illnesses lasting X IRL days; spread on social contact — any social action that requires being close by — with the chance checked against WIT, **both ways** (catch it from a sick player, or pass it on while sick); a **face mask** (made or bought) used for 24 IRL hours gives a big boost against catching it (expiry checked at the moment of contact, no real-time tracking); the **Illaway Pill** (made or bought) fights the effects, otherwise wait it out; effects annoying rather than harsh (examples: lower energy regen a bit and the energy cap a little; lower all stats by a percentage while ill) (§3.7).
- [ ] **Guild vs. Crew naming + guild vaults (v0.22):** the UI copy says **Guild** (Social tab, guild badge) and **Access Vaults — Personal and guild vaults**; §7 still names guilds "Crews" with a "crew bank", and §6.2 has one personal vault — reconcile naming and the guild-vault/crew-bank model.
- [ ] **Chat drawer open items (v0.23):** options-menu labels "[Whisper]" / "[View profile]" are placeholders (LycanEric authors); message layout (name above body, timestamp right) not yet confirmed; empty-state and per-channel copy (creative).
- [ ] **Hunt-Gather vs. "Hunt and Gather" (v0.23):** the Hostile-zone action reads **Hunt and Gather**; the trip type is still named Hunt-Gather in §2/§3.7 — confirm whether the trip type is renamed too.
- [ ] **Chat retention code change (v0.23):** the live sweeper still runs the 90-day window (§9.4b); move it to 7 days to match the v0.23 ruling.
- [ ] **Personal shops (new system, v0.21):** players list crafted items from their inventory in a personal shop — parked, needs a spec pass (§6.3).
- [ ] **Check-model gear aggregation (v0.21):** how the G term combines across equipped pieces — sum capped at 20 vs. best single piece vs. diminishing (§3.6) — [ruling pending]. LycanEric: the check model "will work for now, needs more attention and love."
- [ ] **Trap/trick/flavor_damage payload schema (v0.21):** consequence field shape (damage / injury / condition) + deck file names under `content/cards/world/` (§3.6) — [spec pass; file names LycanEric's].
- [ ] **"Moving targets" (v0.21):** player AGI makes it easier to hit moving targets (§5) — which targets count as moving `[OPEN — spec pass]`.
- [ ] **Cooking walkthrough (owed next, v0.21):** buff details, energy food, and what rarity does for cooked food (does the drift table drive buff strength? an item-level analog? does Cooking rarity mean anything at all?) (§6.3).
- [ ] **Event & onboarding content (v0.19, creative backlog):** first event zone(s) + `events/holidays.json`/`special.json` cards, event-zone descriptions, welcome/tutorial-goodbye popup final copy, continue-button phrase pool — authored when the owning systems ship.
- [ ] Starting stats default to 1 (live schema) vs. original draft's 5 — confirm intended starting build before M2. *(The v0.21 check model is written against the starting stat, so it holds either way, §3.6.)*
- [ ] PvP at launch: arena only, or open-world flagging later?
- [ ] Currency name & full naming pass ("SCAVENGE" verb, zone names, outpost name are all placeholders — `'wilderness camp'` is the first real zone name). **Partially resolved:** game name "Undead World" confirmed; production domain **undeadworld.io** owned and locked as the game URL (§header).
- [ ] Apex vs www as canonical domain at deploy time (redirect the other).
- [ ] Single shard vs. sharded worlds for launch.
- [ ] Data privacy/GDPR baseline for account emails.
- [ ] Admin/moderation tooling scope for beta — now includes: flag review queue + unflag action, ban UI (currently a bare REST route + ADMIN_UUIDS env), blocked-user admin radar (block-reason aggregation), chat spam rate limiting.
- [ ] Email-or-name login: current login is by `character_name` only — decide whether email should also work as a login handle (trivial change) before beta.
- [ ] Revisit jest 30 once upstream confirms Node 26 compatibility on this stack (pinned 29.7.0 meanwhile).
- [x] ~~Loose ends from v0.14 session~~ **Done (v0.15) — `ADMIN_UUIDS` documented in API `.env.example`; `_uw_probe_tmp` deleted from Neon; standing two-browser test pair designated (RecklessOne + Atreyu — deliberately normal accounts, not `__uw_`).**
- [x] ~~CI design decision~~ **Done (v0.15) — Postgres service container over Neon test branch (hermetic, zero secrets in CI; knexfile reads `process.env.DATABASE_URL` directly so CI env vars work unmodified); client CI = lint + build; both pipelines green.**
- [x] ~~Module system: CommonJS or ESM?~~ **Decision: ESM. Done — verified in repo.**
- [x] ~~Database: local Postgres impossible on Termux; MongoDB considered for free tier.~~ **Decision: Neon (free serverless Postgres) + Knex. Live and smoke-tested.**
- [x] ~~Users schema finalization~~ **Done — real schema implemented and audited; see §9.4.** Future migrations extend it.
- [x] ~~Zone system design~~ **Done at v0.8 under the v1 model (data-driven zones, weighted single roll, capability gating, real-player-only encounters with text/loot fallback, tile-travel quests, typed salvage). Historical note (v0.17): the weighted-single-roll resolution model is superseded by §3.5 v2 (deck composition + biome-band rarity); capability gating, real-player encounters, tile travel, and typed salvage carry forward.**
- [x] ~~Auth/JWT approach~~ **Done — JWT access-only tokens (jsonwebtoken), bcryptjs cost 12, env-driven `JWT_EXPIRES_IN` (default 7d), per-route auth limiters, timing-equalized login. Client stores Bearer token in `localStorage`; refresh tokens + revocation deferred. See §9.1, §9.5.**
- [x] ~~Reserved test namespace~~ **Done — `__` reserved for infrastructure, `__uw_*` exempt only under NODE_ENV=test (fail-closed); 10-test auth suite green. See §9.5, §9.6.**
- [x] ~~Full Jest auth suite~~ **Done — 10 tests incl. reservation-rejection test; `__uw_%` sweeps; 20s hook budgets.**
- [x] ~~Remove stray `socket.io` server-lib dependency from the client package~~ **Done — removed via npm rm (15 packages); audit stayed at 0. See §9.2, §9.6.**
- [x] ~~Client auth UI~~ **Done — LoginView/RegisterView with dispatch thunks, error Alerts, password visibility toggle; session hydration via boot fetchMe; auth-aware HomeView with logout. End-to-end browser auth proven.**
- [x] ~~Route guarding + landing decision~~ **Done (v0.14) — HomeView renamed GameView; `/` IS the game wrapped in RequireAuth (fetchMe proof-of-life); logged-out → /login; undeadworld.io renders the game for valid tokens.**
- [x] ~~Authenticated chat restoration~~ **Done (v0.14) — global chat live end-to-end: JWT-bound socket handshake, ban checks, history, flag, block-with-reason, admin bans + live kicks, 90-day retention (flag-exempt). Two-browser test passed. Zone chat/whispers deferred to M6 (M1 chat pulled forward from M6 scope). See §7, §9.4b.**
- [ ] Repo layout: flat with directories (`routes/`, `db/`, `middleware/`, `socket/`, ...) — working well so far; workspace packages revisit if game-core isolation is needed (M2).

**Build queue (current):**
1. ~~Client `.gitignore` hardening~~ ✅
2. ~~GitHub secret scanning + push protection~~ ✅
3. ~~`.env.example`~~ ✅
4. ~~`/health` endpoint~~ ✅
5. ~~helmet~~ ✅
6. ~~Rate limiting~~ ✅
7. ~~Test runner (jest + cross-env)~~ ✅
8. ~~Auth/JWT~~ ✅ (v0.11 — smoke-tested: register → token → `/users/me` → login positive/negative)
9. ~~Full Jest auth suite~~ ✅ (v0.12 — 10 tests green)
10. ~~Reserved name namespace~~ ✅ (v0.12 — fail-closed design, tested)
11. ~~Delete `smoketest` row from Neon~~ ✅
12. ~~Client M1 remaining: RequireAuth guard; landing decision; authenticated chat~~ ✅ (v0.14 — all three shipped)
13. ~~CI~~ ✅ (v0.15 — both repos green)
14. **M2 begins (v2 scope):** `zones` (v2) + seeds, walk engine (§3.7), card loader + decks (§3.6), loot, inventory, leveling — XP award model question first (§12)

---

## 13. Art & Visual Assets — TODO

Style/tone to honor: dark comedy with teeth (§3) — the art should smirk without being parody.

- [ ] **Logo** — decide form first: text-only wordmark vs. icon + wordmark. Must legibly survive ~32px (favicon) and look composed large (splash, store listings).
- [ ] **Banner piece** — "Undead World" full name in custom art text or a good font. Uses: title screen backdrop, store hero image. Aspect ratio TBD (Steam capsule conventions are a useful reference even for web games).
- [ ] **Zombie avatar** — enemy portrait/icon. **Research task: proper avatar sizes** for (a) in-game UI portrait (typical 64×64–256×256 square) and (b) platform/social avatars (Discord & Google Play 512×512, Apple 1024×1024). Recommendation: create a 512×512 master, export down.
- [ ] **(Companion, optional)** Player-character avatar — needed if survivor-vs-survivor encounters (§3.5 wave/trade) ever show faces.

**Art-direction decisions to settle before producing assets:**
- [ ] Style: pixel art / comic / painterly / flat vector — must harmonize with the dark-comedy tone.
- [ ] Color mood: sickly greens/grays with red accents (genre default) vs. something more playful.
- [ ] Production route: self-made / commissioned / AI-assisted — each has different pipeline and licensing implications.

*(Client theme note: the MUI palette is set — dark post-apocalyptic, blood-red primary #8b0000, toxic-green secondary #4caf50. §13 art should harmonize with this palette. Chat UI convention established in v0.14: red = self/actions/attention, toxic green = other players, reserved red for alerts/flags.)*

---

## Appendix A — Terminology

- **Event roller** — *(superseded term, v1)* the scavenge-action random-outcome picker. Replaced by the walk engine's two-stage card selection (§3.5, §3.6).
- **Walk** — one trip along a hidden card path, from trip start to destination payoff or abort (§3.7).
- **Path** — the hidden, ordered sequence of event cards generated for a walk; server-side only, never shown ahead of time (§3.7).
- **Card (dev-only term)** — JSON event record under the repo's content/cards/ decks (§3.6). **NEVER say "cards" to players** — in UI/copy, the world presents what happens, not the deck machinery.
- **Biome band** — rarity context for card draws: wilds / rural / suburban / urban; empty rarity value = excluded from that biome (§3.6).
- **Terminal card** — the destination payoff ending a walk (§3.6, terminal family).
- **Protected / Hostile** — zone classes (§3.5): Protected = safe ground (hub actions, vault access); Hostile = walk territory with live decks.
- **Friend points** — relationship accrual between two players (§7): accrual capped; decay floored at acquaintance (never sinks below once passed); relationship score = two-ledger average; dividends = passive reward share while both are online.
- **Maimed** — *(superseded term, v0.18)* the v0.16 0-HP outcome state. Retired: below 1 health the player simply cannot move and heals via items or slow regeneration (§3.7, §5). Injuries remain the no-death consequence layer.
- **Distance debt** — cards touched on an aborted world path, converted 1:1 into extra length on the next generated path; accumulates across aborts and clears only by completing a world path (§3.7).
- **Extraction** — using the extraction item to exit a zone action entirely and relocate to a random Protected zone, penalty-free; the item is consumed and destroyed (§3.7).
- **Event zone** — time-limited zone toggled by its `active` flag; while active it appears in travel lists and its decks draw; on deactivation it vanishes and occupants relocate to a random Protected zone on next touch (§3, §3.5).
- **Authored path** — a walk whose card sequence is fixed content, bypassing deck-draw generation; only the two beginner paths use the mode today (§3, §3.7).
- **Very common** — rarity value (v0.19) reserved for genuinely ubiquitous things and event cards (§3.6).
- **Salvage materials** — the fixed, extensible crafting-input list (Wood Chunk, Plastic Piece, Scrap Metal, Fabric Strip, Adhesive, Mechanical Part, Electrical Part, Medicine — singular, v0.21) consumed by Gear and Consumables crafting (§6.1, §6.3).
- **Cooking ingredients** — the fixed, extensible cooking-input list (Egg, Fish, Meat, Milk, Cheese, Grain, Sugar, Spice, Water — singular, v0.21); cooking's separate economy (§6.1, §6.3).
- **Gear Crafting Level / Cooking Level** — slow-advancing skill tracks separate from player level, capped at 500; each level shifts tier odds along the rarity drift table (§6.3). Consumables Crafting has no level (v0.21).
- **Rarity drift table** — tier chances by skill level: Crap 38→3 funds Legendary 0→35 (0.07/level), Decent 25→5 funds Great 14→34 (0.04/level), Good flat at 23 (§6.3, v0.21).
- **Item tiers** — gear rarity ladder: Crap < Decent < Good < Great < Legendary — one ladder for all gear, crafted or dropped (§6.1, §6.3, v0.21). Consumables are tierless.
- **First Aid & Rescue** — *(superseded term, v0.21)* renamed **Consumables Crafting**.
- **General crafting** — *(superseded term, v0.21)* renamed **Gear Crafting**.
- **Gear Crafting** — slot recipes (all known from the start) that roll rarity, item level, a stat boost, and armor value or attack power at craft time (§6.3).
- **Consumables Crafting** — crafting type producing fixed items (Bandage, Splint, Cast known from the start; other recipes vendor-bought), including the Extraction Device (§6.3, §3.7).
- **Trap / Trick** — card types with one action button and an escape check (traps vs. AGI, tricks vs. WIT); failure applies an authored consequence (§3.6, v0.21).
- **Flavor damage** — card type applying an authored consequence with no check (§3.6, v0.21).
- **Check model** — success% = 10 + 60 × I + G: investment fraction I plus flat gear points G; bounds 10–90 (§3.6, v0.21).
- **Personal shop** — player-run listing of crafted items from inventory; parked system (§6.3, §12, v0.21).
- **Recipe sharing** — showing a cooking recipe from your book: once daily per pair per direction, tier above Acquaintance, same zone; the sharer earns the friendship point even if the share fizzles (§6.3, §7, v0.21).
- **Zone tier** — *(v1 term)* difficulty-band concept, superseded by the level-scaling doctrine (§4.2) and Protected/Hostile classes (§3.5).
- **Crew** — the game's guild/player-clan entity.
- **Sink** — mechanic that removes currency from the economy (repairs, taxes).
- **Salvage** — concrete crafting materials (the fixed eight-item list, §6.1) obtained from salvage-opportunity encounters and Salvage Trip terminals (§3.5, §3.6). *(v0.8's four typed-salvage classes are retired, v0.20.)*
- **Test namespace** — the `__uw_*` character-name family reserved for automated tests (§9.5); never player-claimable.
- **Flag** — player report on a chat message; accumulates for admin review; exempt from retention purges (§7).
- **Block** — per-player personal mute of another player; reason doubles as an admin investigation signal (§7).
- **Ban** — account-level access removal by an admin; enforced at REST, at socket handshake, and via live-socket kick (§7).
- **Quest** — *(superseded term, v0.23)* replaced by **request** everywhere.
- **Request** — a job taken from the Request Board in a Protected zone; completed via the **Complete Request** action in the matching Hostile zone, which generates a path to a terminal tile or interior and rewards the request on completion (§3.5).

## Appendix B — Changelog

- **0.1** — Initial GDD draft: vision, loops, world, systems, architecture, roadmap.
- **0.2** — Added Repositories section (client URL); §9 updated for real client stack (React 19, MUI, Redux Toolkit, socket.io-client); §9.2 client tree + M1 gap list; socket.io intent question logged.
- **0.3** — Added API repo URL; §9.3 API tree + gap list; chat status noted in §7; socket-auth constraint added (§9.5); M1/M6 reframed; open questions extended (module system, repo layout).
- **0.4** — Repo refresh after user pushes: `routes/users.js` stub added to tree; ESM decision recorded in §12.
- **0.5** — DB milestone: Neon Postgres + Knex chosen and live (decision logged in §12); first migration (`users`) applied; `/users` smoke-tested against cloud DB; API tree updated with `db/`, root `knexfile.mjs`; Neon console link added to header; §9.6 Termux dev-notes appendix; M1 checklist started; this changelog added.
- **0.6** — Canonical `users` schema documented from the live migration (§9.4): `character_name`, `xp_to_level`, `*_bonus` stat pairs, `armor_value`/`attack_power`, `max_energy`, string `zone` starting at `'wilderness camp'`, `caps` default 0. Secrets audit passed; `.env.example` added to API repo (§9.3, §9.5). Auth flagged as next M1 item. Doc filename unified: `UndeadWorldGDD.md` is the single source of truth.
- **0.7** — §3 Setting & World finalized: new premise (lab experiment gone wrong, national scale, dark-comedy undertone via "lucky" scare quotes, simple SimpleMMO-appropriate treatment), starter enclave set to **Wilderness Camp** (matches live schema default), "Outpost 9" placeholder retired. Zone table and bullets unchanged.
- **0.8** — **New §3.5 Zones System:** data-driven zones (`name`, `type`, four percentage chances), weighted-single-roll event resolution (four chances + quiet step), capability gating by zone type (Camp/Hub, Wilderness, Urban Ruins, Containment), encounter types incl. real-player encounters with text/loot fallback, tile-travel quest journeys (roll per tile), typed salvage (Mechanical/Electronic/Chemical/Textile) stored in `player_salvage`. Ripple edits: §6.3 typed salvage recipes; §7 zone-based player encounters; §8 tile-travel quests; §9.1/§9.4/§11 updated for `zones` + `player_salvage` tables and the now-specced event roller; §12 zone-design question closed.
- **0.9** — New §13 Art & Visual Assets TODO (logo, banner, zombie avatar + size research, style/color/production-route decisions). Build queue formalized in §12: gitignore hardening → GitHub secret scanning → auth/JWT. Client tree updated with `Header.jsx` + wired Provider. GDD migrated to a public supporting-docs repo (`undead-world-docs`) as its canonical home; this file is now version-controlled and readable directly from GitHub.
- **0.10** — Infrastructure mini-batch closed out after verification via `git ls-files`: `.env.example`, client gitignore hardening, secret scanning + push protection (all repos), `/health` endpoint (DB ping), helmet, global rate limiting (100 req/15 min via express-rate-limit), jest test runner (`cross-env NODE_OPTIONS=--experimental-vm-modules jest`, sanity test in `__tests__/`). §9.1/§9.3/§9.5/§9.6 updated to reflect live state (incl. rate-limit tiers plan, trust-proxy warning, Windows/Termux dual-environment notes, new-machine bootstrap recipe). §12 build queue items 1–7 marked done; **auth/JWT is the sole remaining M1 server item**. Project instructions updated separately in Lumo Project settings.
- **0.11** — **Auth/JWT milestone complete** (API commit `1ead1bc`, docs verified via `git log` after repeated stale fetches — lesson added to §9.6). Implemented: `middleware/auth.js` (`signToken` + `requireAuth`), `routes/auth.js` (`POST /auth/register` with validation + 409 unique-violation mapping; `POST /auth/login`), protected `GET /users/me` (explicit safe-column select, no `password_hash` leakage). Stack decisions: bcryptjs cost 12 (pure JS — Termux/Windows-safe; OWASP-comfortable), jsonwebtoken access-only tokens, env-driven `JWT_EXPIRES_IN` (default 7d; tests can shorten), login by `character_name`. Enumeration defenses: dedicated auth limiters (login 10/15 min, register 20/hr) atop global limiter; dummy-hash timing equalization; uniform `Invalid credentials` error. Client session model: Bearer token in `localStorage` for same-machine stay-logged-in (XSS tradeoff accepted at M1); refresh/revocation deferred to socket.io auth pass. §9.1/§9.3/§9.4/§9.5 updated; deps gained jsonwebtoken, bcryptjs, supertest. M1 server-side checklist fully complete; build queue head moves to client M1 gaps. Parked: full Jest auth suite, delete `smoketest` row from Neon.
- **0.12** — **Test-hardening batch.** Jest pinned to **29.7.0** after jest 30.5.2 failed config validation on Node 26/Termux (phantom "runner.js not found"; file loads cleanly under plain node — internal jest/Node-26 incompatibility; revisit only after upstream fix confirmed). Knexfile gained a `test` environment block (jest sets NODE_ENV=test by default; missing key crashed connection resolution). Test script silence hack: quoted NODE_OPTIONS with `--disable-warning=ExperimentalWarning` (vm-modules flag itself still required for jest ESM). **App/index split:** `app.js` builds/exports the Express app (dotenv imported FIRST, before middleware's import-time JWT_SECRET check), `index.js` owns listen + socket.io — enables supertest to import the app port-free. Jest hook timeouts raised to 20s (Neon scale-to-zero cold start exceeded the default 5s on hooks). **Reserved name namespace:** `__` prefix blocked for players; `__uw_*` exempt ONLY when NODE_ENV=test (fail-closed — prod can only open the door by misconfiguration); full register/login/me suite at **10 tests** including a reservation-rejection test; `beforeAll`/`afterAll` sweep `__uw_%` with 20s budgets. **Security/audit triage:** jest/nodemon glob/minimatch findings identified as dev-dep noise (rejected jest@25 "fix"); client high-severity `ws` finding (GHSA-37g9-w4hg-h9qr) **cleared via pinned `ws` override (^8.23.2)** after confirming socket.io-client was already current — client `npm audit` now reports **0 vulnerabilities**; client `.gitignore` gained `.env.*` (mode-file coverage); smoketest row deleted from Neon. **Client dependency hygiene:** stray `socket.io` server-lib removed (15 packages; audit held at 0); npm install-scripts allowlist introduced with `esbuild` approved deliberately (supply-chain review, §9.6). **Chat status:** temporarily dark — anonymous chat has no entry point post-auth until the client provides login/JWT (§7, §9.5); restoration is part of client M1. §9.1/§9.2/§9.3/§9.4/§9.5/§9.6/§12 updated; M1 server checklist finalized as fully complete + test-covered.
- **0.13** — **Client auth UI complete (end-to-end browser auth proven).** Naming convention settled: views use `*View` in `src/views/` (HomeView/LoginView/RegisterView — LycanEric preference; recorded in project instructions). New `src/theme.js`: dark post-apocalyptic MUI 9 theme (blood-red primary #8b0000, toxic-green secondary #4caf50, near-black surfaces; CssBaseline; border-radius 4). Header wordmark links home via `component={RouterLink}`. **LoginView/RegisterView** built: controlled forms → dispatch thunks → `fulfilled.match` + navigate('/'); server error strings rendered in themed Alerts; spinner-in-submit-button (double-submit guard); helperTexts mirror server validation; password visibility toggles (MUI icons from `@mui/icons-material` — NOT @mui/material; crimson `primary.main` eye). **Session hydration:** App.jsx boot effect dispatches `fetchMe` when token exists but user is null — close-tab/reopen keeps the player logged in *with* name; expired/tampered tokens cleanly demote to logged-out (client.js auto-clears on 401; slice syncs). **MUI 9 lesson:** legacy `InputProps` silently ignored — `slotProps.input` is the only channel (§9.6). **Vite cache lesson:** stale optimizer state after import errors — nuke `node_modules/.vite` (§9.6). **Domain:** undeadworld.io owned (prod URL recorded in header; apex-vs-www question added to §12). §7 chat-dark status clarified (auth flow now exists; socket-JWT binding is the remaining step). §9.2 rewritten as client M1 status board (8 done / 4 remaining: route guard, landing decision, authenticated chat, CI). §11 M1 updated. §12 client-auth question closed; build queue updated. Project instructions updated in Lumo Project settings (fetch protocol, View-naming, MUI 9, jest pin, queues).
- **0.14** — **Chat restoration + route locking: the biggest single batch yet. Diagnostics phase:** repo recon revealed the socket layer was dead in both repos (server = anonymous echo scaffold; client had zero socket code) — probes rebuilt confidence before any build: anonymous round-trip PASS, CORS-origin handshake PASS, authenticated chat round-trip PASS, garbage-token rejection PASS, two-browser end-to-end PASS. **Schema (migration 20261211120000, §9.4b):** `global_chat_messages` + `zone_chat_messages` (per-channel tables, shared column set: uuid user FK, body 280, flag trio, created_at), `user_blocks` (unique pair + optional reason as admin radar), `bans` (permanent or expiring, banned_by). Two migration lessons: helpers must live inside `up(knex)` (knex not in module scope) and all FK columns to `users` must be `uuid` (id is uuid; integer FKs fail at migrate time). **Chat backend:** `socketAuth.js` (io.use JWT handshake middleware w/ ban rejection + identity attach + registry; try/catch lesson: an async middleware that throws hangs the handshake silently — wrap everything), `chatHandler.js` (chat:send → validate → persist → broadcast; server timestamps = source of truth), `registry.js` (userId → sockets Map; kickUser for live ban enforcement), old echo/anonymous code deleted. **REST:** `/chat/messages` history (camelCase aliases for client-shape consistency — snake_case/camelCase mismatch caused two debug cycles), `/chat/messages/:id/flag` (any player), `/blocks` CRUD (idempotent upsert block with optional reason), `/admin/bans` (requireAdmin via ADMIN_UUIDS env — no schema change to users yet). **Ban enforcement is three-layered:** requireAuth ban check (403), handshake ban check, live socket kick on ban insert; client singleton detects server disconnects → clears token → /login. **Retention:** 90-day daily sweeper, flagged rows exempt (moderation evidence survives). **Client:** `socket.js` singleton (token re-read per connect, ban-kick handling, VITE_SOCKET_URL for prod; sockets connect direct to :3000, NOT through the Vite proxy — HTTP-only proxy kept simple); `ChatDrawer` (tabs Global/[Zone disabled]/[Whispers disabled], history on open, live messages, Enter-to-submit, 280 cap, autoscroll); author-name colors (red = you via `msg.userId === user.id`, toxic green = others — required the userId alias fix + sx-based color since slotProps.color rejects theme paths); per-message "..." menu: Flag + Block-with-reason Dialog; `blocksSlice` (fetch/block/unblock thunks, client-side filtering of blocked users' messages); Header redesigned (hamburger REMOVED — AccountCircle menu with WORKING logout dispatching slice logout + navigate; ChatBubble icon opens drawer). **Routing locked: `/` IS the game** — HomeView renamed `GameView` (git mv), wrapped in `RequireAuth` (fetchMe proof-of-life; no-token → Navigate /login); undeadworld.io decision recorded in header. **MUI lessons:** `ChatBubbleOutline` doesn't exist in this MUI version (suffixed variants only — icon resolution failures are greppable ground truth); Drawer `PaperProps` deprecated → `slotProps.paper`. **M6 scope pulled forward:** chat persistence/auth/moderation shipped in M1; M6 now extends channels (zone chat, whispers, crew chat). Loose ends logged (§12): ADMIN_UUIDS doc line in .env.example, `_uw_probe_tmp` sweep, chat route tests + CI design decision. Remaining M1: **CI only**.

- **0.15** — **M1 complete: CI ships on both repos — all twelve M1 cells green.** Client CI: GitHub Actions (checkout@v5, setup-node@v5, Node 26, npm ci, lint + build; badge in README). API CI: same base plus a `postgres:16` service container with runner-local creds (uw_test/uw_test_password/undead_world_test, pg_isready health-cmd) — **decision: service container OVER Neon test branch** (hermetic, zero secrets in CI; verified knexfile.mjs reads `process.env.DATABASE_URL` directly, so CI env vars work unmodified). Pipeline runs an explicit `npx knex migrate:latest --knexfile knexfile.mjs` step (migration chain from scratch — catches broken chains) before `npm test` (10 tests green). **Lint fixes surfaced by the first CI run:** malformed eslint-disable comment in RequireAuth.jsx (text after the rule name on the same line parses as another rule → "definition not found") — moved to eslint-disable-next-line, then deleted outright; unused `isAuthenticated` destructure removed from App.jsx; missing hook deps added (App.jsx + RequireAuth.jsx `[dispatch, user]`; ChatDrawer.jsx `[open, dispatch]`). **Housekeeping:** actions bumped v4→v5 both workflows (Node 20 deprecation warnings); `ADMIN_UUIDS` documented in API `.env.example`; client `.env.example` added documenting `VITE_SOCKET_URL` (defaults http://localhost:3000); CI badges in both READMEs; `_uw_probe_tmp` deleted from Neon; standing two-browser test pair designated (RecklessOne + Atreyu — deliberately normal accounts, not `__uw_`). §9.6 lessons added: CI service-container pattern (`npm ci`, pinned Node major), eslint-disable syntax gotcha, standing-test-duo convention, delivery-tool outage → pivot after first failure. §12 closes the CI-design-decision and v0.14 loose ends. **Next: M2 begins (zones table + seeds, event roller, loot, inventory, leveling).**

- **0.16** — **Paths & Walk Engine design cut (reconstructed).** *The v0.16 session froze mid-cut; this revision was rebuilt from the frozen session's surviving closing summary, the committed v0.15 baseline, and tier-1 repo evidence (API commits 544cf99 + 06de2e1: content/cards/ restructure into world/buildings/caves/combat/terminal; 9 live canonical cards; 17 reserved placeholder files). Tuning numbers lost in the freeze are re-marked [OPEN — tuning pass] throughout — none were re-invented as locked values.* §2 loop rewritten around walks: every activity (Salvage Trip / Hunt-Gather / quest travel) is a hidden card path generated and resolved by the walk engine, costing energy + thirst per card, ending at a destination payoff. §3.5 → **v2**: zones gain Protected/Hostile classes + theme manifests; the four-chance weighted-single-roll model is formally superseded by deck composition + biome-band rarity (wilds/rural/suburban/urban; empty string = excluded). NEW §3.6 **card content model**: directory tree = decks, card anatomy, two-stage eligibility/selection, no-repeat draws, all 9 canonical cards cited, content pipeline + validation rules (incl. the item/type grant-key wart and the never-say-cards player-language rule). NEW §3.7 **walk engine**: path generation, hidden paths, per-card energy+thirst costs, abort/extraction economics, thirst soft-cap model, dual health/energy gate, 0-HP maimed flow (no death), bleed/arm/leg/armor injuries + medical treatment, walk_states persistence + resume, visited-dead rule. NEW §3.8 **interiors**: templates + entrance-card pins, residential vs commercial deck composition, building-linear vs cave-branching structure, unified resume/visited-dead. §4.2: soft caps removed; level-scaling doctrine in (every zone relevant for every player). §5 → **combat v2**: deterministic STR−DEF damage with miss chance, power attacks, equipped-item heals, injuries, no-death/maimed flow; v1 specials (Spitter et al.) superseded pending family stat blocks. §6: inventory ~2k / vault ~20k accessible in all Protected zones, stacking rules, water + medical crafting, market collect-at-market. §7: Interact modal + proximity actions, friend-point economy (caps, decay floor, two-ledger average, dividends — glosses provisional), social points → cosmetics only, reactions concept. §9: walk engine designated THE pure game-logic module; planned tables extended (walk_states, cards/templates mirror question, friend ledgers, zone-presence registry). §11/§12: M2 queue re-scoped to v2; XP award model logged as the HIGH-PRIORITY head of the open-questions board; deferred specs enumerated. Appendix A gains walk/path/card/biome/terminal/class/friend-points/maimed terms + the never-say-cards note.

- **0.17** — **Cleanup cut: freeze rulings ratified + v1-ghost sweep (single-chunk delivery).** Session rulings from the freeze-reconstruction review: (1) power attack = renamed v1 heavy attack (doc lineage stands); (2) vault access = all Protected-class zones (confirmed); (3) friend points RESTATED — scale runs unknown → bestie faces (tier names are creative content, authored later); decay floor = acquaintance — once a friendship passes acquaintance it can never decay below it (once you know someone, you can't unknow them; the floor is the value acquaintance maps to); two-ledger average confirmed — the relationship score is the average of the two per-direction ledgers, and both players must participate to keep the friendship strong; dividends = passive reward share — while both players are online, a share of any XP/caps earned by one is awarded to the other at no cost to the earner, keyed to the relationship average (first tier ~5% — rates `[OPEN — tuning pass]`); (4) block/parry DEAD — the combat v2 action set is exactly attack / power attack / use item / abort; in-combat abort renders as flee (button label = creative content); (5) grant key normalized to `item` — fixed in code, doc follows repo; (6) "quiet" dropped as design vocabulary — no designed quiet mechanic exists; flavor-only and flavor+item cards are the only designed non-interactivity; (7) level-scaling wins the §3-vs-§4.2 clash — §3's "deeper zone raises enemy difficulty" cut; enemy difficulty rides player level only, deeper zones differ by deck composition and loot rarity; (8) fight moves to M3 — M2 exit criteria = walk, loot, gear up; (9) M2 path generation excludes the combat decks entirely until the M3 battle engine lands. Mechanical v1-ghost sweep: §8 encounter-wheel → deck draws; §11 M3 flee/death → maimed flow; §11 M4 zone flavor text pools → card decks (§3.6); §6.1 "restore stamina" ghost → water as the thirst-quench supply; §12 zone-system checkbox annotated as historical v1 (weighted-single-roll superseded by deck composition + biome rarity); block/parry+flee pruned from §12 deferred specs (resolved) and maimed-flow internals added; Appendix A zone-tier marked v1-superseded; typos fixed (§3.7 ";thirst" spacing; §5.2 dash). Schema-gap log (§9.4): thirst columns + `player_injuries` flagged as planned-table gaps `[OPEN — spec pass]`. §3.7 gains the M2 combat-deck-exclusion note; §5 action list gains abort explicitly.

- **0.18** — **Mechanics cut: XP award model + walk-engine mechanics settled (three-chunk delivery).** Session rulings, held in chat until this cut: §3.7 gains **universal actions** — exactly Continue down path + Abort; all other item use goes through the inventory (drinking, eating, treating injuries), and a use-item button exists only in combat (§5); items never cause thirst, new cards and card actions do. **Thirst↔energy coupling** replaces the v0.16 soft-cap pressure-gauge model: thirst is a percentage that throttles how much max energy is accessible (~50% thirst → ~75% performance; ~25% → ~25% access; exact curve `[OPEN — tuning pass]`); the zero-thirst-floor question is superseded. **Regen interplay:** health regen rides the energy-regen clock; regen that would land while energy sits at its (thirst-limited) soft cap disappears. **Abort / distance debt / extraction** replace the v0.16 extraction-cost economics: abort is free, confirmed by popup, cancels the zone action but keeps the player in-zone keeping all loot; cards touched convert 1:1 to distance debt that lengthens the next path, accumulates, and clears only by completing a world path; debt cards are fresh draws paying full touch XP; interior aborts return to the entrance penalty-free with no-reward/no-event resume on re-entry; extraction (inventory item, consumed) relocates to a random Protected zone penalty-free; both cost zero energy/thirst; mid-combat extraction pays no combat XP. **Maimed flow retired:** 0 HP simply immobilizes (moving needs ≥1 health + energy); self-heal or slow regen — no special state, no timers (Appendix A term dropped). **Injuries v2:** players get bleed (HP loss per combat turn / per card touched outside combat), arm and leg injuries at sprain/break severity (arm −25%/−50% STR; leg +25%/+50% energy costs); enemies get bleed, arm, and armor-damage stages (damaged = armor adds 75% of defense, broken = 50%); flavor/flavor_loot cards can also injure. **Visited-dead span ruled: fresh every walk** — within-walk no-redraw/no-repay/no-retrigger stands, across walks everything resets. §4.2 gains the **XP award model** (HIGH-PRIORITY §12 question closed): XP for first card touch per path (bad outcomes included), every combat fought win or lose, path/cave/building/terminal completion (stacks with touch XP), crafting, quest turn-in, item breakdown, and healing (including combat item use that heals); no XP for card actions, eating/drinking, flee/abort/extract, or social actions (friend points instead, §7). §5 items 4–5 updated to match (injury families; no-death line rewritten). §6.3 gains **ruled medical treatments**: splint cures sprains, cast cures breaks, bandage cures bleeding, first aid kit heals a % of health; buyable expensive or craftable — first locked recipe **Bandage = Fabric Scrap ×1 + Glue ×1 + Medical Supplies ×2**; Protected-zone medical facilities heal instantly. §9.4: thirst + `player_injuries` gaps spec-resolved `[OPEN — migration design]`; **distance-debt tracking logged as a new schema gap**. Appendix A gains **Distance debt** and **Extraction** terms. §12: XP model + universal actions closed; zero-thirst floor, armor-%, visited-dead span, maimed internals resolved; new question logged — **quest-trip abort × distance debt** [ruling pending]; tuning backlog extended (thirst curve, XP amounts, injury odds, first-aid %, abort-popup copy). Chunk-1 correction folded in (medical-facility "free" claim scrubbed — never ruled). **M2 build unblocked.**

- **0.20** — **Crafting redesign + full repo verification (two-chunk delivery).** All three repos pulled via the GitHub connector (fresh authenticated reads — the first connector-verified pass; commit histories, migrations, routes, and every authored card JSON checked against the GDD). **Crafting redesign (session rulings):** typed salvage (v0.8's Mechanical/Electronic/Chemical/Textile) RETIRED — concrete **salvage materials** now form a fixed eight-item list (Wood Chunk, Plastic Piece, Scrap Metal, Fabric Strips, Adhesive, Mechanical Parts, Electrical Parts, Medical Supplies; §6.1), with **cooking ingredients** as a separate nine-item list (Eggs, Fish, Meat, Milk, Cheese, Grains, Sugar, Spices, Water) — the two input economies never cross. **Three crafting types (§6.3):** General (gear recipes per slot — Helmet/Gloves/Armor/Pants/Boots/Trinket/Weapon — each rolling a random item matching the slot; tier ladder Crap < Decent < Good < Great < Legendary), **First Aid & Rescue** (fixed-product recipes: Bandage, Splint, Cast, Health Kit, Extraction Device — rescue folded into first aid since the §3.7 extraction item is craftable from medical-ish materials; no tiers, no rarity rolls), and Cooking (energy-restoring food, some with timed stat buffs; many recipes by design). **Skill levels:** Crafting Level and Cooking Level tracked separately from player level, advancing much slower; each level adds Legendary-outcome chance (0% start, tiny increments, hard cap) while Crap-tier chance falls. Guild Level arrives with crews. **Recipe discovery:** one starter cooking recipe each; recipes spread via flavor_loot cards, building rooms, and once-per-day-per-person recipe-book sharing (random unknown recipe transferred; friendship point awarded either way; requires same Protected zone or a world-path player encounter). **Constants doctrine:** both repos carry a constants file (item keys, tiers, categories, slots); content JSON references canonical keys validated against the constants list — display names live only in the item catalog. **Recipes are content files** (`content/recipes/`), same doctrine as cards/zones. The v0.16 water-crafting line is retired (water is a cooking ingredient, not a crafted product). §6.1 armor slots gain hands (gloves). **Repo-verification ripples (all cards/migrations/routes confirmed matching the GDD; deltas documented):** `content/templates/` location + emptiness noted (§3.6, §3.8); combat `drops` vs `grant` field-name coexistence documented; terminal `grant.bonus` bonus haul documented; `buildings/` flat-directory naming documented; `events/` deck family flagged as planned-not-yet-authored; live card grants still carry legacy item display strings (item-key migration pending — including "Wire", which has no slot in the new material list, ruling pending). §3.5 resource-encounter line rewritten; §9.4 `player_salvage` storage form reopened [spec pass]; §11 M5 deliverable rewritten; §12 tuning + crafting open-spec backlog extended; Appendix A gains Salvage materials / Cooking ingredients / Crafting & Cooking Level / Item tiers / First Aid & Rescue / Recipe discovery terms and rewrites Salvage. Held-in-chat TODOs recorded: item-key migration, naming normalization, `content/recipes/` scaffolds, `content/zones/` authoring, skill-level columns + recipe-known tracking storage (migration design), recipe-share bookkeeping.

- **0.19** — **Setting & world cut (three-chunk delivery).** §3 rewritten, six items reviewed one at a time: (1) **Onboarding** — spawn popup = premise recap + amnesia wake-up line ("...Running, screaming, sharp pain, fear, darkness, silence..."; final copy creative content); scraped-up state is popup flavor only; **no starter kit** — beginner paths hand items via flavor_loot/resource cards; sequenced button reveal (Hunt/Gather → Salvage Run → Change Zone, prior buttons greying out); both beginner paths **fully authored** (~4 cards + authored terminal) — a new authored-sequence generation mode in the walk engine; departure popup shows **exactly one protected zone**; tutorial-goodbye popup on arrival (carries the "lucky ones / scraping by one run at a time" sentiment). (2) **Wilderness Camp = one-way newbie holding zone** — shared but must feel empty: no player-encounter cards, other newbies fully invisible, no chat (brand-new characters are chat-gated globally, §7); leaving ends access forever, camp never appears in zone lists again (dev/tester aside, maybe). (3) **No zone gates** — all zones open to all players post-onboarding; no level thresholds, no clearance quests; level-scaling doctrine carries balance (§4.2). (4) **Event zones** — time-limited zones with an `active` boolean; deactivated zones vanish from travel lists, occupants relocated to a random Protected zone on next touch, penalty-free, nothing fancy. (5) **Event content model** — `event` is a fifth biome band with identical mechanics; new rarity value **`very common`** (rarely used — ubiquitous things + event cards); new `content/cards/events/` family (`holidays.json` + `special.json`) pulled into world decks when band/zone eligibility fits — event terminals/entrances/buildings make the whole game feel the event; **dual-use allowed** (event band + standard bands on one card) so event content appears outside event zones too. (6) **Travel** — "deeper zone" language dead: no tiers, no ladder; zones are biome combos chosen **by activity** (urban = salvage-rich/squirrel-hunting; wilds = richer hunting); **changing zones = a normal generated world path**; deck source: leaving Hostile → departure zone's deck, leaving Protected → destination zone's deck; standard world-path abort applies. (7) **Zone descriptions** — brief blurb + biome bands surfaced in the zone picker; **zones authored as `content/zones/` JSON** (protected/hostile/holidays/special files), JSON is truth, `zones` DB table becomes a generated mirror if built. Ripples: §2 trip list (tutorial + zone-travel trips); §3.5 — data model rows (`biomes`, `active`, `description`), event-active eligibility condition, camp encounter exclusion, class-level action rules (Protected zones: no world actions, services only; Change Zone in both classes; shared market+vault across Protected zones; per-zone shops/population/zone chat), zones-as-JSON data ripple; §3.6 — events/ deck family + naming-care note (card `event` field ≠ `events/` family), event band table row, very common rarity, validator enum update; §3.7 — authored-path mode + zone-travel path rules; §7 — chat level-gate for brand-new characters + per-zone zone chat note; §9.4 — `zones` folded into the cards/templates DB-mirroring question (never hand-seeded); §11 — M2 deliverable (content-zones + authored beginner paths, seeds cut) + M4 deliverable (tier/travel-gate language removed); §12 — tuning backlog extended (chat threshold) + event/onboarding creative backlog line; Appendix A — Event zone, Authored path, Very common terms. Implementation note in §3 trimmed: string `zone` storage stands, zone_tier hedge deleted (no tier concept). Typo "they they" fixed via rewrite.
- **0.22** — **Client UI base view (direct edit, approved by LycanEric).** Layout session on the design canvas: mobile-first bottom-tab direction chosen as the guide; **"lycaneric's mashup" saved as the base example view** — header / status bar / tabs persistent, only the middle section changes per view (new §9.2b with wireframe). Header = chat (new-message blue dot) + notifications bell (notifications open a separate view in the chat drawer); profile icon removed. Status bar: Health and Energy show current/cap/max; Thirst; Experience + Level; condition chips (active only, icon/art, tap for details, 3×2 max set, Fracture/Sprain + limb icons, colors). Tabs Explore / Backpack / Craft / Social / Profile (gear → settings → logout). No-duplicate-buttons rule. Explore (Protected): class-colored tappable zone name + info popup, Travel button, ACTIONS (Visit Shops, Browse Market, Access Vaults, Seek Treatment, with subtext), Survivors Nearby strip (social-score order, friendship-tier rings, guild badge, purple names when sick). §3.7: arm/leg stacking rule; Sick, Infection, Concussion added as conditions (mechanics open); traps/tricks/flavor_damage can deal damage, injuries and illness. §7: friendship tiers Strangers → Acquaintances → Friends → Besties → BFFs Forever (supersedes "unknown … bestie faces"); Social view tabs Near Me / Friends / Guild / Social Score. §12: chip-area-when-empty, Infection/Concussion specs, illness concept (not ruled), Guild-vs-Crew + guild vaults.
- **0.21** — **Gear crafting, recipe acquisition & trap/trick check model (direct edit — no patch scripts, approved by LycanEric).** Rulings from the post-v0.20 design session (Lumo handoff), each confirmed with LycanEric before this cut: (1) **Naming** — no plural machinery; constants = key + display only; quantities render "4 x Electrical Part"; salvage list singular (Wood Chunk, Plastic Piece, Scrap Metal, Fabric Strip, Adhesive, Mechanical Part, Electrical Part, Medicine) with keys `wood_chunk` … `medicine`; Medical Supplies → **Medicine**; cooking ingredients singular too (Egg, Grain, Spice). (2) **Wire retired** — no mapping; LycanEric strips live grants. (3) **Rarity drift table** — L0 38/25/23/14/0 → L500 3/5/23/34/35, Crap funds Legendary (0.07/level), Decent funds Great (0.04/level), Good flat; level cap 500; supersedes the v0.20 Legendary-increment/hard-cap model. (4) **Type renames** — General → **Gear Crafting**, First Aid & Rescue → **Consumables Crafting**; Gear + Consumables share the salvage materials, Cooking keeps ingredients; Consumables has **no level** (levels = Gear Crafting + Cooking). (5) **Gear crafting** — recipe = slot + per-slot fixed material cost (gloves/boots cheaper); random template for the slot; roll order rarity → item level relative to player level → one random stat gets the rarity-ladder % of base (0/5/10/15/20) → armor value (armor slots) or **attack power** (weapons; adds to damage with STR); rolled values saved per item; craft output sellable, listable in **personal shops** (new, parked), or scrappable (~20%). Slot "Armor" → **Chest**. (6) **Recipe gates dead**; acquisition: all gear recipes known; consumables Bandage/Splint/Cast known, the rest **vendor-bought for caps**; one starter cooking recipe, other cooking recipes find (flavor_loot, building rooms) or share only. (7) **Recipe sharing** — cooking only; random recipe the recipient lacks; once daily per pair per direction; tier strictly above Acquaintance; same zone (waving likewise; whispers anywhere); sharer earns the point; fizzle consumes the slot and keeps the point. (8) **New card types** `trap` / `trick` / `flavor_damage` — full event types under `content/cards/world/`, standard rarity pipeline; flavor_damage has no check; injuries from plain flavor/flavor_loot cards move to flavor_damage. (9) **Check model** success% = 10 + 60 × I + G, I = (stat − starting stat)/(P × level), G flat ladder points; bounds 10–90 by construction. (10) **AGI** — player AGI makes enemies miss more and helps the player hit moving targets; only player AGI is used. (11) **Gear ladder** — Crap/Decent/Good/Great/Legendary replaces Common/Uncommon/Rare/Epic/Legendary for all gear; ladder applies as % of base stat for combat, as flat points for checks. Ripples: §3.5 encounter types; §3.6 anatomy, payload rows, new-types note, check-model subsection, Wire migration note, validator; §3.7 extraction + injury acquisition; §4.1 AGI/WIT; §4.2 crafting XP wording; §5 AGI + attack power; §6.1 ladder, slot wording, both material lists; §6.3 rewritten; §7 proximity rule; §11 M5 row; §12 board (new: personal shops, gear aggregation, trap payload schema, moving targets, cooking walkthrough; tuning backlog extended; resolved crafting specs struck); Appendix A terms. Still open: gear-term aggregation, cooking walkthrough, low-level check noise, P, all tuning ranges, quest-trip abort × distance debt, starting stats 1 vs 5.
- **0.23** — **Chat drawer, notifications, hostile zone view & requests (direct edit, approved by LycanEric).** Canvas session rulings: **§7** gains the chat drawer spec — full screen on phone; tabs Global / Zone / Guild / Whisper with unread dots; sender portraits with friendship rings, guild badges (not in Guild chat) and a green online dot after the name; tap name/avatar → compact options menu, Flag acts on that specific message; Block asks for a free-text reason; display windows (Global rolling 24 h, Zone since entry and cleared only by traveling out, Guild and Whispers one week, newest 100 per channel); Whisper tab list + pinned conversation card; UTC server stamps shown in local time with a weekday prefix when not today; **retention cut from 90 days to one week** with a daily cleanup, flagged messages kept until admins deal with them (§9.4b noted — code change pending). **Notifications** view: Swipe to clear (deletes) + Clear All, no unread dot (highlighted rows until viewed), last 100 kept, player/market/condition icons. **§9.2b:** base view renamed "protected zone view"; Protected zones add **Check Request Board — Help out a local**; new **hostile zone view** (Salvage Trip / Hunt and Gather / Complete Request with LycanEric's subtexts; Friends and Guildies Nearby strip — Friends tier and up plus guildmates); **zone info popup** (description, Biomes tags, Survivors Nearby count; mock zone Schitt's Sluegh); guild badge on every possible guildmate avatar. **"Quest" retired → "request" everywhere** (§2, §3.5 request travel + request flow, §3.7, §4.2, §8, §9.4, §11, §12); Appendix A adds Request. §12 adds chat-drawer open items, Hunt-Gather naming check, and the retention code change.
