<div align="center">

# Roamly

**Weather-aware AI travel itinerary planner built around your budget, pace, stay, and food preferences.**

Plan day-by-day trips grounded in real Open-Meteo forecasts (or historical climate outlooks), enrich days with Geoapify nearby spots, edit and reorder schedules interactively, track a dynamic budget breakdown, and export print-ready PDFs.

<p>
  <img src="https://img.shields.io/badge/Next.js-16.3.0-000000?logo=nextdotjs&logoColor=white" alt="Next.js 16.3.0" />
  <img src="https://img.shields.io/badge/React-19.2.8-61DAFB?logo=react&logoColor=0F172A" alt="React 19.2.8" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript 5" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
  <img src="https://img.shields.io/badge/Prisma-6.19.3-2D3748?logo=prisma&logoColor=white" alt="Prisma 6.19.3" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 16" />
  <img src="https://img.shields.io/badge/Zod-4.4.3-3E67B1?logo=zod&logoColor=white" alt="Zod 4.4.3" />
  <img src="https://img.shields.io/badge/NextAuth-5.0_beta-purple" alt="NextAuth v5 beta" />
</p>

</div>

---

## Table of Contents

- [What and Why](#what-and-why)
- [Design Philosophy](#design-philosophy)
- [Features](#features)
- [Architecture](#architecture)
- [How It Works](#how-it-works)
  - [Main Planning Workflow](#main-planning-workflow)
  - [Request Sequence (`POST /api/trips/generate`)](#request-sequence-post-apitripsgenerate)
  - [Data Model](#data-model)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup & Environment Variables](#setup--environment-variables)
  - [Prerequisites](#prerequisites)
  - [Local Setup](#local-setup)
  - [Environment Variables](#environment-variables)
- [Running & Testing](#running--testing)
- [Usage Examples](#usage-examples)
- [Roadmap](#roadmap)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)

---

## What and Why

Most AI trip planners return a wall of generic text that ignores trip dates, real weather, exact day counts, or group budgets. **Roamly** wraps LLM itinerary generation inside a full-stack Next.js application that:

1. **Grounds prompts in real weather data** from Open-Meteo (live forecasts for trips within 16 days, or historical climate outlooks for trips farther out).
2. **Enforces structured output** with Zod schemas, normalization helpers, and automatic per-day recovery if the model returns fewer days than requested.
3. **Keeps the itinerary editable** after generation: add, edit, delete, reorder activities by drag-and-drop or buttons, move items between days, and automatically recalculate start times and costs.
4. **Adds practical day-of context** through deterministic packing checklists (`lib/weather/carry-checklist-utils.ts`) and optional Geoapify nearby place recommendations (`lib/places/`).
5. **Persists trips per user** in PostgreSQL via Prisma ORM and exports clean, printable PDFs rendered server-side with `@react-pdf/renderer`.

---

## Design Philosophy

- **Structured guardrails around AI:** Prompts ask for strict JSON, responses are normalized (`normalizeItineraryJSON`, `normalizeActivityJSON`, `normalizeDayJSON`) and validated through Zod (`lib/trip-schema.ts`). With Groq, missing days are automatically recovered via follow-up calls rather than failing silently.
- **Graceful degradation over hard failures:** Weather lookups (`open-meteo-service.ts`) and Geoapify POI lookups (`geoapify-service.ts`) fail soft—if an external API times out or an optional key is unset, itinerary generation still succeeds.
- **Transparent weather confidence:** The UI and PDF explicitly distinguish between a live **forecast** (`confidence: "high"`, 0–16 days ahead) and a historical **climate outlook** (`confidence: "medium"`, beyond 16 days).
- **Deterministic logic where AI is unnecessary:** Schedule cascading (30-minute travel buffer), cost totals, budget split math, Haversine distances, POI ranking, and packing checklists are all deterministic TypeScript utilities.
- **Defense-in-depth auth:** Protected routes (`/plan`, `/trips`) are guarded by `proxy.ts` (Next.js 16) and checked again inside every Server Component and API route handler with ownership verification against `session.user.id`. Redirect URLs are sanitized via `lib/security.ts` to prevent open redirects.

---

## Features

Status legend: **Working** = implemented end-to-end · **Partial** = implemented with a gap or mismatch · **Planned** = not yet in the codebase.

| Feature | Status | Details / Source |
| --- | --- | --- |
| Credentials Sign-Up & Sign-In | **Working** | Email/password auth with `bcryptjs` hashing and JWT sessions (`auth.ts`, `app/api/auth/register/route.ts`) |
| Google OAuth Sign-In | **Working** | Optional provider enabled when `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` are set (`auth.ts`) |
| Route Protection & Ownership Checks | **Working** | `proxy.ts` guards `/plan/*` and `/trips/*`; API routes verify `session.user.id` and `trip.userId` |
| AI Itinerary Generation (Groq) | **Working** | Default provider (`openai/gpt-oss-120b`), weather-aware prompts, JSON normalization, missing-day recovery (`lib/ai/providers/groq-provider.ts`) |
| Mock AI Provider | **Working** | Deterministic sample trips via `AI_PROVIDER=mock`, `USE_MOCK_ITINERARY=true`, or `ALLOW_MOCK_FALLBACK=true` (`lib/ai/mock-provider.ts`) |
| Alternate xAI Grok Provider | **Partial** | Supports `AI_PROVIDER=grok` / `xai`, but does not pass `weatherData` or dynamic `duration` into `travelPlannerSystemPrompt` (`lib/ai/providers/grok-provider.ts`) |
| Weather Forecasts & Climate Outlook | **Working** | Open-Meteo geocoding with currency-based country disambiguation, 0–16 day live forecast, and archive fallback beyond 16 days (`lib/weather/open-meteo-service.ts`) |
| Nearby POI Recommendations | **Working** | Optional Geoapify 5 km radius lookup, Haversine distance, weather-boosted ranking, cross-day deduplication (`lib/places/`) |
| Interactive Itinerary Editing | **Working** | Add, edit, delete, drag-and-drop reorder, up/down move, cross-day move with auto-rescheduling and DB persistence (`components/plan/itinerary-results.tsx`, `lib/itinerary-utils.ts`) |
| Dynamic Budget Breakdown | **Working** | Live totals for activities and dining; remaining balance allocated 60% accommodation / 40% transport (`components/plan/budget-breakdown-card.tsx`) |
| Saved Trips Dashboard & Deletion | **Working** | User-scoped list at `/trips`, detail view at `/trips/[id]`, delete via `DELETE /api/trips/[id]` |
| Server-Side PDF Export | **Working** | `@react-pdf/renderer` document with overview, budget, weather summary, daily schedules, carry checklist, and nearby spots (`app/api/trips/pdf/route.tsx`) |
| Daily Carry Checklist | **Partial** | Deterministic generation works in both UI and PDF (`lib/weather/carry-checklist-utils.ts`), but checkbox ticks in `components/plan/day-checklist-sidebar.tsx` are React state only and reset on refresh |
| Partial AI Regeneration (Activity / Day) | **Partial** | Endpoint and modal exist, but `components/plan/itinerary-results.tsx` and `app/api/trips/regenerate/route.ts` disagree on request and response JSON shapes (see [Known Limitations](#known-limitations)) |
| Automated Test Suite | **Planned** | No unit, integration, or E2E test runner is configured yet (`package.json` has no `test` script) |

---

## Architecture

Roamly uses a layered Next.js App Router architecture where server routes orchestrate external APIs and persist validated itineraries to PostgreSQL.

![Roamly System Architecture](docs/assets/architecture-hero.svg)

### Layer Color Key (used across all diagrams)

| Color | Layer | What It Covers |
| --- | --- | --- |
| Blue (`#DBEAFE` / `#2563EB`) | **Interface** | App Router pages, React client components, modals, header & footer |
| Green (`#DCFCE7` / `#16A34A`) | **Backend** | `proxy.ts`, NextAuth v5 configuration, API Route Handlers, PDF endpoint |
| Purple (`#F3E8FF` / `#9333EA`) | **AI / Logic** | AI provider factory & prompts, weather/carry utilities, POI ranking, Zod schemas, scheduling math |
| Orange (`#FFEDD5` / `#EA580C`) | **Data** | PostgreSQL database via Prisma ORM and browser `localStorage` fallback |
| Grey (`#F1F5F9` / `#64748B`) | **External Services** | Groq API, xAI Grok API, Open-Meteo APIs, Geoapify Places API, Google OAuth, Unsplash |

Dashed borders mark **partial/mismatched** modules (`POST /api/trips/regenerate`) or **optional** integrations (Geoapify, Google OAuth).

---

## How It Works

### Main Planning Workflow

This flowchart traces what happens when a user submits the trip form on `/plan`, including the weather range split, AI day-recovery loop, and optional Geoapify enrichment.

```mermaid
flowchart TD
    A["/plan TripPlanningForm"] --> B["proxy.ts + auth() Check"]
    B -->|"Signed in"| C["Validate with tripRequestSchema"]
    B -->|"Signed out"| L["Redirect /auth/signin"]

    C --> D{"Start date 0–16 days out?"}
    D -->|"Yes"| E["Open-Meteo Forecast API"]
    D -->|"No (>16 days)"| F["Open-Meteo Archive API"]
    E -->|"Forecast / fail-soft"| G["AI Factory: Groq / Grok / Mock"]
    F -->|"Outlook / fail-soft"| G

    G --> H{"Returned days == duration?"}
    H -->|"No (Groq)"| I["Recover missing days via regenerateDay()"]
    I --> J["Attach weather data per day"]
    H -->|"Yes"| J

    J --> K{"GEOAPIFY_API_KEY set?"}
    K -->|"Yes"| M["Fetch & rank POIs (places-utils.ts)"]
    K -->|"No"| N["Save Trip in PostgreSQL"]
    M --> N

    N --> O["Render ItineraryResults + PDF Export"]

    classDef iface fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px;
    classDef backend fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px;
    classDef logic fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:2px;
    classDef data fill:#FFEDD5,stroke:#EA580C,color:#7C2D12,stroke-width:2px;
    classDef ext fill:#F1F5F9,stroke:#64748B,color:#0F172A,stroke-width:2px;

    class A,L,O iface;
    class B,K backend;
    class C,D,G,H,I,J,M logic;
    class N data;
    class E,F ext;
```

### Request Sequence (`POST /api/trips/generate`)

Sequence of a real itinerary generation request from form submission to persisted response.

```mermaid
sequenceDiagram
    actor Browser as Browser (/plan Form)
    participant API as POST /api/trips/generate
    participant Meteo as Open-Meteo APIs
    participant AI as GroqProvider (Groq API)
    participant Geo as Geoapify Places API
    participant DB as PostgreSQL (Prisma)

    rect rgb(220, 252, 231)
        Note over Browser,API: Phase 1 — Auth & Zod Validation
        Browser->>API: 1. POST trip preferences JSON
        API->>API: 2. auth() check (401 if missing) & Zod safeParse
    end

    rect rgb(241, 245, 249)
        Note over API,Meteo: Phase 2 — Weather Context Lookup (fail-soft)
        API->>Meteo: 3. Geocoding search (currency-disambiguated)
        Meteo-->>API: lat, lon, timezone
        API->>Meteo: 4. Forecast (0–16d) or Archive (>16d)
        Meteo-->>API: Daily weather normalized (WMO codes)
    end

    rect rgb(243, 232, 255)
        Note over API,AI: Phase 3 — AI Generation & Day Recovery
        API->>AI: 5. generateItinerary(input, weatherData)
        AI->>AI: 6. Normalize JSON + Zod validate
        opt Missing days returned by LLM
            AI->>AI: 7. regenerateDay() per missing day
        end
        AI-->>API: Validated Itinerary
    end

    rect rgb(241, 245, 249)
        Note over API,Geo: Phase 4 — Optional POI Enrichment
        opt GEOAPIFY_API_KEY configured
            API->>Geo: 8. GET /v2/places (5 km radius)
            Geo-->>API: Candidate POIs
            API->>API: 9. Haversine + weather rank + deduplicate
        end
    end

    rect rgb(255, 237, 213)
        Note over Browser,DB: Phase 5 — Persist & Respond
        API->>DB: 10. prisma.trip.create({ userId, itinerary, ... })
        DB-->>API: Saved Trip record (id)
        API-->>Browser: 200 { tripId, itinerary, request }
    end
```

### Data Model

Generated directly from `prisma/schema.prisma`. `Account`, `Session`, and `VerificationToken` are standard `@auth/prisma-adapter` models; `Trip` stores structured trip metadata alongside the full `requestPayload` and `itinerary` JSON blobs.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#FFEDD5', 'primaryBorderColor': '#EA580C', 'primaryTextColor': '#7C2D12', 'secondaryColor': '#FFF7ED', 'tertiaryColor': '#FFFFFF', 'lineColor': '#EA580C', 'textColor': '#7C2D12', 'attributeBackgroundColorOdd': '#FFFFFF', 'attributeBackgroundColorEven': '#FFF7ED'}}}%%
erDiagram
    User ||--o{ Trip : "owns (nullable userId)"
    User ||--o{ Account : "links"
    User ||--o{ Session : "has"

    User {
        string id PK "cuid()"
        string name "optional"
        string email UK "optional"
        datetime emailVerified "optional"
        string image "optional"
        string password "bcrypt hash (optional)"
        datetime createdAt
        datetime updatedAt
    }

    Trip {
        string id PK "cuid()"
        string userId FK "optional, indexed"
        string destination
        float budget
        string currency
        int duration
        int travelers
        string style
        string accommodation
        string food
        json requestPayload
        json itinerary
        datetime createdAt
        datetime updatedAt
    }

    Account {
        string id PK "cuid()"
        string userId FK
        string type
        string provider
        string providerAccountId
        text refresh_token "optional"
        text access_token "optional"
        int expires_at "optional"
    }

    Session {
        string id PK "cuid()"
        string sessionToken UK
        string userId FK
        datetime expires
    }

    VerificationToken {
        string identifier
        string token UK
        datetime expires
    }
```

---

## Tech Stack

| Layer | Technology | Version | Purpose |
| --- | --- | --- | --- |
| Framework | Next.js (App Router) | `16.3.0` | Server Components, Route Handlers, `proxy.ts` auth guard |
| UI Runtime | React & React DOM | `19.2.8` | Interactive trip studio and itinerary workspace |
| Language | TypeScript | `5` | Strict static typing across UI, API, and domain utilities |
| Styling | Tailwind CSS + shadcn/ui + `@base-ui/react` | `4` / `4.16.2` | Responsive warm-palette UI components |
| Icons | `lucide-react` | `1.31.0` | Re-exported via `components/icons.tsx` |
| Validation | Zod | `4.4.3` | Request, response, auth, and AI JSON schema validation |
| Authentication | NextAuth v5 + `@auth/prisma-adapter` + `bcryptjs` | `5.0.0-beta.32` | JWT sessions, Credentials, optional Google OAuth |
| Database / ORM | PostgreSQL + Prisma | `16` / `6.19.3` | Persistent storage for users and trips |
| PDF Generation | `@react-pdf/renderer` | `4.8.1` | Server-side downloadable itinerary PDFs |
| AI Providers | Groq API (default), xAI Grok API, Mock | REST | JSON-mode itinerary generation |
| Weather & Geocoding | Open-Meteo APIs | REST | Free geocoding, 16-day forecast, and historical archive |
| Nearby Places | Geoapify Places API | REST | Optional 5 km radius POI discovery |

---

## Project Structure

```text
ai-travel-planner/
├── app/
│   ├── api/
│   │   ├── auth/
│   │   │   ├── [...nextauth]/route.ts   # NextAuth v5 GET/POST handler
│   │   │   └── register/route.ts        # Email/password registration (bcrypt)
│   │   └── trips/
│   │       ├── [id]/route.ts            # PATCH (save edits) & DELETE trip
│   │       ├── generate/route.ts        # Weather -> AI -> POIs -> DB orchestration
│   │       ├── pdf/route.tsx            # Server-side @react-pdf/renderer export
│   │       └── regenerate/route.ts      # Partial activity/day regeneration (see Limitations)
│   ├── auth/
│   │   ├── signin/page.tsx              # Credentials + Google sign-in UI
│   │   └── signup/page.tsx              # Account creation UI
│   ├── plan/
│   │   ├── loading.tsx                  # Route loading state
│   │   ├── page.tsx                     # Protected trip creation studio
│   │   └── results/page.tsx             # Client-stored results fallback route
│   ├── trips/
│   │   ├── [id]/page.tsx                # Protected saved trip detail view
│   │   └── page.tsx                     # User-scoped saved trips dashboard
│   ├── globals.css                      # Tailwind v4 theme variables & utilities
│   ├── layout.tsx                       # Root layout with SessionProvider
│   ├── not-found.tsx                    # Custom 404 page
│   └── page.tsx                         # Landing page & featured destinations
├── components/
│   ├── auth/session-provider.tsx        # Client NextAuth SessionProvider wrapper
│   ├── plan/
│   │   ├── activity-editor-modal.tsx    # Add / edit activity dialog
│   │   ├── ai-regenerate-modal.tsx      # Prompt modal for activity/day regeneration
│   │   ├── budget-breakdown-card.tsx    # Multi-segment cost bar & category cards
│   │   ├── daily-carry-checklist.tsx    # Standalone checklist component (currently unused)
│   │   ├── day-checklist-sidebar.tsx    # Sticky day tabs, checklist, PDF & delete controls
│   │   ├── itinerary-results.tsx        # Main interactive itinerary workspace
│   │   ├── move-activity-modal.tsx      # Move activity across days
│   │   ├── nearby-places.tsx            # Geoapify nearby spots card grid
│   │   ├── trip-planning-form.tsx       # Trip input form & submission logic
│   │   └── trip-weather-outlook.tsx     # Whole-trip weather summary & warnings
│   ├── ui/                              # Base Button & Field primitives
│   ├── footer.tsx                       # Footer navigation
│   ├── icons.tsx                        # Centralized lucide-react icon exports
│   ├── navigation-header.tsx            # Sticky header with responsive mobile menu
│   └── weather-icon.tsx                 # WMO weather code icon renderer
├── docs/assets/
│   └── architecture-hero.svg            # Hero architecture diagram
├── lib/
│   ├── ai/
│   │   ├── providers/
│   │   │   ├── grok-provider.ts         # xAI Grok provider (no weather context yet)
│   │   │   └── groq-provider.ts         # Default Groq provider + JSON normalization + recovery
│   │   ├── factory.ts                   # Selects Groq, Grok, or Mock provider
│   │   ├── mock-provider.ts             # Offline/dev mock itinerary generator
│   │   ├── prompts.ts                   # System & user prompt builders
│   │   ├── travel-planner.ts            # Server-only entry wrapper
│   │   └── types.ts                     # AIProvider interface & TravelPlannerError
│   ├── pdf/itinerary-pdf-document.tsx   # @react-pdf/renderer document template
│   ├── places/
│   │   ├── geoapify-service.ts          # Geoapify API client & category label mapper
│   │   ├── index.ts                     # Barrel export
│   │   ├── places-utils.ts              # Haversine distance, ranking & deduplication
│   │   └── types.ts                     # Geoapify response & place types
│   ├── weather/
│   │   ├── carry-checklist-utils.ts     # Deterministic packing checklist rules
│   │   ├── index.ts                     # Barrel export
│   │   ├── open-meteo-service.ts        # Geocoding, forecast & archive API client
│   │   ├── types.ts                     # Normalized weather types
│   │   ├── weather-utils.ts             # Whole-trip summary & warning helpers
│   │   └── wmo-codes.ts                 # WMO numeric code to text mapping
│   ├── formatters.ts                    # Intl currency formatting (INR/USD/EUR/GBP/JPY)
│   ├── itinerary-utils.ts               # Scheduling, cost & budget breakdown math
│   ├── planner-options.ts               # Currencies, styles, accommodation & food enums
│   ├── prisma.ts                        # Global singleton PrismaClient
│   ├── security.ts                      # sanitizeCallbackUrl open-redirect guard
│   ├── trip-schema.ts                   # Shared Zod v4 schemas & TS types
│   └── utils.ts                         # cn() Tailwind class helper
├── prisma/
│   ├── migrations/                      # 3 SQL migrations (init, auth, trip->user)
│   └── schema.prisma                    # PostgreSQL schema
├── public/                              # Default Next.js SVG assets
├── scratch/                             # Manual Open-Meteo/geocoding debug scripts
├── auth.ts                              # NextAuth v5 configuration
├── docker-compose.yml                   # Local PostgreSQL 16 service
├── next.config.ts                       # Allows remote images from images.unsplash.com
├── proxy.ts                             # Next.js 16 route protection middleware
├── package.json                         # Scripts and dependencies
└── tsconfig.json                        # Strict TypeScript config (@/* alias)
```

---

## Setup & Environment Variables

### Prerequisites

- **Node.js** 20+ and **npm**
- **PostgreSQL** 16+ (or **Docker Desktop** to use the included `docker-compose.yml`)
- A **Groq API key** (default) or **xAI API key** — or set `AI_PROVIDER="mock"` / `USE_MOCK_ITINERARY="true"` to run without an API key

### Local Setup

```bash
# 1. Install dependencies
npm install

# 2. Start local PostgreSQL (optional, if using Docker)
docker compose up -d

# 3. Create environment file from template
cp .env.example .env.local
# Edit .env.local with your DATABASE_URL, AUTH_SECRET, and API keys

# 4. Generate Prisma client and apply migrations
npx prisma generate
npx prisma migrate deploy

# 5. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

> **Note:** `docker-compose.yml` starts PostgreSQL 16 (`postgres:16-alpine`) on port `5432` with database `roamly`, user `roamly`, and a local dev password defined in that file. Match your `DATABASE_URL` accordingly (for example, `postgresql://roamly:<password>@localhost:5432/roamly`).

### Environment Variables

The table below lists every environment variable referenced in code. Variables marked **not in `.env.example`** are supported by the app but omitted from the template file.

| Variable | Required | Default | In `.env.example` | Description |
| --- | --- | --- | --- | --- |
| `DATABASE_URL` | **Yes** | — | Yes | PostgreSQL connection string used by Prisma (`prisma/schema.prisma`) |
| `AUTH_SECRET` | **Yes** | — | Yes | Secret used by NextAuth v5 to sign JWT sessions |
| `AUTH_URL` | **Yes** | — | Yes | Base URL of the app (e.g. `http://localhost:3000`) |
| `AI_PROVIDER` | No | `"groq"` | Yes | AI backend selector: `"groq"`, `"grok"` / `"xai"`, or `"mock"` |
| `GROQ_API_KEY` | If using Groq | — | Yes | API key for `https://api.groq.com/openai/v1/chat/completions` |
| `GROQ_MODEL` | No | `"openai/gpt-oss-120b"` | Yes | Model identifier sent to Groq |
| `XAI_API_KEY` | If using Grok | — | Yes | API key for `https://api.x.ai/v1/chat/completions` |
| `XAI_MODEL` | No | `"grok-2-latest"` | Yes | Model identifier sent to xAI |
| `ALLOW_MOCK_FALLBACK` | No | `"false"` | Yes | When `"true"`, falls back to `MockProvider` if a real AI provider fails or lacks a key |
| `USE_MOCK_ITINERARY` | No | — | **No** | When `"true"`, forces `MockProvider` in `lib/ai/factory.ts` |
| `GEOAPIFY_API_KEY` | No | — | **No** | Enables optional Geoapify nearby POI lookup in `app/api/trips/generate/route.ts` |
| `GOOGLE_CLIENT_ID` | No | — | **No** | Enables Google OAuth sign-in in `auth.ts` |
| `GOOGLE_CLIENT_SECRET` | No | — | **No** | Paired with `GOOGLE_CLIENT_ID` for Google OAuth sign-in |

---

## Running & Testing

Scripts defined in `package.json`:

| Command | Description |
| --- | --- |
| `npm run dev` | Start Next.js development server on `http://localhost:3000` |
| `npm run build` | Build production bundle |
| `npm run start` | Run the compiled production server |
| `npm run lint` | Run ESLint (`eslint-config-next` 16.3.0) |
| `npx tsc --noEmit` | Run strict TypeScript type-checking |

### Verification Notes

- There is currently **no automated test suite** (`npm test`, Jest, Vitest, or Playwright are not configured).
- The `scratch/` directory contains 3 standalone manual debug scripts (`debug-open-meteo.ts`, `test-admin1.ts`, `test-geocoding.ts`) used during weather/geocoding development.

---

## Usage Examples

All trip endpoints require an authenticated NextAuth session cookie. You can sign in via the browser UI (`/auth/signin`) or register an account first.

### 1. Register an Account

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Alex Traveler",
    "email": "alex@example.com",
    "password": "change-me-123",
    "confirmPassword": "change-me-123"
  }'
```

Expected response (`201 Created`):

```json
{
  "success": true,
  "message": "Account created successfully."
}
```

### 2. Generate a Weather-Aware Itinerary

Valid option values are defined in `lib/planner-options.ts`:
- `currency`: `INR` | `USD` | `EUR` | `GBP` | `JPY`
- `duration`: integer `1`–`30`
- `travelers`: integer `1`–`12`
- `style`: e.g. `"Beaches"`, `"Mountains"`, `"Heritage & Culture"`, `"Mixed / Balanced"`, etc.
- `accommodation`: e.g. `"Budget Hotel"`, `"Mid-range Hotel"`, `"Luxury Resort"`, `"No Preference"`, etc.
- `food`: `"Vegetarian"` | `"Non-vegetarian"` | `"Eggetarian"` | `"Vegan"` | `"Jain"` | `"No Preference"`

```bash
curl -X POST http://localhost:3000/api/trips/generate \
  -H "Content-Type: application/json" \
  -H "Cookie: authjs.session-token=<your-session-token>" \
  -d '{
    "destination": "Goa",
    "startDate": "2026-12-30",
    "budget": 35000,
    "currency": "INR",
    "duration": 3,
    "travelers": 2,
    "style": "Beaches",
    "accommodation": "Mid-range Hotel",
    "food": "Vegetarian"
  }'
```

Expected response (`200 OK`):

```json
{
  "tripId": "cm...",
  "itinerary": {
    "destination": "Goa",
    "country": "India",
    "summary": "...",
    "estimatedTotalCost": 28400,
    "currency": "INR",
    "dailyItinerary": [
      {
        "day": 1,
        "title": "...",
        "activities": [],
        "restaurants": [],
        "dailyEstimatedCost": 9200,
        "weather": {
          "date": "2026-12-30",
          "condition": "Clear Sky",
          "mode": "forecast",
          "confidence": "high"
        },
        "nearbyPlaces": []
      }
    ],
    "travelTips": []
  },
  "request": { "...": "..." }
}
```

### 3. Save Edited Itinerary / Delete Trip

```bash
# Save changes from client editing
curl -X PATCH http://localhost:3000/api/trips/<tripId> \
  -H "Content-Type: application/json" \
  -H "Cookie: authjs.session-token=<your-session-token>" \
  -d '{ "itinerary": { "...": "..." } }'

# Delete a saved trip
curl -X DELETE http://localhost:3000/api/trips/<tripId> \
  -H "Cookie: authjs.session-token=<your-session-token>"
```

### 4. Export Itinerary as PDF

```bash
curl -X POST http://localhost:3000/api/trips/pdf \
  -H "Content-Type: application/json" \
  -H "Cookie: authjs.session-token=<your-session-token>" \
  -d '{ "tripId": "<tripId>", "itinerary": { "...": "..." }, "request": { "...": "..." } }' \
  --output roamly-itinerary.pdf
```

---

## Roadmap

Items below reflect concrete gaps observed in the current codebase:

- Fix the request/response contract mismatch between `components/plan/itinerary-results.tsx` and `app/api/trips/regenerate/route.ts` so single-activity and single-day AI regeneration works end-to-end.
- Update `lib/ai/providers/grok-provider.ts` to use `buildTravelPlannerSystemPrompt(input.duration, weatherData)` and `buildUserPrompt(input, weatherData)` for parity with `GroqProvider`.
- Persist checked states from `DayChecklistSidebar` into the database (or `localStorage`) so packing progress survives page reloads.
- Add automated unit tests (scheduling, budget calculation, weather threshold rules, POI ranking) and integration tests for API routes.
- Document `GEOAPIFY_API_KEY`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `USE_MOCK_ITINERARY` in `.env.example`.
- Replace hardcoded `histStartYear = 2024` in `lib/weather/open-meteo-service.ts` with a multi-year seasonal average or dynamic previous-year calculation.

---

## Known Limitations

- **Partial AI regeneration contract mismatch:** `components/plan/itinerary-results.tsx` sends `{ tripId, target, dayNumber, activityIndex, instruction, itinerary, request }` to `POST /api/trips/regenerate` and expects `data.itinerary`, whereas `app/api/trips/regenerate/route.ts` expects `{ currentActivity }` or `{ currentDay }` (plus optional `dayWeather`) and returns `{ success: true, activity }` or `{ success: true, day }`.
- **Grok provider lacks weather & dynamic duration prompts:** `GrokProvider.generateItinerary()` ignores the `weatherData` parameter and sends the static 3-day `travelPlannerSystemPrompt` export from `lib/ai/prompts.ts`.
- **Carry checklist ticks are ephemeral:** Checkbox states inside `components/plan/day-checklist-sidebar.tsx` live only in component memory (`useState`).
- **Unused component:** `components/plan/daily-carry-checklist.tsx` is not imported anywhere; it appears superseded by `day-checklist-sidebar.tsx`.
- **Single-year historical climate lookup:** When a start date is more than 16 days out, `open-meteo-service.ts` queries the archive API for a single fixed year (`2024`).
- **No rate limiting:** Auth and AI generation endpoints do not enforce request rate limits.
- **Google OAuth account linking:** `auth.ts` sets `allowDangerousEmailAccountLinking: true` on the Google provider.
- **Verbose server debug logging:** Several API routes and `lib/` services emit detailed `[Roamly ... Debug]` / `[Roamly Groq Telemetry]` `console.log` statements.
- **Legacy `tripId` ownership edge case:** Routes check `if (existing.userId && existing.userId !== session.user.id)`, meaning any legacy trip row with `userId = null` would be readable/modifiable by any signed-in user.

---

## Contributing

1. Fork the repository and create a feature branch from `main`.
2. Copy `.env.example` to `.env.local`, configure your local PostgreSQL database, and apply migrations with `npx prisma migrate deploy`.
3. Keep changes type-safe and lint-clean:
   ```bash
   npx tsc --noEmit
   npm run lint
   npm run build
   ```
4. Never commit `.env*` files (other than `.env.example`), API keys, or personal data.
5. Open a pull request describing what changed, why, and how you tested it.
