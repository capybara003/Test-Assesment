# Test Project

Starter scaffold for a small chat backend/frontend demo. Use this as a coding exercise platform

## Repository Layout
- `api/` – Express backend (messages, file uploads)
- `app/` – React frontend scaffold

## Prerequisites
- Node.js 22+
- pnpm (recommended) or npm

## Quick Start
```bash
# backend
cd api
cp env.example .env     # set Pusher credentials (optional)
pnpm install
pnpm dev                # starts on http://localhost:3001

# frontend
cd ../app
cp env.example .env     # set Pusher credentials (optional)
pnpm install
pnpm dev                # starts on http://localhost:3000
```

**Note:** No database setup required! The app uses in-memory storage for messages. Messages will be lost on server restart, but file uploads persist.

## Simple Challenges

1) **Real-time messages with Pusher (backend + frontend)**  
   - Wire up Pusher on the backend to publish `new-message` and `message-deleted` events when messages are created/deleted.  
   - On the frontend, initialize Pusher and subscribe to the same channel/events to live-update the message list (append on new-message, remove on message-deleted).  
   - Add `.env` entries for Pusher keys (backend + frontend) and document how to run with them.

2) **Message search endpoint + realtime filter (backend + frontend)**  
   - Add `GET /api/messages/search?q=term` (case-insensitive, newest first, non-empty `q`, max 100 results).  
   - Add a search input in the UI that hits this endpoint with a 300ms debounce and shows loading/empty states.  
   - When not searching, keep showing the live Pusher-powered feed from Challenge 1; when searching, show filtered results without breaking realtime updates once the search is cleared.

## Completed Implementation

Both challenges have been implemented:

### Challenge 1: Real-time Messages with Pusher

- **Backend**: Pusher is initialized in `server.js` when credentials are provided in `.env`. Events are published to the `chat-channel` on message create/delete.
- **Frontend**: Pusher client initializes on app load and subscribes to `chat-channel`. Messages are updated in real-time when `new-message` or `message-deleted` events are received.
- **Configuration**: Set `PUSHER_APP_ID`, `PUSHER_KEY`, `PUSHER_SECRET`, and `PUSHER_CLUSTER` in both `api/.env` and `app/.env` files. The app works without Pusher but real-time updates won't be available.

### Challenge 2: Message Search

- **Backend**: Search endpoint `GET /api/messages/search?q=term` implemented in `routes/messages.js`. Returns case-insensitive results, sorted newest first, max 100 results.
- **Frontend**: Search input added to UI with 300ms debounce. Shows loading state while searching and empty state when no results found. When search is cleared, the live Pusher feed resumes automatically.
- **Integration**: Search results are displayed when query is active; otherwise the live message feed is shown. Real-time updates continue in the background and are visible once search is cleared.

## Submission Guidelines

After completing your challenges:

1. **Update README**: Document which challenges you completed and any additional setup required
2. **Submit Your Work**:
   - Add this repository to your GitHub account
   - Send an email to the hugo@findock.xyz with the repository link
   - We will review your submission and get back to you

**Important Notes:**
- **Quality over quantity**: It's better to complete fewer challenges well than many challenges poorly. Focus on demonstrating your understanding of the stack and best practices.
- **No AI Tools**: Please do not use AI tools like ChatGPT or Copilot for this assessment. We want to evaluate your own coding abilities and problem-solving skills.
