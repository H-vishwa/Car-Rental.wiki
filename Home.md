# 🚗 Car Rental Platform — Technical Documentation

Welcome to the internal engineering documentation for the **Car Rental Platform**. This wiki documents the architecture, database models, API contracts, and the automated CI/CD pipeline powering the application.

---

## 🏛️ System Architecture

The application is structured as a full-stack decoupled MERN architecture deployed across serverless infrastructure:

| Layer | Technology | Hosting / Provider |
| :--- | :--- | :--- |
| **Frontend** | React 19, Vite, Tailwind CSS, Motion | Vercel (SPA Preview & Production) |
| **Backend API** | Node.js (ESM), Express.js | Vercel Serverless Functions |
| **Database** | MongoDB Atlas, Mongoose ODM | Cloud Database |
| **Asset Storage** | ImageKit.io API | Cloud CDN & Image Processing |
| **CI / CD** | GitHub Actions | Ubuntu Runners |

---

## 🚀 CI/CD & DevOps Pipeline

Every pull request and merge into `main` is gated by an automated continuous integration and continuous deployment pipeline:

```text
Feature Branch ──► Pull Request Opened
                          │
          ┌───────────────┴───────────────┐
          ▼                               ▼
    Frontend CI (Ubuntu)            Backend CI (Ubuntu)
    ├── Checkout & Setup Node 22   ├── Checkout & Setup Node 22
    ├── npm ci (with cache)        ├── npm ci (with cache)
    ├── ESLint Check               └── Vitest & Supertest API Tests
    ├── Vitest Unit Tests
    ├── Vite Production Build
    └── Lighthouse CI Web Audit
          │                               │
          └───────────────┬───────────────┘
                          ▼
            Vercel Preview Deployment
                          │
                   Branch Protection
              (Requires Green CI Checks)
                          │
               Merge to `main` Branch
                          │
                          ▼
             Vercel Production Deployment
```

### Pipeline Key Metrics:
- **Parallel Jobs**: Isolated frontend and backend jobs execute concurrently.
- **Pipeline Speed**: Fast execution (~19s frontend, ~22s backend, ~1m 14s with full Lighthouse audit).
- **Branch Protection**: Direct pushes to `main` are restricted. All features require PR status checks to pass before merging.
- **Dependency Health**: Automated weekly vulnerability scans via GitHub Dependabot.

---

## 📡 Core API Overview

The Express backend exposes RESTful endpoints with JWT-based authorization:

### 1. Authentication & User Routes (`/api/user`)
- `POST /register`: Create new user account with hashed password (`bcrypt`).
- `POST /login`: Authenticate user and receive a signed JWT token.
- `GET /data`: Fetch authenticated profile details (`protect` middleware).
- `GET /cars`: Browse all publicly available rental vehicles.

### 2. Owner Management (`/api/owner`)
- `POST /add-car`: Upload car pictures (ImageKit) and publish a new rental listing.
- `GET /cars`: List all cars owned by the authenticated owner.
- `GET /dashboard`: Aggregate statistics (total cars, revenue, active bookings).

### 3. Bookings (`/api/bookings`)
- `POST /create`: Reserve a car with specified pickup and return dates.
- `GET /user-bookings`: View history and status of reservations.

---

## ⚙️ Environment Variables Summary

| Variable Name | Environment | Description |
| :--- | :--- | :--- |
| `PORT` | Backend | Server port (local fallback: 3000) |
| `MONGODB_URI` | Backend | MongoDB Atlas connection string |
| `JWT_SECRET` | Backend / CI | Secret key for signing authorization tokens |
| `IMAGEKIT_*` | Backend | Public, private, and endpoint keys for image uploads |
| `VITE_BASE_URL` | Frontend | Target backend URL for Axios requests |
| `VITE_CURRENCY` | Frontend | Display currency symbol (e.g., `$`) |

---

*Authored by the engineering team. Powered by GitHub Actions & Vercel.*