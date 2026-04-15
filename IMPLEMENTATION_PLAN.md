# 2-Day MVP Execution Plan (Django + React HOS App)

## Goal
Build and submit a working hosted app in 2 days that:
- Accepts trip inputs
- Calculates HOS-compliant trip timeline
- Shows map + stops/rests
- Produces daily log output

Focus on correctness of core logic and clean UX over advanced edge cases.

---

## Inputs and Outputs

### Inputs
- Current location
- Pickup location
- Dropoff location
- Current cycle used (hours out of 70)

### Outputs
- Route map with stop/rest information
- Daily log sheets (multiple days for long trips)

### Fixed Assumptions
- Property-carrying driver
- 70 hours / 8 days cycle
- No adverse driving conditions exception
- Fueling at least once every 1,000 miles
- 1 hour pickup and 1 hour drop-off (on-duty not driving)

---

## Non-Negotiable HOS Rules (MVP)
Implement these accurately:
- Max 11 hours driving per duty period
- Max 14-hour duty window from start of duty
- 30-minute break after 8 cumulative driving hours
- 70-hour / 8-day rolling cap (starting from current cycle used)
- Pickup and drop-off each count as 1 hour on-duty not driving

If these rules are correct, the app will be credible for assessment.

---

## Day 1 Plan (Backend First)

## 1) API Contract
Create endpoint:
- `POST /api/trips/plan`

Request payload:
- `current_location`
- `pickup_location`
- `dropoff_location`
- `current_cycle_used_hours`
- optional `start_datetime`

Response payload:
- Route summary (miles/time)
- Route geometry/polyline
- Ordered event timeline (drive, break, off-duty, pickup, dropoff, fuel)
- Daily totals by status (off duty / sleeper / driving / on duty not driving)
- Compliance notes/warnings

## 2) Route Data
- Use OSRM (free) for route legs:
  - Current -> Pickup
  - Pickup -> Dropoff
- Capture miles + duration per leg

## 3) Trip Simulation Engine
- Build timeline events in chronological order
- Insert fixed service events:
  - Pickup: 1h on-duty not driving
  - Dropoff: 1h on-duty not driving
- Insert fuel stop event every 1,000 miles (30 min on-duty not driving)
- Enforce HOS limits while generating driving chunks:
  - 30-minute break after 8h driving
  - 10h off-duty when 11h driving or 14h window reached
  - force off-duty when 70/8 would be exceeded

## 4) Persistence (Optional MVP)
- Can skip DB save for first pass
- Add persistence only if time remains

---

## Day 2 Plan (Frontend + Logs + Deployment)

## 1) React UI
Build screens:
- Input form
- Route map
- Timeline/stop list
- Daily log cards

## 2) Map
- Render route polyline
- Mark key points:
  - start
  - pickup
  - dropoff
  - fuel stops
  - major break/rest points

## 3) Daily Log Output
MVP approach:
- First, render structured daily log in UI with all required fields
- If time remains, overlay lines/text onto `blank-paper-log.png`

Do not block submission on perfect visual paper rendering.

## 4) Deploy and Submit
- Backend: Render or Railway
- Frontend: Vercel
- Ensure CORS configured
- Run 3-5 realistic test trips before recording Loom

---

## Scope Cuts (Required to Finish in 2 Days)
- No split sleeper-berth logic
- No advanced FMCSA exception matrix (short haul, adverse, etc.)
- Single timezone assumption
- Fixed fuel stop duration (30 minutes)
- Fixed average speed fallback (e.g., 50 mph) if API timing is incomplete

---

## Testing Checklist

Test these before submission:
- Short trip (< 8h driving): no break inserted
- Trip requiring 30-min break after 8h driving
- Trip exceeding 11h/day: split across days with 10h off-duty
- Trip with pickup/dropoff + fuel affecting 14h window
- Starting cycle near 70 (e.g., 68): forced off-duty before further drive
- Long trip: multiple daily logs generated

---

## Submission Checklist
- Hosted frontend link works
- Hosted backend API works
- GitHub repo includes setup instructions
- README clearly states assumptions and implemented HOS scope
- Loom video includes:
  - App demo
  - HOS logic walkthrough
  - Known limitations and next improvements

---

## README / Loom Positioning Text (Use This)
This project was implemented under tight time constraints with focus on core FMCSA HOS compliance for property-carrying drivers using the 70/8 cycle. The app enforces 11-hour driving, 14-hour duty window, 30-minute break after 8 cumulative driving hours, and cycle limit checks, while generating route-aware stop plans and daily logs. Future improvements include split sleeper-berth support, expanded exception handling, and more advanced paper-log rendering fidelity.

