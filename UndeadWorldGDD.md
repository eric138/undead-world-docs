# Game Design Document — *Undead World*

**Version:** 0.15
**Genre:** Text-based MMORPG (browser, PVE/PVP hybrid, progression-driven)
**Inspiration:** SimpleMMO
**Tech Stack:** JavaScript — Node.js + Express backend, React frontend
**Status:** Pre-production (M1 COMPLETE — all twelve cells; CI green on both repos; next: M2 planning)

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
4. **Social survival** — factions/guilds, trading, PvP, cooperative world events.

---

## 2. Core Gameplay Loop

The heartbeat of the game is the **event loop**, modeled on SimpleMMO's "travel" mechanic:

1. Player clicks **SCAVENGE** (or similar action button).
2. Server rolls a random event based on zone danger level and player state:
   - **Combat encounter** — zombie attack → turn-based battle screen
   - **Loot discovery** — item found (gear, consumables, currency, junk)
   - **Environment event** — flavor text, small stat/faction XP, minor hazard
   - **Rare event** — elite zombie, cache, trader, quest hook
3. Player resolves the event (fight, flee, equip, ignore).
4. Cooldown prevents infinite spam (stamina/energy system).
5. Repeat. Loot → gear up → push deeper into harder zones → repeat.

**Secondary loops:**

- **Session loop:** spend energy scavenging → craft/repair → check market → log off.
- **Weekly loop:** guild objectives, world events, leaderboard resets, arena season.
- **Long-term loop:** prestige/rebirth system, endgame zones, mastery achievements.

---

## 3. Setting & World

**Premise:** Some time ago, a lab experiment went horribly wrong, creating an uncontrollable virus, causing the dead to walk the earth. State governments and pharma companies all promised solutions but a solution never arrived. Society collapsed, survivors holed up in fortified camps around the nation, while the infected roam everywhere in between. You're one of the "lucky" ones — a survivor in a Wilderness Camp, scraping by one scavenging run at a time.

**Player start:** Players begin at **Wilderness Camp** with nothing. First 30 minutes: tutorial scavenging in the safe outskirts, first zombie kill, first gear drop, first level.

*Implementation note:* the `users` table currently stores `zone` as a string (start value: `'wilderness camp'`). Numeric `zone_tier` gating may still be layered on later (see §9.4) — naming pass pending (§12).

- **Zone unlock:** gated by player level and/or a clearance quest.
- **Travel:** choosing a deeper zone raises loot quality and enemy difficulty.
- **Atmosphere:** each zone gets a flavor-text pool written to reinforce dread and scarcity.

---

## 3.5 Zones System (v1)

Zones are *places* with personalities, not just a difficulty ladder. Each zone is a data record that parameterizes the event roller (§2) and gates available actions.

### Zone data model

| Attribute | Type | Notes |
|---|---|---|
| `name` | string | e.g. "Wilderness Camp" |
| `type` | enum | dictates available actions (see capability gating) |
| `combat_chance` | int % | zombies, bandits |
| `player_chance` | int % | wave, trade, message |
| `salvage_chance` | int % | broken-down car, discarded laptop → typed salvage |
| `text_loot_chance` | int % | flavor text or a random-ish item |

Constraint: the four chances sum ≤ 100. The remainder is the "quiet step" (nothing happens).

### Resolution model — weighted single roll

On each SCAVENGE/action, the four chances act as weights; the roller picks **exactly one** outcome (or "nothing happens" for the remainder). Tuning any zone is a data change, zero code. Enemy difficulty within a combat encounter scales off the zone's tier/level data (kept separate from these chances).

### Encounter types

- **Combat** — zombies or bandits → §5 battle flow.
- **Player encounter** — real online players in the same zone only. Enablers: wave, trade, message. **Fallback: if no players are present in the zone, the roll falls back to the text/loot outcome.**
- **Salvage opportunity** — flavor-framed discovery (broken-down car, discarded laptop, etc.) yielding **typed salvage**: a small set of categories (e.g. Mechanical, Electronic, Chemical, Textile — names tunable) that recipes (§6.3) demand specifically.
- **Text/Loot** — flavor text or a random-ish item grant.

### Capability gating by zone type

`type` controls what actions exist in the zone. Working set (extensible enum):

