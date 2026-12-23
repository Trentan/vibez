<p align="center">
  <img src="./assets/vibez-v-beacon.jpg" alt="Vibez V-Beacon Icon" width="170" />
  &nbsp;&nbsp;
  <img src="./assets/vibez-pulse-pin.jpg" alt="Vibez Pulse-Pin Emblem" width="170" />
</p>

# Vibez

> **Waze for nightlife.** A real-time, crowd-signalled map for party areas, clubs, pubs, and venues—showing **where it's busy**, **what the vibe is right now**, and **where to go next** (or crawl) when you're in an unfamiliar area.

---

## Try the Interactive Demo

Open **[`index.html`](./index.html)** directly in any browser (no server or build step required) to click through a live prototype of:

- **Red / Yellow / Green** venue map with pulsing live signals
- **Viberz Check-In** — submit a music rating, crowd tags (e.g. *Awesome Music*, *Mid*, *Sausage Fest*, *Long Line*, *No Cover*), and status; watch the pin color, Vibe Score, and feed update immediately
- **Signal Fusion Breakdown** — see how live Viberz reports blend with baseline foot-traffic forecasts and vendor pings
- **Pub Crawl Recommender** — pick a night mood (*Balanced*, *Peak Dance*, *Chill Pubs*, *Promo Hunt*) and render an optimal walking route across the map
- **Vendor Pairing Console** — simulate a venue pushing a live promo or door-wait update and watch it appear on the map

---

## Core Concept

| Feature | How It Works |
| --- | --- |
| **Traffic-Light Indicators** | Every venue gets a single glanceable **Green / Yellow / Red** badge combining attendance, door wait, and recent vibe sentiment. |
| **Viberz Quick Reviews** | Ultra-fast 2-tap check-ins designed for people holding a drink: rate **Music** (*Awesome / Mid / Skip*), **Crowd** (*Packing / Sweet Spot / Dead*), and quick **Status Tags** (*Good Ratio*, *Sausage Fest*, *Long Line*, *Live DJ*, *Chill*, *No Cover*). |
| **Who's There & Demographic** | Aggregated, anonymized snapshot from recent check-ins and opt-in registrations (age bracket, crowd energy, gender balance tags) — **never** individual tracking. |
| **Smart Spot & Pub Crawl Recommender** | Builds a 2–4 stop walking route based on current green/yellow momentum, walking distance, music preference, and active venue promos. |
| **Vendor Pairing & Promotions** | Venues claim their pin to push live promos (*2-for-1 before 11 PM*, *skip-the-line pass*), confirm cover/door wait, and view anonymized demand heatmaps. |
| **Logistics Layer** | Pulls venue location, opening hours, rating, and directions from Google Places/Maps, paired with a fallback busyness forecast for cold-start hours. |

### What Red / Yellow / Green Mean

> **Design note:** Colour represents **overall go/no-go vibe** rather than raw headcount alone (a dead pub and a 90-minute gridlocked club can both be poor picks depending on your filter).

- **Green (Go Now)** — Great energy, crowd is hitting the sweet spot, positive music/ratio tags, manageable wait.
- **Yellow (Mixed / Warming Up)** — Either filling up fast, mid reviews, or moderate wait time—worth keeping an eye on.
- **Red (Skip / Rough Wait)** — Dead room, very long line, poor recent vibe tags, or closed/at capacity.

---

## Critical Technical Catch: Google Maps "Popular Times"

Google’s **official Places API** provides location, opening hours, categories, photos, and general ratings—**it does NOT expose historical or live "Popular Times" busyness data**. Scraping Google Maps directly is fragile and violates ToS.

**Recommended hybrid signal strategy for Vibez:**

| Layer | Source | Role |
| --- | --- | --- |
| **1. Baseline Forecast** | **BestTime.app** API (or seeded historical curves) | Hourly busyness baseline (0–100) so the map is never blank on day one. |
| **2. Live Viberz Signal** | In-app 2-tap check-ins with **exponential time decay** | Primary source of truth during peak nights (half-life ~35–45 mins). |
| **3. Vendor Telemetry** | Paired venue dashboard / QR scan / cover-clicker | Door wait, capacity alert, and live promo boosts (badged as *Vendor-verified*). |
| **4. Logistics Metadata** | Official Google Places API | Hours, address, walking ETA, venue type, and street map base layer. |

