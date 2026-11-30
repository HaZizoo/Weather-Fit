# Weather Fit

Weather-aware outfit recommendations from live conditions and a structured AI response.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)

## Visual preview

The dashboard combines current conditions for Düsseldorf with an AI-generated outfit recommendation.

![Weather dashboard](docs/screenshots/weather-dashboard.png)

![Outfit recommendation](docs/screenshots/outfit-recommendation.png)

## System architecture

```mermaid
flowchart LR
  U[User] --> UI[React UI]
  UI -->|current conditions| W[OpenWeatherMap API]
  UI -->|weather snapshot| G[Groq API]
  G -->|validated JSON outfit| UI
```

See the [architecture map](docs/architecture.html). The browser cancels stale requests and validates API responses. For production, proxy both APIs to keep credentials private.

## Key engineering highlights

- Cancels stale requests with `AbortController` and request IDs.
- Validates weather and AI payloads before rendering.
- Keeps live weather available if AI styling fails.
- Covers weather mapping and error normalization with unit tests.

## Local quickstart

```bash
git clone https://github.com/HaZizoo/Weather-Fit.git
cd Weather-Fit
npm install
copy .env.example .env
npm run dev
```

Add valid keys to `.env`, then run `npm test`, `npm run lint`, or `npm run build`.

## Project structure

```text
src/
├── components/  # interface and UI states
├── services/    # API calls, validation, errors
├── App.tsx      # request orchestration
└── index.css    # theme and motion
docs/
└── architecture.html
```

A weather-aware wardrobe assistant — search a city, see live current
conditions, and get an AI-styled outfit recommendation for the day.

## Stack

- React 19 + TypeScript (strict mode)
- Vite 8
- Tailwind CSS 4 (via `@tailwindcss/vite`)
- lucide-react icons
- OpenWeatherMap Current Weather API
- Groq Chat Completions API (`openai/gpt-oss-120b`)

## Data flow

```mermaid
flowchart TD
    subgraph Browser["Browser — React 19 + Vite"]
        UI["SearchBar · CurrentWeatherCard · WardrobeCard"]
        APP["App.tsx<br/>request lifecycle, abort, retry"]
        WS["weatherService.ts<br/>validate + normalize"]
        AI["aiService.ts<br/>strict JSON schema"]
    end

    OWM["OpenWeatherMap<br/>Current Weather API"]
    GROQ["Groq LLM<br/>openai/gpt-oss-120b"]

    UI -->|"city name"| APP
    APP -->|"GET current weather"| WS
    WS -->|"appid = VITE_WEATHER_API_KEY"| OWM
    OWM -->|"raw JSON, metric units"| WS
    WS -->|"CurrentWeather model"| APP
    APP -->|"weather snapshot"| AI
    AI -->|"Authorization: Bearer VITE_GROQ_API_KEY"| GROQ
    GROQ -->|"message + items as JSON"| AI
    AI -->|"WardrobeRecommendation"| APP
    APP -->|"render weather + outfit"| UI
```

Both upstream calls run independently: a slow or failed Groq response never
hides the live weather that already rendered.

## Environment variables

