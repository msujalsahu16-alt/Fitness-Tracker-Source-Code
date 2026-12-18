# Fitness Tracker

A full-stack fitness tracking application built to help users keep track of their daily food intake, physical activities, and fitness progress. The project includes a React + TypeScript frontend and a Strapi-powered backend.

## Features

- **User authentication** – sign in and access a personal fitness workspace.
- **Personalized onboarding** – complete an initial onboarding flow before using the dashboard.
- **Fitness dashboard** – view an overview of fitness and nutrition information.
- **Food logging** – record meals and their calorie information.
- **Activity logging** – record activities, duration, and calories.
- **Profile management** – view and manage personal profile information.
- **Visual insights** – display calorie-related information using charts.
- **AI-assisted food image analysis** – backend endpoint for analysing an uploaded image using the Google Gemini API.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Styling | Tailwind CSS 4 |
| Routing & state | React Router, React Context |
| API communication | Axios |
| Charts & icons | Recharts, Lucide React |
| Backend | Strapi 5, Node.js, TypeScript |
| Database | SQLite (Strapi configuration) |
| AI integration | Google GenAI / Gemini API |

## Project Structure

```text
Fitness-Tracker-Source-Code/
├── Backend/       # Strapi backend
├── Frontend/      # React + TypeScript frontend
├── screenshots/   # Application screenshots
└── README.md
```

## Application Screenshots

### Home Dashboard

**Dashboard overview**

![FitTrack Home Dashboard – overview](screenshots/home-dashboard-top.webp)

**Daily summary and weekly progress**

![FitTrack Home Dashboard – weekly progress](screenshots/home-dashboard-progress.webp)

### Food Log

![FitTrack Food Log](screenshots/food-log.png)

### Activity Log

![FitTrack Activity Log](screenshots/activity-log.png)

### Profile

![FitTrack Profile](screenshots/profile.png)

## Getting Started

### Prerequisites

- Node.js **20–24**
- npm
- A Google Gemini API key for the AI image-analysis feature

### 1. Clone the repository

```bash
git clone https://github.com/msujalsahu16-alt/Fitness-Tracker-Source-Code.git
cd Fitness-Tracker-Source-Code
```

### 2. Configure and start the backend

Open a terminal in the `Backend` folder:

```bash
cd Backend
npm install
```

Create your local environment file from the example:

- Windows PowerShell: `Copy-Item .env.example .env`
- macOS/Linux: `cp .env.example .env`

Update the values in `.env`. Use unique, securely generated values for the Strapi secrets and add your Google Gemini API key:

```env
HOST=0.0.0.0
PORT=1337
APP_KEYS=replace_with_secure_keys
API_TOKEN_SALT=replace_with_secure_value
ADMIN_JWT_SECRET=replace_with_secure_value
TRANSFER_TOKEN_SALT=replace_with_secure_value
JWT_SECRET=replace_with_secure_value
ENCRYPTION_KEY=replace_with_secure_value
GEMINI_API_KEY=your_gemini_api_key
```

Start Strapi in development mode:

```bash
npm run develop
```

The backend runs at `http://localhost:1337` by default. On first setup, complete the Strapi admin account setup in the browser.

### 3. Configure and start the frontend

Open a **second terminal** in the `Frontend` folder:

```bash
cd Frontend
npm install
```

Create a `.env` file in the `Frontend` folder:

```env
VITE_STRAPI_API_URL=http://localhost:1337/api
```

Start the Vite development server:

```bash
npm run dev
```

Open the local URL printed by Vite in your browser (usually `http://localhost:5173`).

## Useful Commands

### Frontend (run inside `Frontend`)

| Command | Description |
|---|---|
| `npm run dev` | Start the frontend development server |
| `npm run build` | Type-check and build the frontend |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build |

### Backend (run inside `Backend`)

| Command | Description |
|---|---|
| `npm run develop` | Start Strapi with auto-reload |
| `npm run start` | Start Strapi without auto-reload |
| `npm run build` | Build the Strapi admin panel |

## Environment Variables

Do not commit real secrets, API keys, or local `.env` files. Keep credentials private and use the provided `.env.example` as a template. The frontend environment variable must use the `VITE_` prefix to be available to Vite client code.

## Notes

- Start the Strapi backend before using the frontend so API requests can reach the server.
- The AI image-analysis functionality requires a valid Gemini API key.
- Install dependencies separately in both `Backend` and `Frontend` folders.

## Author

**Sujal Sahu**

- GitHub: [@msujalsahu16-alt](https://github.com/msujalsahu16-alt)

---

If you find this project useful, feel free to explore the source code and share feedback.
