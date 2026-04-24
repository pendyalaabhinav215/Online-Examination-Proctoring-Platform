# Online Examination & Proctoring Platform

A starter full-stack platform for secure online exams with timed assessments, question banks, webcam-based proctoring, automated evaluation, and result analytics.

## Stack

- React.js + Vite
- Node.js + Express
- PostgreSQL
- WebRTC + Socket.IO signaling

## Project Structure

- `client/` React application for candidates and administrators
- `server/` API, analytics, evaluation logic, and WebRTC signaling
- `server/db/schema.sql` PostgreSQL schema
- `server/db/seed.sql` Sample data for local testing

## Key Features

- Timed exams with section countdowns
- Question bank management with tags and difficulty
- Webcam-based proctoring with event logging
- Automatic scoring for objective questions
- Analytics endpoints for performance trends and exam outcomes

## Quick Start

1. Install dependencies:

```bash
npm install
```

2. Create a PostgreSQL database and run:

```bash
psql -d online_exam -f server/db/schema.sql
psql -d online_exam -f server/db/seed.sql
```

3. Copy environment settings:

```bash
cp server/.env.example server/.env
```

4. Start the API:

```bash
npm run dev:server
```

5. Start the client in another terminal:

```bash
npm run dev:client
```

## Notes

- Proctoring currently logs candidate-side webcam, tab-switch, and focus-loss events, and includes a Socket.IO room for live monitoring extensions.
- WebRTC peer setup is scaffolded for live invigilation workflows and can be extended with TURN/STUN configuration for production.
- Automated evaluation covers MCQ questions and leaves room for descriptive/manual review pipelines.
