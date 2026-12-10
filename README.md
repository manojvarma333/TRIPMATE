# TripMate - Immersive Travel and Tourism Platform

## 1. Project Name and Description

**TripMate** is a MERN-stack travel planning web application.

**Problem it solves:** planning a trip usually means jumping between separate sites to look at a destination, compare hotels, build an itinerary and find local events. TripMate puts those steps in one place and lets a traveller preview a destination virtually before committing to it.

A user can create an account, save travel preferences, explore destinations through Street View / 360-degree / 3D previews, shortlist places into a trip, browse hotels and events, chat with an AI travel guide, and check out through Razorpay (test mode).

## 2. Features and Functionality

### Accounts (React + Express + MongoDB)
- Register and sign in with email and password.
- Passwords hashed with bcrypt (12 salt rounds); sessions use a JWT valid for 7 days.
- Profile page to view and update name, travel style and interests, stored in MongoDB.
- Server-side validation with `express-validator`, plus Mongoose schema validation.
- Client-side checks on the register form (password length, password confirmation).

### Travel features (React)
| Page | Route | What it does |
|------|-------|--------------|
| Home | `/` | Landing page with links to every feature |
| Digital Universe | `/metaverse`, `/city/:cityId`, `/preview/:placeId` | Browse countries and landmarks, then open an immersive preview: Google Street View embed, 360-degree photo (A-Frame) or 3D model (React Three Fiber) |
| Plan Trip | `/plan-trip`, `/trip-summary` | Pick country, city and places; review cost, choose a local guide and trip length; pay through Razorpay test checkout |
| Hotels | `/hotels`, `/hotel/:hotelId` | Search and filter hotels by country and city, pick a room, dates and guests, then check out |
| AI Guide | `/ai-companion` | Chat with a travel assistant backed by Google Gemini, with streamed responses |
| Events | `/festivals` | Browse events by country, city and category, and book tickets |
| Digital Art | `/nft-marketplace`, `/payment` | Browse, search and like digital souvenirs, then pay by Razorpay or a simulated crypto flow |
| Eco Travel | `/eco-travel` | Sustainable-travel challenges and rewards |

### User workflows
1. **Sign up:** Register -> token stored -> redirected home -> navbar shows the user menu.
2. **Personalise:** Profile -> edit travel style and interests -> saved to MongoDB.
3. **Plan a trip:** Plan Trip -> select places -> Trip Summary -> choose guide and duration -> pay.
4. **Explore first:** Digital Universe -> choose a landmark -> immersive preview.

## 3. Technologies Used

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Vite 5, React Router 7, Tailwind CSS, Framer Motion, lucide-react |
| Immersive previews | A-Frame, Three.js, @react-three/fiber, @react-three/drei, Google Maps embeds |
| Backend | Node.js, Express 4 |
| Database | MongoDB Atlas with Mongoose 8 |
| Auth and validation | jsonwebtoken, bcryptjs, express-validator |
| Integrations | Google Gemini (`@google/generative-ai`), Razorpay Checkout |
| Tooling | ESLint, nodemon |

## 4. Application Architecture

```
+---------------------------+        HTTP / JSON         +---------------------------+
|  React client (Vite)      |  ----------------------->  |  Express API (Node.js)    |
|  http://localhost:5173    |   Authorization: Bearer    |  http://localhost:5000    |
|                           |  <-----------------------  |                           |
|  pages/      route views  |                            |  routes/auth.js           |
|  components/ shared UI    |                            |  middleware/auth.js (JWT) |
|  contexts/   AuthContext  |                            |  models/User.js           |
|  services/   Gemini client|                            +-------------+-------------+
|  utils/      Razorpay     |                                          |
+------+-------------+------+                                          | Mongoose
       |             |                                                 v
       v             v                                   +---------------------------+
  Google Gemini   Razorpay Checkout                      |  MongoDB Atlas            |
  (AI chat)       (test payments)                        |  users collection         |
                                                         +---------------------------+
```

### Folder structure
```
SIH2/
  src/
    pages/         one component per route
    components/    Navbar, PreviewPage, AFrame360, ModelViewer
    contexts/      AuthContext (session state and API calls)
    services/      gemini.ts (AI chat client)
    utils/         razorpay.ts (checkout loader)
    data/          places.ts (preview catalogue)
    types/         type declarations
  server/
    server.js      Express app, MongoDB connection, error handler
    routes/        auth.js
    middleware/    auth.js (JWT verification)
    models/        User.js
```