- **Camp / Hub** — quests, shops, markets, crafting, banking. Safe or near-safe.
- **Wilderness** — scavenge/travel only; no shops or crafting.
- **Urban Ruins** — questing + scavenge; no shops, no crafting.
- **Containment** — shops and markets available; **no questing**. High-risk trade hubs.

The client renders/hides action buttons based on the zone's type; the server validates capability on every request (server-authoritative, per §9.5).

### Quest travel (tiles)

Quests send the player through **X random tiles** until reaching the destination tile(s) — a building. **Each tile rolls the zone's encounter wheel** (dangerous journeys reuse the same roller). On arrival: enter the building (interior event/objective) or return to the zone hub for turn-in. Tile count per quest is quest data, tunable for pacing.

### Data model ripple (new tables/columns)

- `zones` — the table above (+ tier/level-gating data, flavor-text pool reference).
- `users.zone` stays a string name → joins to `zones.name` (or migrate to FK later; naming pass pending).
- Salvage: stored in a `player_salvage` table (one row per type per player) rather than columns on `users` — keeps `users` clean and extends without migrations.
- Quest system (M4): `quests`, `quest_progress` gain tile-position state (`tiles_remaining` / `current_tile`).

---

## 4. Character & Progression

### 4.1 Core stats

- **Strength (STR)** — melee damage, carry capacity
- **Agility (AGI)** — evasion, flee success, initiative
- **Toughness (TOU)** — max HP, damage reduction
- **Wits (WIT)** — crit chance, loot quality, crafting speed

Players gain **stat points** on level-up and allocate freely (build variety: tank, glass-cannon, scrapper, etc.).

*Implementation note:* every combat stat in the live schema carries a paired `*_bonus` column (e.g. `strength` + `strength_bonus`, `armor_value` + `armor_value_bonus`, `attack_power` + `attack_power_bonus`) — base value from allocation, bonus value from gear/buffs. Combat math (§5) will use base + bonus as the effective value.

### 4.2 Levels & XP

- XP from kills, quests, and events.
- Level curve tuned like SimpleMMO: fast early levels, steep tail.
- Soft caps per zone tier so players outgrow content gradually.
- Live schema includes `xp_to_level` (current threshold) alongside `xp` — leveling logic updates both on level-up.

### 4.3 Prestige / Rebirth (stretch)

- At max level, "restart" at level 1 keeping a permanent perk token.
- Longer-term retention mechanic — decide scope in Phase 2.

### 4.4 Achievements

- Kill milestones, loot rarity collections, zone clears, social actions (trades, guild contributions). Grant cosmetic titles first; keep power rewards minimal to avoid pay-to-win feel.

---

## 5. Combat System (Turn-Based, Text-Driven)

Modeled on SimpleMMO's battle flow:

1. **Encounter:** server picks enemy (stats scaled to zone + random variance).
2. **Round resolution:** player picks an action → server resolves both sides → round-by-round text log ("You swing the crowbar — hit! 34 damage. The Runner lunges — you evade.").
3. **Player actions:**
   - **Attack** (weapon-dependent: blunt, blade, firearm)
   - **Heavy attack** (higher damage, stamina cost, telegraphed)
   - **Block/Parry** (reduces incoming damage; timing-based payoff vs. enemy telegraphs)
   - **Use item** (medkit, grenade, stim)
   - **Flee** (success chance vs. AGI + enemy speed; failure = free enemy hit)
4. **Enemy variety** via stat templates + special abilities:
   - *Spitter:* ranged, ignores block
   - *Brute:* high HP, heavy hits, slow
   - *Runner:* fast, flees-block penalty
   - *Alpha:* buffs nearby enemies (group encounters, later)
5. **Death penalty:** brief respawn timer at enclave; small durability loss on gear. Avoid punishing XP loss — keep it friendly, SimpleMMO-style.

---

## 6. Items, Gear & Economy

### 6.1 Item categories

- **Weapons:** tiers 1–6 (zip ties and pipes → machetes → tactical rifles). Rarity: Common / Uncommon / Rare / Epic / Legendary with stat rolls.
- **Armor:** slots — head, chest, legs, boots, trinket.
- **Consumables:** food/water (restore stamina), medkits, grenades, ammo.
- **Materials/junk:** crafting inputs; junk doubles as vendor trash.
- **Cosmetics/titles:** no stat impact (potential monetization later — ethical F2P model).

