# NoteScape

An AI study workspace that turns books, notes and tutorials into personalised notes, flashcards and chat.

## Learning modes

- **Socrates:** plain explanations and examples for a new topic
- **Aristotle:** depth for research
- **Plato:** exam preparation

## Features

Source viewer beside generated notes, chat over your material, flashcards, streaks and progress, and shareable notebooks.

## Stack

React 19, TypeScript, Vite, Tailwind, Clerk (auth), Express, MongoDB, Google Gemini.

## Run it

> API keys are not included. Copy the example env file (or create `.env`) and add your own.

```bash
cd backend && npm install && node server.js   # MONGODB_URI, GEMINI_API_KEY
```

```bash
cd frontend && npm install && npm run dev      # see .env.example
```
