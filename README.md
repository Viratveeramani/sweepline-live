# Sweepline Live

1. Create a new GitHub repository and upload every file in this folder (keep the `api` folder).
2. On vercel.com choose Add New > Project, import that repository and press Deploy. No settings needed.
3. Open your Vercel link, paste your Upstox access token, press Save token, type a symbol (for example RELIANCE) and press Predict now.

The token is saved only in your browser and sent to your own /api/candles function. Do not add it as a Vercel environment variable, because then anyone with your link could use it.
Upstox access tokens expire daily. When the page says the token expired, paste a fresh one.