### 6.2 Inventory

- Grid/list UI, weight or slot cap influenced by STR.
- Equip, scrap, sell, or trade.

### 6.3 Crafting & repair

- Craft gear from materials at outpost workbench; recipes unlock by level/WIT.
- Recipes demand **typed salvage** (see §3.5) in specific quantities.
- Gear durability decays with use; repair costs currency (materials sink).

### 6.4 Economy

- **Currencies:** Caps (main), maybe a premium token deferred to Phase 3.
- **Player market:** listing/auction house with tax (currency sink).
- **Sinks:** repairs, crafting fees, market tax, consumables.
- Anti-RMT basics: trade logging, listing caps at launch.

---

## 7. Social Systems

- **Guilds/Factions ("Crews"):** shared chat, crew bank, crew perks, territory-free at launch (avoid feature bloat).
- **Chat channels:** global, trade, crew. Moderate with profanity filter + report tools.
  - **Status: GLOBAL CHAT IS LIVE** (v0.14) — JWT-bound sockets end-to-end (§9.5), history + live messages, player flagging, per-player blocks, admin bans with live kicks. **Zone chat and whispers are designed but deferred:** the drawer renders Global / Zone / Whispers tabs (Zone + Whispers disabled placeholders); `zone_chat_messages` table already exists in the schema; a `whisper`-family table arrives with the whisper feature. Trade/crew channels come with their owning systems (markets, crews).
  - **Moderation model** (three distinct mechanisms, all live at M1 scale):
    - **Flag** — any player can flag any message (`POST /chat/messages/:id/flag`); flags accumulate in `chat_messages.flagged` for admin review. No unflag route yet — admin tooling is M7 scope. Flags are also exempt from chat retention purges (evidence survives the 90-day window).
    - **Block** — personal mute; per-player, unilateral, no permission needed (`user_blocks` table, reason optional, doubles as an admin investigation signal: "who's getting blocked and why"). Client-side enforcement: block list fetched into `blocksSlice`, blocked users' messages filtered from the drawer. Server-side enforcement becomes mandatory when whispers arrive (silent-failure semantics for the blocked sender).
    - **Ban** — account-level access removal, admin-only (`POST /admin/bans`, `requireAdmin` via `ADMIN_UUIDS` env var). Enforcement is three-layered: ban check in `requireAuth` (403 on every authenticated REST call), ban check in the socket handshake middleware, and an immediate live kick of all the banned user's connected sockets via the connection registry. The client socket singleton detects server-initiated disconnects (`io server disconnect`), clears the token, and dumps the user at `/login`. Banned users cannot post anywhere; JWT statelessness means "deactivation" is simulated by query checks rather than token revocation (revisit `token_version`-style revocation only if non-ban logout-everywhere semantics are ever needed).