| Variable              | Required | Read by         | Where to get it                                                       |
| --------------------- | -------- | --------------- | --------------------------------------------------------------------- |
| `VITE_WEATHER_API_KEY` | yes      | `weatherService` | [home.openweathermap.org/api_keys](https://home.openweathermap.org/api_keys) |
| `VITE_GROQ_API_KEY`    | yes      | `aiService`      | [console.groq.com/keys](https://console.groq.com/keys)                 |

### Setup

```bash
npm install
cp .env.example .env
```

Open `.env` and fill in both values:

```env
VITE_WEATHER_API_KEY=your_openweathermap_api_key
VITE_GROQ_API_KEY=your_groq_api_key
```

Notes:

- `.env` is git-ignored; only `.env.example` (placeholders, no keys) is
  committed.
- Vite reads environment variables when the dev server starts — restart
  `npm run dev` after adding or changing a key.
- A brand-new OpenWeatherMap key can take a few minutes to activate. Until it
  does, the app shows an "OpenWeatherMap rejected the API key" state.
- `VITE_*` values are inlined into the browser bundle, so they are public.
  Use free-tier or restricted keys. Never put a personal or paid key in a
  deployed build; proxy the calls through a server instead.
- The production build runs without keys (`npm run build` only needs source),
  and the UI then renders the missing-key setup card instead of crashing.

## Scripts

```bash
npm run dev       # Vite dev server
npm run typecheck # tsc -b --force (strict mode, no emit)
npm run lint      # oxlint
npm run build     # typecheck + production build to dist/
npm run preview   # serve the production build
```

## Continuous integration

`.github/workflows/ci.yml` runs on every push and pull request to `main`:
`npm ci`, `npm run typecheck`, `npm run lint`, then `npm run build`. Node 22
is pinned there to match Vite 8 requirements.

## Project structure

```
src/
  App.tsx                        Search, weather, and AI request lifecycles
  services/weatherService.ts     OpenWeatherMap fetch, input validation, errors
  services/aiService.ts          Groq outfit request, schema validation, errors
  components/
    Header.tsx                   Logo, title, live-data badge
    SearchBar.tsx                Controlled city search + feedback
    CurrentWeatherCard.tsx       Live conditions and dynamic icons
    WardrobeCard.tsx             AI recommendation, loading, and retry states
    WeatherStates.tsx            Weather loading skeleton + error card
```

## How it works

- Searches call the OpenWeatherMap Current Weather API through
  `src/services/weatherService.ts`.
- Responses are validated and normalized into a typed `CurrentWeather` model;
  anything unexpected becomes a typed error rather than a broken render.
- After a successful weather fetch, the app sends that weather snapshot to
  `src/services/aiService.ts`, which calls Groq's OpenAI-compatible chat
  completions endpoint with native `fetch`.
- Groq is constrained to a strict JSON schema with `message` and `items`
  fields. The result is parsed and validated again in the browser before it is
  rendered.
- Weather requests time out after 10 seconds; AI requests time out after 20
  seconds. Outdated requests are cancelled when a new city is searched, and
  every promise is either awaited or explicitly discarded with `void`.
- Weather condition IDs select the matching day or night icon.

## Failure states

| Failure                               | Handled in                    | What the user sees                                                    |
| ------------------------------------- | ----------------------------- | --------------------------------------------------------------------- |
| Empty or non-textual city             | `weatherService` (pre-flight) | Inline message; no network request is made                            |
| City not found (400/404)              | `weatherService`              | "We couldn't find …" with a spelling hint and a retry button           |
| OpenWeatherMap timeout (>10s)         | `weatherService`              | Timeout message plus a slow-connection hint and retry                 |
| Auth rejected (401/403)               | both services                 | Message pointing at the matching `VITE_*` key and how to fix it        |
| No key configured                     | both services                 | Setup card with `.env` instructions; retry is hidden                  |
| Groq rate limit (429)                 | `aiService`                   | Rate-limit message; exact wait when `Retry-After` is readable, generic guidance otherwise |
| Offline / unreachable host            | both services                 | "You appear to be offline…" state instead of a generic network error  |
| Malformed payload                     | both services                 | "Unexpected format" state; previous content stays on screen           |

When live weather is already on screen, a failed search keeps it visible: a
compact banner with the message, its hint, and a Retry button appears above the
weather cards, and the search bar falls back to its neutral status line so the
failure is not announced twice.

The AI card always fails gracefully on its own: weather stays visible and only
the wardrobe panel switches to its error state.

> **Rate-limit waits:** Groq sends `Retry-After` with 429 responses, but browsers
> only expose response headers listed in `Access-Control-Expose-Headers`. When
> that header is readable the card shows the exact wait time (in seconds, or in
> minutes for long windows); when it is not, the card falls back to generic
> rate-limit guidance. Both cases keep the weather on screen and offer a retry.

Weather data by [OpenWeatherMap](https://openweathermap.org/). AI styling by
[Groq](https://groq.com/).
