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