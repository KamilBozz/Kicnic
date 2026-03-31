# Kicnic

A full-stack picnic planning app where users can sign up, log in, vote on available dates, and view weather forecasts for each day.  
The app includes real-time vote updates using WebSockets, so changes appear instantly for all connected users.

---

## Overview

Planning group events in chats can get messy: availability changes are hard to track, and people miss updates.  
Kicnic solves this by giving everyone one shared place to:

- vote **yes / no / undecided** for each date,
- see who voted for what,
- check forecast data for each day,
- and get live updates as soon as someone changes a vote.

---

## Features

- User authentication (signup, login, logout, session-based)
- Date-by-date group voting
- Ability to set, change, or clear a vote
- Highlighting of the logged-in user’s own vote
- Weather forecast + icon per day (OpenWeatherMap)
- Real-time vote synchronization via WebSockets
- Manual soft refresh button
- Frontend weather caching to reduce repeated API calls

---

## Tech Stack

- **Frontend:** HTML, CSS, Vanilla JavaScript
- **Backend:** Node.js, Express.js
- **Realtime:** WebSocket (`ws`)
- **Session/Auth:** `cookie-session`
- **Config:** `dotenv`
- **Utilities:** `date-fns`
- **External API:** OpenWeatherMap

---

## Project Structure

```text
.
├── server.js                # Express server setup + WebSocket server
├── db.js                    # In-memory users/votes data layer
├── routers/
│   └── api.js               # API routes for auth, votes, weather config
├── static/
│   ├── index.html           # Main app UI
│   ├── js/
│   │   ├── api_calls.js     # AJAX calls + weather fetch/cache logic
│   │   └── frontend.js      # Rendering, events, app state, websocket handling
│   └── styles/
│       └── styles.css       # Styling
├── .env.example             # Example environment variables
└── package.json