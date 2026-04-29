# Flipbook SaaS

Turn photo sequences into motion instantly.

## ✨ Features
- Real-time playback preview
- High-speed batch processing
- One-click MP4 export (FFmpeg)
- Stripe billing (subscription + pay-per-export)
- Queue-based rendering
- Dashboard with usage tracking

## 🚀 Tech Stack
- Frontend: React + Tailwind
- Backend: Node.js + Express
- Video: FFmpeg
- Queue: BullMQ + Redis
- Payments: Stripe

## 🧪 Local Development

### Client
cd client
npm install
npm run dev

### Server
cd server
npm install
node index.js

### Worker
node worker.js

## 🌐 Deployment
- Frontend: Vercel
- Backend: Railway
- Redis: Managed (Railway/Upstash)

## 📌 Notes
This is an early-stage SaaS foundation. Before production:
- Replace in-memory DB with PostgreSQL
- Move storage to S3
- Add rate limiting and security hardening# Flipbook-saas
High-speed flipbook generator for photographers. Turn image sequences into motion instantly with real-time playback control, batch processing, and one-click export. Built with React, Node.js, FFmpeg, and Stripe.
