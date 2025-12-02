# WhatsApp-like Chat Management System (starter)

This repository is a starter scaffold for a WhatsApp-like chat management system integrated with n8n and WhatsApp Cloud API. It includes:

- Backend: Node + Express + TypeScript + Prisma (Postgres)
- Frontend: React + Vite (Settings page included)
- Settings API and UI to manage application-wide configuration (app settings, webhooks, credentials)
- Webhook endpoint for n8n to deliver messages
- Template endpoints for WhatsApp template message management
- JWT auth + seeded admin user

What this starter provides:
- A single Settings page to update:
  - WhatsApp Cloud API credentials
  - n8n webhook url and secret
  - Gemini (or other AI) credentials
  - Default app behavior flags
- Example DB schema for users, settings, contacts, messages, templates
- Seed script to create an admin user (nitin@businessdeploy.com)

Prerequisites
- Node 18+
- pnpm / npm / yarn
- Postgres for production

Quick start (development)
1. Copy .env.example to .env and fill values.
2. Install dependencies:
   - Backend: cd backend && npm install
   - Frontend: cd frontend && npm install
3. Generate Prisma client and migrate DB:
   cd backend
   npx prisma generate
   npx prisma migrate dev --name init
4. Seed admin user (after migration):
   cd backend
   NODE_ENV=development npx ts-node prisma/seed.ts
5. Start backend and frontend:
   - Backend: npm --prefix backend run dev
   - Frontend: npm --prefix frontend run dev

Security note
- The seed creates an admin with the provided email and password. Change the password after first login.
- For production, use secure env values and rotate keys.