### API endpoints
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/health` | No | Health check |
| POST | `/api/auth/register` | No | Create an account, returns a JWT and the user |
| POST | `/api/auth/login` | No | Sign in, returns a JWT and the user |
| GET | `/api/auth/profile` | Yes | Fetch the signed-in user's profile |
| PUT | `/api/auth/profile` | Yes | Update name and preferences |

### Data model (`User`)
`name`, `email` (unique), `password` (hashed), `avatar`, `preferences { travelStyle, interests[], notifications { email, push } }`, `isVerified`, `lastLogin`, `createdAt`, `updatedAt`.

## 5. Setup and Installation

**Prerequisites:** Node.js 18 or newer (tested on 22.12), npm, and a MongoDB Atlas connection string.

```bash
git clone <your-repository-url>
cd <repository-folder>/SIH2

# Frontend dependencies (the flag is needed because @react-three/drei 10 expects React 19)
npm install --legacy-peer-deps

# Backend dependencies
cd server
npm install
```

Create `SIH2/server/.env`:
```env
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/?retryWrites=true&w=majority
JWT_SECRET=<a long random string>
PORT=5000
NODE_ENV=development
```

Create `SIH2/.env`:
```env
VITE_RAZORPAY_KEY_ID=<your Razorpay test key id>
VITE_GEMINI_API_KEY=<your Gemini API key>
```

The Gemini and Razorpay keys are optional. Without them the AI Guide and checkout show a configuration message, and the rest of the app works.

## 6. Running the Application

Use two terminals.

```bash
# Terminal 1 - backend (http://localhost:5000)
cd SIH2/server
npm run dev

# Terminal 2 - frontend (http://localhost:5173)
cd SIH2
npm run dev
```

The backend prints `Server running on port 5000` and `Connected to MongoDB` when it is ready. Check it with:

```bash
curl http://localhost:5000/api/health
```

Then open http://localhost:5173.

Other commands, run from `SIH2/`: `npm run build` (production build) and `npm run lint`.

## 7. Screenshots

| Home | Digital Universe |
|------|------------------|
| ![Home](docs/screenshots/home.png) | ![Digital Universe](docs/screenshots/digital-universe.png) |

| Hotels | Plan Trip |
|--------|-----------|
| ![Hotels](docs/screenshots/hotels.png) | ![Plan Trip](docs/screenshots/plan-trip.png) |

## 8. AI Development Experience - Code0

<!-- TODO: write this section in your own words before submitting. -->

_To be completed: how Code0 was used during development, what it was good at, and where its output had to be checked or corrected._

## 9. Specific Tasks Where Code0 Was Used

<!-- TODO: fill in 3 to 5 rows before submitting. -->

| # | Task | How Code0 helped | What I verified myself | Outcome |
|---|------|------------------|------------------------|---------|
| 1 |      |                  |                        |         |
| 2 |      |                  |                        |         |
| 3 |      |                  |                        |         |

## Testing and Known Limitations

### API checks
Run against the local backend connected to MongoDB Atlas.

| Request | Expected | Result |
|---------|----------|--------|
| `GET /api/health` | 200 | 200, `TripMate Backend API is running!` |
| `POST /api/auth/register` with short name, bad email, short password | 400 with field errors | 400, `Validation failed` with one error per field |
| `POST /api/auth/register` with empty body | 400 | 400, `Validation failed` |
| `POST /api/auth/login` with malformed email | 400 | 400, `Please enter a valid email` |
| `POST /api/auth/login` with unknown account | 400 | 400, `Invalid credentials` |
| `GET /api/auth/profile` without token | 401 | 401, `No token provided, authorization denied` |
| `GET /api/auth/profile` with invalid token | 401 | 401, `Invalid token, authorization denied` |
| `PUT /api/auth/profile` without token | 401 | 401 |

`npm run build` completes successfully.

### Known limitations
- Only user accounts and preferences are stored in MongoDB. Hotels, places, events, guides and digital art are static data in the frontend, and bookings are not saved.
- Payments run in the browser against a Razorpay test key. There is no server-side order creation or signature verification.
- The Gemini API key is used from the browser, so it is visible to users. It should move behind a backend endpoint.
- The API base URL (`http://localhost:5000/api`) is hardcoded in `AuthContext.tsx`.
- `PUT /api/auth/profile` applies the request body directly; it should restrict updates to an allowed list of fields.
- The auth code falls back to a built-in default when `JWT_SECRET` is missing; it should be required instead.
- A malformed JSON body returns 500 rather than 400, and unknown routes return Express's default HTML 404.
- Routes are not guarded on the client; `/profile` shows a sign-in prompt instead of redirecting.
- Voice input on the AI Guide page is simulated.
- There are no automated tests. `npm run lint` currently reports 44 problems (37 errors, 7 warnings), mostly `no-explicit-any`.
- The 3D and 360-degree bundles are large (over 1 MB each); they are lazy-loaded only on the preview page.
