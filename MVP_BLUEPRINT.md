# FreeRides MVP blueprint

## Information architecture

```
FreeRides
├─ Authentication: Splash · Onboarding 1–3 · Login · Register · Phone OTP · Role selection
├─ Passenger: Home · Destination search · Pickup confirmation · Nearby owners
│  ├─ Ride request · Waiting · Owner accepted · Live tracking · Completed · Rating
│  └─ Ride history · Wallet · Notifications · Profile · Settings
├─ Bike owner: Dashboard · Online/offline · Incoming request · Accept/reject
│  ├─ Navigation · Passenger details · OTP check · Complete ride
│  └─ Earnings · Ride history · Profile
└─ Admin web: Dashboard · User management · Ride monitoring · Analytics · Reports
```

## Screen contract matrix

| Screens | Purpose / actions | Future API + data | States & validation |
|---|---|---|---|
| Splash, Onboarding (×3) | Communicate value; continue/skip | none; local completion flag | Loading app shell; retry asset failure |
| Login, Register | Sign in or create account | `POST /auth/otp`; phone, name | E.164 phone; name required for register; inline invalid-phone and submit spinner |
| OTP verification | Verify phone and resend code | `POST /auth/verify`; code, phone | 6 digits; resend timer; expired/invalid-code errors |
| Role selection | Pick Passenger or Bike Owner | `POST /users/role`; role | Role required; optimistic next-step loader; save retry |
| Passenger Home + map | See GPS, start destination search | `GET /location`; coordinates | Permission prompt/loading map; unavailable GPS fallback; map error card |
| Destination Search | Select destination | `GET /places?q=`; query, place | Min 2 chars; result skeleton; no results; provider error |
| Pickup Confirmation | Move/confirm pickup pin | `POST /routes/estimate`; origin, destination | In service zone; route estimate skeleton; invalid route error |
| Nearby Bike Owners | Compare candidates, request | `GET /matches`; route, ETA, owners | Loading cards; no matches; refresh/network error |
| Request, Waiting, Accepted | Create request and track decision | `POST /rides`, `Socket ride:*`; ride status | Prevent double send; pending pulse; timeout/cancel/reconnect |
| Live Ride Tracking | Watch route, share safety status | `GET /rides/:id`, Socket location | Active ride required; map shimmer; stale location banner |
| Completed + Rating | Confirm completion and review | `PATCH /rides/:id`, `POST /rides/:id/rating`; stars, text | Stars 1–5; review ≤500; posting state; retry submission |
| History, Wallet, Notifications | Inspect past rides, contributions, alerts | `GET /rides`, `/wallet`, `/notifications` | Filter/date validation; skeleton; friendly zero states; fetch failure |
| Profile, Settings | Edit personal/safety preferences | `GET/PATCH /users/me`; profile fields | Name + consent required; save state; no notifications; save retry |
| Owner Dashboard + status | View day, go online/offline | `GET /owner/dashboard`, `PATCH /owners/status` | Verified owner required; toggle pending; offline/no-request state |
| Incoming Request + decision | Inspect route and accept/decline | Socket request, `POST /rides/:id/decision` | Request expiry; decision pending; request vanished error |
| Navigation + passenger details | Reach pickup and identify passenger | `GET /rides/:id`; coordinates, masked contact | Map loading; no-show / GPS lost states |
| OTP + Complete Ride | Start and finish safely | `POST /rides/:id/verify`, `PATCH /rides/:id/status` | 4–6 digits; OTP mismatch; completion retry |
| Earnings + owner history + profile | Review contribution and route activity | `GET /earnings`, `/owner/rides`, `PATCH /users/me` | Date range; chart skeleton; no earnings; export failure |
| Admin Dashboard, Users, Rides, Analytics, Reports | Operate and learn from pilot | `GET /admin/{metrics,users,rides,reports}` | RBAC; filter validation; table skeleton; zero cohort; permission/API error |

## Recommended MVP stack

- **React Native + Expo + TypeScript** — fastest iteration, shared iOS/Android code and straightforward device testing.
- **Node.js + Express + TypeScript** — thin, readable API for pilot operations.
- **MongoDB Atlas** — flexible schema while matching and safety requirements are still evolving.
- **Socket.IO** — ride decision, status, and live-location events.
- **Google Maps Platform** — Places, Directions/Routes, and map presentation; wrap it behind a provider interface.
- **Firebase Authentication** — phone OTP reduces early identity friction.
- **Razorpay** for an India-first pilot; use **Stripe** only if global launch is a near-term requirement.

Start with Firebase Auth and a minimal Node API that validates Firebase tokens. Keep money as an acknowledgement/contribution ledger in the pilot, avoiding an overbuilt payout system until the model is validated.
