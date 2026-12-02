# Cognitia AI

A full-stack question-answering web application. Users ask a question, receive an answer from Meta's Llama 3.1 8B model served by Groq, and every question and answer is stored in MongoDB Atlas.

## Features

- Single-turn question and answer (each question is answered independently).
- Fast responses from Groq (`llama-3.1-8b-instant`).
- Persistent history of questions and answers in MongoDB Atlas.
- Input validation (questions up to 1,000 characters), error handling, rate limiting and CORS restrictions on the API.
- Deployment configuration for Render (backend) and Vercel (frontend).

## Technology

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, custom CSS |
| Backend | Node.js 18+, Express |
| Database | MongoDB Atlas with Mongoose |
| Language model | Groq SDK, `llama-3.1-8b-instant` |
| Security | CORS, express-rate-limit, input validation |

## Prerequisites

- Node.js 18 or later, with npm
- A [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- A [Groq](https://console.groq.com) API key

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/rmr2024/cognitia-ai-app.git
   cd cognitia-ai-app
   ```

2. Configure and start the backend:

   ```bash
   cd backend
   cp .env.example .env    # set MONGO_URI, GROQ_API_KEY and ALLOWED_ORIGINS
   npm install
   npm run dev
   ```

3. In a second terminal, configure and start the frontend:

   ```bash
   cd frontend
   cp .env.example .env    # set VITE_API_URL to the backend URL
   npm install
   npm run dev
   ```

4. Open the URL printed by Vite, by default `http://localhost:5173`.

## API reference

### `POST /api/ask`

Sends a question to the model and stores the question and answer.

```json
{ "question": "What is a binary search tree?" }
```

### `GET /api/health`

Returns the health status of the API.

## Deployment

The backend is configured for Render (`render.yaml`) and the frontend for Vercel (`frontend/vercel.json`). Step-by-step instructions are in [DEPLOYMENT.md](DEPLOYMENT.md), with a pre-release checklist in [DEPLOYMENT_CHECKLIST.md](DEPLOYMENT_CHECKLIST.md).

## Project structure

```
backend/
  config/db.js                    MongoDB connection
  controllers/queryController.js  Question handling and model call
  models/Query.js                 Mongoose schema
  routes/queryRoutes.js           API routes
  server.js                       Express entry point
frontend/
  src/App.jsx                     Main component
  src/main.jsx                    React entry point
  src/index.css                   Styles
render.yaml                       Render deployment configuration
```
