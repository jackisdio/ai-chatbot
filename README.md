# AI Chatbot Website

A beautiful AI chatbot powered by Claude (Anthropic), with a Node.js backend and a dark-themed frontend.

## Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Add your API key
Copy `.env.example` to `.env` and paste your Anthropic API key:
```bash
cp .env.example .env
```
Then edit `.env`:
```
ANTHROPIC_API_KEY=sk-ant-...
```
Get your key at: https://console.anthropic.com/

### 3. Run the server
```bash
npm start
```
Or with auto-restart on file changes:
```bash
npm run dev
```

### 4. Open the chatbot
Visit http://localhost:3000 in your browser.

---

## File Structure
```
chatbot-website/
├── server.js          # Express backend (proxies Anthropic API)
├── package.json
├── .env.example       # Copy to .env and add your API key
└── public/
    └── index.html     # Frontend chatbot UI
```

## Customising
- **Bot name/persona**: Edit the `system` prompt in `public/index.html` (line ~185) and `server.js`.
- **Model**: Change `claude-sonnet-4-20250514` in `server.js` to another model.
- **Port**: Set `PORT` in your `.env` file.

## Deploying
Works on any Node.js host: Railway, Render, Fly.io, Heroku, or a VPS.
Set the `ANTHROPIC_API_KEY` environment variable in your host's dashboard.

## Requirements
- Node.js 18+
