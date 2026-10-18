# AI Trip Planner (WorldWise)

A full-stack AI-powered travel planning and destination tracking web application built with **React**, **Vite**, **Node.js**, **Express**, **MongoDB**, **Firebase**, and **Google Gemini AI**.

---

## Features

- **AI-Generated Trip Itineraries**: Generates personalized travel plans based on city, trip type, group size, and travel dates using `@google/generative-ai` (Google Gemini), caching and storing generated plans in Firebase Firestore (`trip_metadata`) and Cloud Storage (`trip-plans/`).
- **Interactive World Map**: Explore and log visited cities and countries on an interactive map powered by **Leaflet** and **React-Leaflet**, with geolocation support (`useGeolocation`) and URL coordinate syncing (`useUrlPosition`).
- **Authentication & Protected Routes**: User registration, login, and profile retrieval using **JWT** (`jsonwebtoken`) and password hashing with **bcryptjs**, guarding frontend routes via `ProtectedRoute`.
- **City & Trip Management**: Save, view, and delete cities and trip records persisted in **MongoDB** via **Mongoose** (`City`, `Trips`, `User`, `File` models).
- **Media & File Uploads**: Upload and retrieve travel images/files via **Cloudinary** and `express-fileupload`.
- **Modern UI & Animations**: Built with **Tailwind CSS**, **Styled-Components**, **Emotion**, **Framer Motion**, **GSAP**, **Lucide React**, and **React Toastify**.

---

## Tech Stack

### Frontend (`frontend/`)
- **Framework**: React 18, Vite
- **Routing**: React Router DOM v6
- **Maps**: Leaflet, React-Leaflet
- **Styling & Animation**: Tailwind CSS, Styled-Components, Emotion, Framer Motion, GSAP
- **HTTP & Notifications**: Axios, React Toastify
- **Utilities**: React Datepicker, React Icons, Lucide React

### Backend (`backend/`)
- **Runtime & Framework**: Node.js, Express.js
- **Databases**: MongoDB (Mongoose), Firebase Admin SDK (Firestore & Storage)
- **AI**: Google Generative AI (`@google/generative-ai`)
- **Auth & Security**: `jsonwebtoken`, `bcryptjs`, `cors`, `cookie-parser`, `dotenv`
- **Media Storage**: Cloudinary, Firebase Storage, `@google-cloud/storage`
- **Deployment**: Vercel (`vercel.json` in both `frontend/` and `backend/`)

---

## Project Structure

```text
AI-Trip-Planner/
├── backend/
│   ├── config/             # MongoDB & Cloudinary configuration
│   ├── controllers/        # Route handlers (auth, cities, trips, uploads)
│   ├── firebase/           # Firebase Admin initialization
│   ├── middlewares/        # JWT auth & async error handling
│   ├── models/             # Mongoose schemas (User, City, Trips, File)
│   ├── routes/             # Express API routes
│   ├── utils/              # Token generation & trip storage helpers
│   ├── index.js            # Express server entry point
│   ├── package.json
│   └── vercel.json
└── frontend/
    ├── data/               # Sample cities.json for json-server
    ├── public/             # Static assets & images
    ├── src/
    │   ├── components/     # Map, Sidebar, CityList, CountryList, Nav, etc.
    │   ├── contexts/       # AuthContext & CitiesContext
    │   ├── Forms/          # Trip & Hotel forms
    │   ├── gemini/         # Gemini AI trip & hotel UI components
    │   ├── hooks/          # Custom hooks (useGeolocation, useLocalStorageState, useUrlPosition)
    │   ├── pages/          # Homepage, Login, SignUp, Trip, Trips, AppLayout, Features
    │   ├── Trip-Fetching-Firebase/ # Firebase trip fetching & loading animation
    │   └── App.jsx         # Main router & context providers
    ├── package.json
    ├── tailwind.config.js
    └── vite.config.js
```

---

## API Endpoints

Base server entry: `backend/index.js`

- **Auth (`/api/auth`)**
  - `POST /api/auth/register` — Register a new user
  - `POST /api/auth/login` — Authenticate user & issue JWT
  - `GET /api/auth/profile` — Get authenticated user profile (protected)
- **AI Trip Planner (`/api/auth`)**
  - `POST /api/auth/tripplan/firebase` — Generate & store an AI trip plan in Firebase
  - `GET /api/auth/tripplan/firebase` — Fetch a user's trip plan by `userId` and `city`
  - `GET /api/auth/trips/all` — List stored trip plan files
- **MongoDB Trips (`/api/auth/trips`)**
  - `POST /api/auth/trips/tripregister` — Save a trip
  - `GET /api/auth/trips/fetch` — Fetch saved trips
- **Cities (`/api/auth/city`)**
  - `POST /api/auth/city/post` — Add a city
  - `GET /api/auth/city/fetch` — Fetch cities
  - `DELETE /api/auth/city/delete/:id` — Delete a city by ID
- **File Uploads (`/api/auth/upload`)**
  - `POST /api/auth/upload/localFileUpload` — Upload a file locally
  - `POST /api/auth/upload/imageUpload` — Upload an image to Cloudinary
  - `GET /api/auth/upload/fetchfile` — Fetch uploaded files

---

## Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- MongoDB connection URI
- Google Gemini API key
- Firebase project service account / storage bucket
- Cloudinary credentials

### 1. Clone the Repository
```bash
git clone https://github.com/akarshgoel333/AI-Trip-Planner.git
cd AI-Trip-Planner
```

### 2. Backend Setup
```bash
cd backend
npm install
```

Create a `.env` file inside `backend/` with your environment variables (MongoDB URI, `JWT_SECRET`, `PORT`, Cloudinary keys, Gemini API key, and Firebase configuration).

Start the backend server:
```bash
node index.js
# or with nodemon for development:
npx nodemon index.js
```

### 3. Frontend Setup
```bash
cd ../frontend
npm install
```

Configure your frontend `.env` inside `frontend/src/` as needed, then run the development server:
```bash
npm run dev
```

Optional scripts in `frontend/`:
- `npm run build` — Build for production with Vite
- `npm run preview` — Preview the production build
- `npm run lint` — Run ESLint
- `npm run server` — Start `json-server` watching `data/cities.json` on port `9000`
