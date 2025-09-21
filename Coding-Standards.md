## 1. Introduction
This document defines the coding standards and best practices for the ELO Learning
Platform, built using:
* **Backend:**
Express.js with NestJS structure

* **Frontend:**
React.js with Next.js (PWA)

* **Database:**
PostgreSQL (relational), InfluxDB (time-series)

* **Communication:**
REST APIs & WebSockets

* **Language:**
JavaScript (both frontend and backend), intended to transition to TypeScript
All developers must follow these standards to ensure code is consistent, readable, testable,
and secure.

## 2. Project Structure & Architecture
**Backend (Express.js using NestJS-style layering)**
├── backend/
│ ├── package.json
│ ├── .env
│ ├── node_modules/
│ └── src/
│ ├── server.js (main entry point)
│ ├── answerRoutes.js
│ ├── mathValidator.js
│ ├── multiPlayer.js
│ ├── multiPlayerArray.js
│ ├── multiPlayerRoute.js
│ ├── oauthRoutes.js
│ ├── practiceRoutes.js
│ ├── pushNotificationRoutes.js
│ ├── questionRoutes.js
│ ├── singlePlayer.js
│ ├── singlePlayerRoutes.js
│ ├── sockets.js
│ ├── userRoutes.js
│ ├── validateRoutes.js
│ └── utils/
│ └── (utility files)