- **Player encounters (zone-based):** see §3.5 — real players in the same zone; wave/trade/message; falls back to text/loot when the zone is empty. *(This supersedes "virtual survivor" ideas — the world's player density is whatever it is, honestly.)*
- **PvP Arena:** opt-in 1v1 ladder with seasons and rankings; no loot-drop PvP at launch (toxicity control).
- **Leaderboards:** XP, kills, arena rating, rarest loot.
- **World events (Phase 3):** server-wide horde invasions — collective kill-goal events with reward tiers. Strong retention driver; ship after core is stable.

---

## 8. Quests & Narrative Content

- **Tutorial chain** (~10 guided steps).
- **Repeatable missions:** bounty board (kill N of X, collect N of Y) — cheap content with high reuse.
- **Tile-travel quests:** per §3.5 — travel X random tiles through the zone (each tile rolls the encounter wheel) to a destination building; enter it or return to the hub for turn-in.
- **Story arcs:** zone-clearing quest lines unlocking each tier; short lore drops as reward text.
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
- **Game logic layer (planned):** pure, unit-testable module (event roller — now fully specced per §3.5 — combat resolver, loot tables) — separate from Express route handlers. Decision pending: keep flat repo with growing directories (`routes/`, `db/`, `middleware/`, `socket/`, `services/`) vs. npm-workspace packages.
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
- Planned tables now include: `zones`, `player_salvage` (§3.5); plus `items`, `player_items`, `battles`, `market_listings`, `guilds`, `guild_members`, `quests`, `quest_progress`, `achievements`, `leaderboard_snapshots`, and the whisper-family chat table (when whispers ship).

### 9.4b Chat & moderation schema (implemented, migration 20261211120000)

Shared message-column set (identical on both chat tables): `id` (bigserial PK — the one table family that could grow large), `user_id` (uuid FK → users, cascade), `body` (varchar 280), `flagged` (bool, default false), `flagged_at`, `flagged_by` (uuid FK, nullable, first-reporter semantics), `created_at` (timestamptz, now()).

| Table | Extra columns | Indexes |
|---|---|---|
| `global_chat_messages` | — (table *is* the channel) | `(created_at)` |
| `zone_chat_messages` | `zone` varchar(255) not null (denormalized string matching `users.zone`; stays denormalized so zone renames don't orphan history) | `(zone, created_at)` |
| `user_blocks` | `blocker_id` uuid FK, `blocked_id` uuid FK, `reason` varchar(280) nullable (admin investigation signal), `created_at` | unique `(blocker_id, blocked_id)` |
| `bans` | `user_id` uuid FK, `reason` varchar(280) not null, `banned_by` uuid FK nullable, `banned_at` timestamptz, `expires_at` timestamptz nullable (null = permanent) | `(user_id)` |

- **Whisper table intentionally deferred** — arrives with the whisper feature (§7), not stubbed now.
- **Retention:** daily sweeper deletes non-flagged chat rows older than 90 days from both chat tables; flagged rows are exempt (moderation evidence survives). 90-day window chosen for forensic value at negligible storage cost (chat rows ~200 bytes; the free-tier 1 GB is nowhere near threatened at M1-scale volume).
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
| **M2 — Core loop** | `zones` table + seeds, **event roller** (weighted single roll per §3.5), loot drops, inventory, equip, leveling/stats | A player can farm and gear up end-to-end |
| **M3 — Combat** | Turn-based battle engine, 4 enemy templates, item use, flee/death | Battles are winnable, losable, and logged |
| **M4 — World** | 3 zone tiers, travel gating, zone flavor text pools, **tile-travel quests** (§3.5) | Meaningful progression for ~5 hours of play |
| **M5 — Economy** | Crafting (typed salvage consumption), durability/repair, player market, currency sinks | Closed-loop economy; no infinite-money exploits |
| **M6 — Social** | Crews, **zone chat + whispers** (channels extended from the live v0.14 chat stack — persistence, auth, moderation infra already shipped), player encounters (wave/trade/message per §3.5), first leaderboard | Friends can group up and compete |
| **M7 — Polish & beta** | Arena PvP, tutorials, achievements, moderation tooling (flag review queue, unflag, ban UI), balance pass | Public beta with retention instrumentation |

*Note: global chat shipped live in v0.14 (JWT-bound sockets, history, flags, blocks, bans, retention) — M6 now extends the channel structure (zone chat, whispers, crew chat) rather than building chat from scratch.*

---

## 12. Open Questions / TODO

- [ ] Energy/cooldown numbers: how many actions per hour is the target? *(live schema starts at 10/max 10 — tune)*
- [ ] Starting stats default to 1 (live schema) vs. original draft's 5 — confirm intended starting build before M2.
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
- [x] ~~Zone system design~~ **Done — §3.5: data-driven zones, weighted single roll, capability gating, real-player-only encounters with text/loot fallback, tile-travel quests, typed salvage.**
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
14. **M2 begins:** `zones` table + seeds, event roller (weighted single roll, §3.5), loot, inventory, leveling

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

- **Event roller** — server module that picks a random outcome for a scavenge action (weighted single roll over zone chances, §3.5).
- **Zone tier** — difficulty band of the world map.
- **Crew** — the game's guild/player-clan entity.
- **Sink** — mechanic that removes currency from the economy (repairs, taxes).
- **Salvage** — typed crafting resource obtained from salvage-opportunity encounters (§3.5).
- **Test namespace** — the `__uw_*` character-name family reserved for automated tests (§9.5); never player-claimable.
- **Flag** — player report on a chat message; accumulates for admin review; exempt from retention purges (§7).
- **Block** — per-player personal mute of another player; reason doubles as an admin investigation signal (§7).
- **Ban** — account-level access removal by an admin; enforced at REST, at socket handshake, and via live-socket kick (§7).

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
