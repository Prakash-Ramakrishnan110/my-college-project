# AI-Based Assignment Management System

## Overview
A full-stack, production-ready web application with a modern UI, secure backend, AI-powered evaluation, learning support, analytics, and automation.

## Tech Stack
- **Frontend**: React (Vite), Tailwind CSS, Framer Motion
- **Backend**: Node.js, Express
- **Database**: Mock JSON DB (Simulating Supabase for portability)
- **AI**: Simulated NLP Evaluation engine with Plagiarism detection

## Features
### 1. User Roles
- **Staff**: Create assignments, View class analytics, Review submissions.
- **Student**: View tasks, Upload assignments (PDF/Text), Get Instant AI Feedback.

### 2. AI Engine
- Autoscores assignments based on key phrases and length.
- checks for plagiarism (simulated).
- Generates personalized feedback.

### 3. Student Learning Module
- "Learning Hub" with recommended topics.
- Interactive Practice Arena with instant feedback.

## Quick Start
The project is already set up and running.

**Demo Credentials**:
- **Staff**: `staff@test.com` / `123456`
- **Student**: `student@test.com` / `123456`

### Manual Run
If you need to restart:

**Server**:
```bash
cd server
npm start
```
(Runs on Port 5000)

**Client**:
```bash
cd client
npm run dev
```
(Runs on Port 5173 or next available)

## Automation & Notifications
- WhatsApp notifications are simulated in the backend console upon submission.
- Integration points for n8n webhooks are provided in `server/utils/notification.js`.
