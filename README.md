# 🌌 Anime Portal – MERN Stack Edition

![Anime Portal](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![MERN Stack](https://img.shields.io/badge/Stack-MERN-blue?style=for-the-badge&logo=mongodb)
![React](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB?style=for-the-badge&logo=react)
![Docker](https://img.shields.io/badge/Docker-Supported-2496ED?style=for-the-badge&logo=docker)

A fully functional, ultra-fast Anime Portal built with the **MERN** stack, acting as a proxy for the AniList GraphQL API. The project features a beautifully upgraded **Otaku Ultra UI** with cosmic gradients, glassmorphism, and neon aesthetics without compromising on performance.

## ✨ Features

- **Otaku Ultra UI:** Animated cosmic gradient background, glassmorphic cards with 3D hover tilt, and neon buttons.
- **AniList GraphQL Proxy:** Backend smoothly handles queries to AniList with caching (LRU), compression, and error handling.
- **MERN Stack Backend:** Complete user authentication (JWT) and persistent data (Favorites and Reviews) using MongoDB and Express.
- **Advanced Filtering & Search:** Search functionality with real-time UI updates, comprehensive recommendation filters, and platform-specific tagging (Crunchyroll, Netflix, Hulu, etc.).
- **Dockerized Environment:** Simple `docker-compose` setup for immediate local development.
- **Fully Responsive:** Beautiful on desktop, smooth on mobile devices.

## 🚀 Quick Start (Docker)

The fastest way to get started is by using Docker Compose.

```bash
docker compose up --build
```

- **Frontend:** http://localhost:5173
- **Backend API:** http://localhost:5001
- **MongoDB:** mongodb://localhost:27017/anime_portal

## 💻 Local Development

If you prefer to run the app locally without Docker, follow these steps:

### 1. Backend Setup
```bash
cd backend
cp .env.sample .env
npm install
npm run dev
```

### 2. Frontend Setup
Open a new terminal:
```bash
cd frontend
cp .env.sample .env   # ensure VITE_API_BASE=http://localhost:5001
npm install
npm run dev
```

## 🔐 Auth & API Endpoints

- **Authentication:**
  - `POST /api/auth/register` - { username, email, password }
  - `POST /api/auth/login` - { email, password } → returns `{ token }`
- **Favorites:**
  - `GET /api/favorites`
  - `POST /api/favorites` - { animeId, title, coverImage }
  - `DELETE /api/favorites/:animeId`
- **Reviews:**
  - `GET /api/reviews/:animeId`
  - `POST /api/reviews/:animeId` - { rating, content }
  - `DELETE /api/reviews/:animeId`

*(Note: API tokens must be passed as `Authorization: Bearer <token>` in the header for protected routes.)*

## 🎨 UI Customization

The **Otaku Theme** uses pure CSS variables for easy customization:
- Edit the `:root` variables in `src/otaku-theme.css` to tweak primary, accent, and gradient colors.
- Built-in support for the system `prefers-reduced-motion` to keep animations accessible.

---
*Created by [akash02062005](https://github.com/akash02062005)*
