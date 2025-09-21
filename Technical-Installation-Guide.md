# 1. Introduction
ELO Learning is a gamified mathematics learning platform designed to match learners
based on their skill level using the ELO rating algorithm. The system is composed of:
* A React + Next.js frontend
* A Node.js + Express backend
* A PostgreSQL database
* A CI/CD pipeline using GitHub Actions
This document provides comprehensive setup instructions for developers or testers wishing
to run the system locally, or access the deployed version at [elo-learning.co.za](https://elo-learning.co.za/)

# 2. Prerequisites
Ensure the following tools are installed on your system:
| **Tool**               | **Version**  | **Installation Guide**      |
|-------------------------|--------------|-----------------------------|
| Node.js                 | >= 16.x      | [nodejs.org](https://nodejs.org) |
| Yarn (or npm)           | Latest       | `npm install -g yarn`       |
| Git                     | Latest       | [git-scm.com](https://git-scm.com) |
| PostgreSQL              | >= 13.x      | [postgresql.org](https://postgresql.org) |
| Docker (Optional)       | Latest       | [docker.com](https://docker.com) |
| Supabase CLI (Optional) | Latest       | [supabase.com](https://supabase.com) |

# 3. Installation

## 3.1 Clone the Repositories

**HTTP:**
```bash
git clone https://github.com/COS301-SE-2025/ELO-Learning.git
cd ELO-Learning
```

**SSH (recommended):**
```bash
git clone git@github.com:COS301-SE-2025/ELO-Learning.git
cd ELO-Learning
```

## 3.2 Backend Setup
```bash
cd backend
# Create a .env file manually in the backend directory and add your DB
# credentials, ports, and secrets

# Install dependencies
npm install

# Start development server
node src/server.js
```

## 3.3 Frontend Setup
```bash
cd frontend
# Create a .env file manually in the frontend directory and set
# NEXT_PUBLIC_API_URL to your backend URL

# Install dependencies
yarn install
yarn build

# Start development server
yarn dev
```

## 4. Deployment / Running
4.1 Vercel Deployment
The application has been deployed and is accessible at: [https://elo-learning.co.za](https://elo-learning.co.za).
(If re-deployment is required, please refer to the hosting provider’s documentation or
DevOps team instructions.)

## 4.2 Render Deployment
The services used by the application are deployed and accessible at:[https://elo-learning.onrender.com](https://elo-learning.onrender.com)

## 4.3 CI/CD
All commits to the development branch trigger GitHub Actions which:
* Run backend and frontend lint tests
* Execute Jest unit tests for backend
* Run Cypress integration tests for frontend
* Validate database schema sync

All commits to the main branch trigger GitHub Actions which:
* Run backend and frontend lint tests
* Execute Jest unit tests for backend
* Run Cypress integration tests for frontend
* Validate database schema sync
* Deploy to Vercel
* Deploy the backend to render

## 4.3 Testing
```# Backend (Jest)
cd backend
npm test
# Frontend (Cypress)*
cd frontend
npx cypress open
```

Ensure Cypress is properly configured with the base URL pointing to your local or deployed
frontend instance. For the Cypress tests to run, it is required that the frontend be running.

5. Additional Notes

* Use Supabase or pgAdmin to inspect or manually edit the PostgreSQL database.
* Use Postman to test REST API endpoints (/api/...).
* Refer to the [User Manual](https://drive.google.com/file/d/1_ukigKbH-mRQ3RIWRLJBoKM6OxOwE7HE/view) for usage instructions after deployment.
