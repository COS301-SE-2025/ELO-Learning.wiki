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

