# Weather Dashboard

A full-stack weather app: search any city (or use your location) to see current
conditions, a daily forecast and interactive charts. React + TypeScript
frontend, Node.js + Express backend that proxies and caches the
OpenWeatherMap API.

---

## Features

- **City search** with autocomplete (OpenWeatherMap geocoding)
- **Your location** on first load via the browser's geolocation API
- **Current weather** — temperature, feels-like, humidity, pressure, wind,
  visibility, cloud cover, sunrise and sunset
- **Daily forecast** — min / max temperature and rain chance per day, aggregated
  from OpenWeatherMap's 5-day, 3-hour forecast
- **Charts** — next 72 hours: temperature trend (line) and humidity / precipitation (bars)
- **Dark / light theme** toggle
- **Auto-refresh** of current conditions every 5 minutes
- Responsive layout for desktop and mobile

## Architecture

```
React (TypeScript, React Query) ──► Express API (/api/weather/*) ──► OpenWeatherMap
        client-side cache (5 min)        ├── node-cache (30 min TTL)
                                         ├── rate limit: 100 req / 15 min per IP
                                         └── helmet security headers, CORS
```

The API key stays on the server; the browser only talks to the backend.
Caching on both sides keeps the app fast and well within the free API quota.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Tailwind CSS, Recharts, lucide-react |
| Data fetching | TanStack React Query, Axios |
| Backend | Node.js, Express, TypeScript |
| Backend middleware | helmet, cors, express-rate-limit, node-cache |
| Data | OpenWeatherMap (current weather, 5-day forecast, geocoding) |
| Deployment | Docker, docker-compose |

## API

| Method | Endpoint | Returns |
|---|---|---|
| `GET` | `/api/weather/current?lat=&lon=` | Current conditions |
| `GET` | `/api/weather/forecast?lat=&lon=` | 5-day / 3-hour forecast |
| `GET` | `/api/weather/cities?query=` | Matching cities (up to 10) |
| `GET` | `/health` | Health check |

## Getting Started

Requires Node.js 18+ and a free [OpenWeatherMap API key](https://openweathermap.org/api).

```bash
git clone https://github.com/karthikeya-kompella/weather-dashboard.git
cd weather-dashboard
```

**Backend**

```bash
cd server
npm install
cp .env.example .env        # add OPENWEATHER_API_KEY
npm run dev                 # http://localhost:5000
```

**Frontend** (new terminal)

```bash
cd client
npm install
cp .env.example .env        # REACT_APP_API_URL=http://localhost:5000/api
npm start                   # http://localhost:3000
```

**Or with Docker**

```bash
OPENWEATHER_API_KEY=your_key docker compose up -d --build
```

## Environment Variables

| Where | Variable | Example |
|---|---|---|
| server | `OPENWEATHER_API_KEY` | your key |
| server | `PORT` | `5000` |
| server | `CLIENT_URL` | `http://localhost:3000` (CORS origin) |
| client | `REACT_APP_API_URL` | `http://localhost:5000/api` |

## Project Structure

```
├── client/
│   └── src/
│       ├── components/   SearchBar, CurrentWeather, Forecast, Charts
│       ├── hooks/        useWeatherData, useSearch (React Query)
│       ├── services/     api.ts
│       └── types/
├── server/
│   └── src/
│       ├── routes/       weatherRoutes.ts
│       ├── services/     weatherService.ts (OpenWeatherMap + cache)
│       ├── middleware/   errorHandler.ts
│       └── index.ts      Express app, security, rate limiting
└── docker-compose.yml
```

## Author

**Karthikeya Kompella** — [GitHub](https://github.com/karthikeya-kompella) ·
[LinkedIn](https://www.linkedin.com/in/karthikeyakompella/)
