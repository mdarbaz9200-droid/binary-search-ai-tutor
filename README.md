# Binary Search Socratic Tutor

An AI-powered Socratic tutor for Binary Search, grounded strictly in the Binary Search Concept Card with server-enforced interaction limits.

## Tech Stack
- **Frontend:** HTML, CSS, Vanilla JavaScript
- **Backend:** Node.js, Express
- **AI Model:** Google Gemini API (`gemini-3.5-flash-lite`) via secure server-side proxy

## Setup Instructions
1. Clone the repository and run `npm install`.
2. Create a `.env` file with `GEMINI_API_KEY=your_key`.
3. Run `npm start` and open `http://localhost:3000`.

## AI & Prompt Architecture
- The system prompt grounds all assessments and hints in the supplied Binary Search Concept Card.
- Gemini returns structured JSON (`action_type`, `misconception`, `tutor_message`, `understanding_level`, `assessment_reason`, `next_step`).
- Turn limits (max 3), hint limits (max 2), clarification limits (max 1), and Show Solution rules are enforced in server state.
- Prompt-injection attempts and off-topic messages are redirected without consuming hints.
- Includes a clearly labeled fallback response if the AI provider is unavailable.

## Known Limitations
- Uses in-memory session state for single-run evaluation (resets via Start New Run).