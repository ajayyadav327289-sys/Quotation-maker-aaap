# Security Notes

1. Never commit `.env` to GitHub.
2. If an API key was pasted in chat, GitHub, or any public place, revoke it immediately and create a new key.
3. Do not use `REACT_APP_GEMINI_API_KEY` in production because frontend environment variables become visible in the browser.
4. This project uses `GEMINI_API_KEY` only in `server/index.js`.
5. Deploy the backend to a secure hosting provider and store the API key in environment variables.
