---
layout: project
type: project
image: img/luckybets.png
title: "LuckyBets Sandbox"
# All dates must be YYYY-MM-DD format!
date: 2026-12-27
published: true
labels:
  - MERN Stack
  - API Integration
  - Vercel
  - Render
summary: "A full-stack MERN sandbox demonstrating live API integration, stateful interactive systems, and production deployment."
---

<img class="img-fluid" src="../img/luckybets.png" alt="IMAGE" width="200">

> **⚠️ Sandbox / Technical Demo:** This is a play-money environment. No real deposits or withdrawals. Live odds are fetched via API for demonstration purposes only.

## Overview
LuckyBets is a full-stack web application built to demonstrate the ability to integrate live third-party APIs, build stateful interactive UIs, and deploy a split-architecture system to production. 

While the UI mimics a sportsbook and casino environment, the core engineering challenge was building a robust MERN (MongoDB, Express, React, Node.js) backend capable of handling user CRUD operations, fetching and normalizing real-time sports data, and rendering complex interactive games on the frontend.

## Key Technical Achievements

### 1. Live API Integration
The sportsbook module doesn't use mock data. It integrates with live sports-data APIs to fetch real fixtures (A-League, EFL Cup, Bundesliga), normalize the JSON responses, and render them into a functional, multi-leg bet slip with dynamic odds calculation.

### 2. Stateful Interactive Systems
The platform features several custom-built interactive games, each requiring distinct state management:
- **Horse Race Simulator:** Canvas-based animation with configurable lap counts and randomized outcomes.
- **LSL Coin Toss:** A state machine tracking win/loss streaks and balance updates.
- **8-Ball Pool:** Physics-based interaction and scoring logic.

### 3. Production Deployment & Routing
The application uses a modern split-architecture deployment:
- **Frontend:** Hosted on Vercel for optimal React performance and global CDN delivery.
- **Backend:** Hosted on Render to manage the Node.js/Express API and MongoDB connections.
- **Routing:** A custom short domain (`luckybets.gt.tc`) is managed via InfinityFree to provide a clean, memorable entry point that redirects to the Vercel deployment.

## Architecture & Next Steps
Currently, game balances are intentionally decoupled (e.g., the race uses LSL100, the coin toss uses 1000 LSL). This was a deliberate architectural choice to isolate game logic during the sandbox phase. 

The next planned iteration is to implement a **Unified Wallet & Payment Orchestration Layer**, which will abstract the balance into a single ledger service, allowing seamless transitions between games and preparing the system for real-world payment gateway integration (M-PESA, EcoCash) once regulatory licensing is secured.

## Try the Demo
- **Frontend:** [luckybet-rho.vercel.app](https://luckybet-rho.vercel.app)
- **Short Link:** [luckybets.gt.tc](https://luckybets.gt.tc)
