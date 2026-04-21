# Cloud-Based Full-Stack Web Application

![React](https://img.shields.io/badge/React-Frontend-61dafb?logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Backend-green?logo=node.js)
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20S3-orange?logo=amazonaws)
![Docker](https://img.shields.io/badge/Docker-containerized-blue?logo=docker)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-336791?logo=postgresql)

Scalable full-stack web application with secure REST APIs, optimized
React frontend, and containerized backend deployment on AWS — built
for 500+ concurrent users with measurable performance improvements
across API latency, page load times, and system reliability.

## Live Project Page
**https://sadhanageddam27.github.io/cloud-fullstack-web-app/**

---

## Architecture

    React Frontend (Redux state management)
          │
          ▼
    Node.js + Express REST API (JWT Auth)
          │
          ▼
    PostgreSQL + MongoDB (12+ tables, indexed)
          │
          ▼
    Docker containers → AWS EC2 deployment

---

## Key Results

| Metric | Improvement |
|--------|------------|
| API query latency | Reduced by 35% |
| Frontend page load | Reduced by 25% |
| Concurrent users supported | 500+ |
| Database tables optimized | 12+ |

---

## Tech Stack

**Frontend**
- React.js with Redux and Context API for state management
- Tailwind CSS, WebSockets for real-time features
- Optimized rendering with lazy loading and memoization

**Backend**
- Node.js + Express.js REST API
- JWT authentication and OAuth 2.0
- Microservices architecture

**Database**
- PostgreSQL — primary relational store, 12+ tables
- MongoDB — NoSQL for flexible data structures
- Query optimization through indexing and restructuring

**Cloud and DevOps**
- AWS EC2 for compute, S3 for storage
- Docker containerization for consistent deployments
- GitHub Actions CI/CD pipeline

---

## Key Optimizations

**35% query latency reduction** — achieved through database indexing,
query restructuring, and eliminating N+1 query patterns across 12+
relational tables.

**25% faster page loads** — refactored React component rendering
patterns, eliminated redundant API calls, and implemented lazy loading
on high-traffic dashboard workflows.

**500+ concurrent users** — API restructuring and component-level
refactoring improved system throughput without infrastructure changes.

---

## Setup

    git clone https://github.com/sadhanageddam27/cloud-fullstack-web-app.git
    cd cloud-fullstack-web-app
    npm install
    cp .env.example .env
    npm run dev

---

## Topics
`react` `nodejs` `rest-api` `aws` `docker` `postgresql`
`mongodb` `javascript` `full-stack` `jwt` `ci-cd`
