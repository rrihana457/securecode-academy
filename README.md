# SecureCode Academy

Interactive platform to learn secure coding through hands-on challenges (OWASP Top 10).

## Features
- User authentication (signup/login)
- 3 learning modules (SQLi, XSS, Insecure Deserialization)
- Vulnerable code lab with Monaco editor
- Attack simulation & secure fixing
- Sandboxed code execution (vm2)
- Gamified progress tracking

## Tech Stack
- Frontend: React, Monaco Editor, CSS
- Backend: Node.js, Express, vm2
- Database: In-memory (for demo)

## Setup
```bash
# Backend
cd server
npm install
npm run dev   # runs on port 5000

# Frontend
cd client
npm install
npm run dev   # runs on port 5173
