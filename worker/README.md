# Khata AI proxy (free, ~5 minutes)

Lets every app user ask free-form AI questions without their own API key.
The Gemini key stays on this server, never in the app.

1. Get a Gemini API key at https://aistudio.google.com (owner only, once).
2. Cloudflare dashboard -> Workers & Pages -> Create -> "Hello World" Worker -> Deploy.
3. Click Edit code, replace everything with `worker.js` from this folder, Deploy.
4. Settings -> Variables and Secrets -> add secret `GEMINI_API_KEY` = your key.
5. Copy the worker URL (like https://khata-ai.yourname.workers.dev).
6. In `index.html` set `const AI_PROXY="<that url>"`, commit, push.

Limits: Cloudflare free plan allows 100,000 requests/day. The Gemini free tier has its own
per-minute/per-day limits shared by ALL users. Check Google's current terms: free-tier
content may be used to improve Google products, so move to a paid Gemini tier before
serving other people's financial data at scale.