---

## Architecture & Diagrams

### 1. System Architecture & Signal Fusion

```mermaid
flowchart LR
    subgraph Sources["Signal Sources"]
        V["Viberz Check-Ins\n(R/Y/G, Music, Tags)"]
        P["Paired Vendors\n(Door Wait, Promos, Cap)"]
        G["Google Places API\n(Hours, Geo, Logistics)"]
        B["BestTime.app / Seed\n(Hourly Forecast)"]
    end

    subgraph Core["Vibez Backend"]
        I["Ingestion & Anti-Spam\n(Geo-fence + Rate Limit)"]
        F["Vibe Fusion Engine\n(Time-Decay Weighting)"]
        R["Pub Crawl Recommender\n(Score + Walk Graph)"]
        DB[("Postgres + PostGIS\n& Redis Live Cache")]
    end

    subgraph Clients["Clients"]
        U["Viberz Mobile / Web App\n(Live R/Y/G Map)"]
        VD["Vendor Portal\n(Promos & Demand View)"]
    end

    V --> I
    P --> I
    I --> F
    B --> F
    G --> DB
    F --> DB
    DB --> R
    DB --> U
    R --> U
    VD --> P
    DB --> VD
```

### 2. Live Vibe Check → Map Update Sequence

```mermaid
sequenceDiagram
    actor Viber
    participant App as Vibez App
    participant API as API / Fusion Engine
    participant Cache as Redis / PostGIS
    participant Other as Nearby Users

    Viber->>App: Taps venue pin -> "Drop a Vibe"
    App->>Viber: 2-tap sheet (R/Y/G + Music + Tags)
    Viber->>App: Submits check-in
    App->>API: POST /venues/:id/vibes (w/ coarse geo-proof)
    API->>API: Validate proximity & rate limit
    API->>Cache: Store vibe event (TTL / decay timestamp)
    API->>API: Recalculate Vibe Score & R/Y/G status
    API->>Cache: Update venue live snapshot
    API-->>App: Updated score + XP/reward streak
    API-->>Other: WebSocket push (pin pulses & updates)
```

### 3. Vibe Score Blending & Time Decay

A check-in from 5 minutes ago matters far more than one from 2 hours ago.

```mermaid
flowchart TD
    A["Venue Request"] --> B{"Fresh Viberz reports\nwithin last 45 min?"}
    B -- "Yes (3+ reports)" --> C["Weight:\n70% Viberz (exp. decay)\n15% Vendor Ping\n15% Baseline Forecast"]
    B -- "Sparse (1-2 reports)" --> D["Weight:\n40% Viberz\n25% Vendor Ping\n35% Baseline Forecast"]
    B -- "None" --> E["Weight:\n0% Viberz\n40% Vendor Ping (if active)\n60% Baseline Forecast"]
    C --> F["Compute Vibe Score (0-100)\n+ Consensus Tags"]
    D --> F
    E --> F
    F --> G{"Threshold"}
    G -- ">= 70" --> H["GREEN (Go Now)"]
    G -- "45 - 69" --> I["YELLOW (Mixed / Warming)"]
    G -- "< 45" --> J["RED (Skip / Dead / Huge Wait)"]
```

### 4. Core Data Model

```mermaid
erDiagram
    VENUE ||--o{ VIBE_REPORT : receives
    VENUE ||--o{ PROMOTION : publishes
    VENUE ||--o| VENDOR_ACCOUNT : claimed_by
    USER ||--o{ VIBE_REPORT : submits
    CRAWL_ROUTE ||--|{ CRAWL_STOP : contains
    VENUE ||--o{ CRAWL_STOP : appears_in

    VENUE {
        uuid id PK
        string place_id
        string name
        string category
        point location
        int baseline_busyness
        int live_score
        string status_color
    }
    VIBE_REPORT {
        uuid id PK
        uuid venue_id FK
        uuid user_id FK
        string status_color
        string music_rating
        string[] tags
        timestamp created_at
    }
    PROMOTION {
        uuid id PK
        uuid venue_id FK
        string headline
        string offer_code
        timestamp expires_at
        int claims_count
    }
    VENDOR_ACCOUNT {
        uuid id PK
        uuid venue_id FK
        boolean verified
        int reported_wait_mins
    }
```

