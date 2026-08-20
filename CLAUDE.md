# MM Freediving Backend

Tiny FastAPI service powering the chat bubble on mmfreediving.com and handling contact form emails.

## Architecture

- **main.py**: Single file containing all routes, email logic, and AI prompts
  - `/` (GET): Health check with email status
  - `/chat` (POST): Session-based chat using Claude
  - `/contact` (POST): Contact form submission; AI drafts reply, optionally auto-sends via Brevo

## Email

Emails are sent via **Brevo's transactional email HTTP API** (not SMTP), avoiding port blocking on Render's free tier.

- `send_email(to, subject, body, reply_to=None)`: Posts to `https://api.brevo.com/v3/smtp/email`
  - Raises exception on non-2xx response (callers handle gracefully)
  - Requires `BREVO_API_KEY` and `SENDER_EMAIL` environment variables

Email flow:
1. Visitor submits contact form with their email
2. `generate_email_reply()` uses Claude to draft a response
3. If `AUTO_SEND=false`: Draft emailed to `OWNER_EMAIL` for manual review/send
4. If `AUTO_SEND=true`: Draft sent directly to visitor; copy to owner

## Environment Variables

### Required
- `ANTHROPIC_API_KEY`: Anthropic API key (Claude access)
- `BREVO_API_KEY`: Brevo transactional email API key
- `SENDER_EMAIL`: Verified sender email address in Brevo

### Optional
- `CLAUDE_MODEL`: Default `claude-haiku-4-5-20251001`
- `ALLOWED_ORIGIN`: Default `https://mmfreediving.com`
- `OWNER_EMAIL`: Default = `SENDER_EMAIL`
- `AUTO_SEND`: Default `false`; set to `true` to auto-send replies to visitors

## Key Files

- `main.py`: All code
- `requirements.txt`: Python dependencies (FastAPI, Uvicorn, Anthropic SDK, Pydantic)
- `README.md`: Deployment guide and email setup
- `CLAUDE.md`: This file

## Testing

No automated tests (in-memory history, external API calls). To test:
- Start the server: `uvicorn main:app --reload`
- Open `http://localhost:8000/` to see health JSON
- POST to `/chat` with `{"session_id": "test", "message": "..."}`
- POST to `/contact` to trigger email flow (requires env vars)

## Notes

- Conversation history is in-memory (resets on restart)
- Course facts are hardcoded in `SYSTEM_PROMPT` and `KNOWLEDGE` — update them directly
- Reply-To headers use visitor email for owner emails (so replies go back to visitor)
