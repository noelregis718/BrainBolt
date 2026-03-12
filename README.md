# 🧠 BrainBolt

### Adaptive Infinite Quiz Platform
**Dynamically adjusts difficulty · Tracks streaks · Runs live leaderboards**

---

[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![Next.js](https://img.shields.io/badge/Next.js-TypeScript-000000?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Persistent-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://postgresql.org)
[![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docker.com)

---

## 📖 Overview

BrainBolt is a high-performance, adaptive infinite quiz platform. It utilizes a dynamic difficulty adjustment engine to serve questions one at a time, ensuring an optimal challenge for every user. The system features real-time leaderboard updates, streak tracking, and optimistic state management.

---

## 🏗️ Technical Architecture

The platform is built on a modern, scalable stack designed for low-latency interactions.

```
┌─────────────────────────────────────┐
│       Frontend  (Next.js + TS)      │
│   SSR Leaderboard · CSR Quiz Page   │
└──────────────────┬──────────────────┘
                   │  gRPC / HTTP
┌──────────────────▼──────────────────┐
│      Backend  (Node.js + Express)   │
│    Adaptive Engine · REST API       │
└──────────┬───────────────┬──────────┘
           │               │
┌──────────▼───────┐ ┌─────▼──────────┐
│   PostgreSQL     │ │     Redis       │
│  Persistent data │ │ Cache · Boards  │
└──────────────────┘ └────────────────┘
```

---

## 🧠 Core Features

- **Adaptive Difficulty Engine:** Real-time difficulty adjustment (Level 1–10) based on streak, momentum, and confidence signals.
- **Scoring Multiplier:** Reward systems that scale with player streaks (up to 2× bonus).
- **Live Leaderboards:** Dual Redis sorted sets for all-time score and highest streak rankings.
- **Strong Consistency:** Row-level locking (`SELECT FOR UPDATE`) and atomic transactions ensure accurate state updates.
- **Idempotency:** Unique submission keys prevent duplicate processing from network retries.

---

## ⚡ Adaptive Algorithm

The platform uses a triple-signal guard to prevent "ping-pong" oscillation in difficulty levels.

### ✅ Scaling Up
Difficulty increases when:
- `streak ≥ 2`
- `momentum ≥ 2`
- `confidence ≥ 10`

### ❌ Scaling Down
Difficulty decreases when:
- `momentum ≤ −2`
- `confidence ≤ −10`

---

## 🏆 API Reference

### `GET /v1/quiz/next`
Fetch the next question tailored to the user's current level.

### `POST /v1/quiz/answer`
Submit an answer with a versioned state to ensure consistency.

```json
{
  "userId": "UUID",
  "questionId": "UUID",
  "answer": "A",
  "stateVersion": 1,
  "idempotencyKey": "unique-uuid"
}
```

---

## 🎨 Technology Stack

| Component | Technology |
| :--- | :--- |
| **Frontend** | Next.js (App Router), TypeScript, Tailwind CSS |
| **Backend** | Node.js, Express, TSX |
| **Database** | PostgreSQL (Persistence), Redis (Leaderboards/Caching) |
| **DevOps** | Docker, Docker Compose |

---

## 🐳 Getting Started

### Prerequisites
- [Docker](https://docker.com) & [Docker Compose](https://docs.docker.com/compose/)

### Installation & Launch

1. **Spin up the stack:**
   ```bash
   docker-compose up --build
   ```

2. **Access local services:**
   - **Frontend:** `http://localhost:3000`
   - **Backend API:** `http://localhost:3001`
   - **Interactive Quiz:** `http://localhost:3000/quiz`

---

## 📞 Contact & Attribution

BrainBolt is maintained by **Noel Regis**.

- **Email:** [noelregis718@gmail.com](mailto:noelregis718@gmail.com)
- **GitHub:** [@noelregis718](https://github.com/noelregis718)
- **Project Link:** [https://github.com/noelregis718/BrainBolt](https://github.com/noelregis718/BrainBolt)

---

Developed with ⚡ by [Noel Regis](https://github.com/noelregis718) · 2026