---

## Competitive Landscape

Yes — "Waze for nightlife" is a known category with several active regional players, plus two giant indirect substitutes. None have achieved global Waze-level dominance yet because of the **cold-start problem** (nightlife only peaks ~6–10 hours/week vs. Waze's daily commute).

| App / Platform | Strength | Gap / Weakness | How Vibez Differentiates |
| --- | --- | --- | --- |
| **LINES** *(UK & AU: London, Sydney, Melbourne, Brisbane)* | Live video updates, door queue lengths, city heatmap, event live chats | Heavily video/event-feed oriented; less focused on fast R/Y/G glanceability & pub crawls | Instant **2-tap traffic-light map** + **pub crawl generator** + tag-based ratio/music consensus |
| **Moves** | Live crowd counts, cover charges, photos, check-ins & friend visibility | Relies heavily on active local density; uneven outside core US/campus markets | Hybrid **baseline forecast + vendor ping** so pins stay useful even before critical mass |
| **LITSCAN** | Live "Vibe Score", noise level, door queue & drink wait times on a heatmap | Focused primarily on busyness telemetry rather than venue promos & crawl routing | Built-in **vendor promo loop** & **multi-stop crawl routing** |
| **Crowd (`crowd.gold`)** | 2D city map, 24h disappearing clips, live capacity % | Video-first friction when you just want a quick answer while walking | Low-friction **structured tags** (*Awesome Music*, *Mid*, *Sausage Fest*) readable in 1 second |
| **BarBuddy / BarHopper / BarGlance** | Live check-ins, drink specials, local bar discovery | Fragmented adoption; dated UX in several clones | Modern Waze-style UX + **verified vendor pairing** + anti-spam geo-verified vibes |
| **Google Maps (Live / Popular Times)** | Universal venue data, hours, directions, global coverage | Historical/coarse only; no music, ratio, or door-line context; no Popular Times API | Sits on top of Maps logistics with **social vibe context** Maps won't surface |
| **Snap Map** | Visual hotspot heatmap & public inside-the-venue stories | No structured filtering, no crawl builder, no vendor specials, noisy unrelated stories | Purpose-built **nightlife decision tool** with structured tags & route planning |

---

## Solving the Cold-Start Problem (MVP Strategy)

Most nightlife Waze clones die because opening an empty map on Friday night destroys trust.

1. **Launch one precinct at a time** — Start with a single walkable entertainment strip (15–25 venues within 1 km) rather than a whole city.
2. **Pre-seed with baseline forecasts** — Use hourly curves (e.g., BestTime.app or manual local presets) labelled honestly as *Forecast* until live Viberz check-ins take over.
3. **Give users a reason to drop a vibe** — Micro-rewards: submitting a 2-tap check-in unlocks **vendor drink/entry passes** or increments a **Viber Scout streak** (trusted reporters get higher signal weight).
4. **Partner with 3–5 anchor venues early** — Give door staff a dead-simple *Vendor Switch* (Quiet / Buzzing / Line) plus promo push in exchange for displaying a table QR code ("Check the Vibe").

---

## Suggested MVP Tech Stack

- **Frontend:** Next.js / React PWA (or Expo React Native) + Mapbox GL / Leaflet dark style
- **Backend:** FastAPI or Node/Express + WebSockets for live pin pushes
- **Data:** PostgreSQL + PostGIS (spatial queries / crawl routing) + Redis (decayed live scores & rate limiting)
- **External APIs:** Google Places API (logistics) + BestTime.app (baseline hourly busyness fallback)

---

## Project Files

- [`README.md`](./README.md) — Concept, architecture diagrams, competitive analysis, and MVP plan
- [`index.html`](./index.html) — Self-contained interactive prototype (open in any browser)
