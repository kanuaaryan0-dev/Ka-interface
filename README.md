# KA — Personal AI Interface

KA is a mobile-friendly holographic assistant interface hosted with GitHub Pages.

## Current features
- Futuristic blue holographic dashboard and animated core
- Browser-based camera sensor lab (hand, pose and object models)
- Conversational chat panel for KA
- Secure backend code in `worker/index.js`
- Wikipedia search support in the backend

## Publish the website
GitHub Pages should use the `main` branch and `/(root)`:
https://kanuaaryan0-dev.github.io/Ka-interface/

## Connect KA's AI brain

The website code is ready, but the AI is not live until the Cloudflare Worker is deployed and its Gemini secret is added.

### 1. Create a Gemini API key
1. Open https://aistudio.google.com/apikey and sign in with a Google account.
2. Create an API key.
3. Keep it private. Do not paste it into GitHub, this website, or a chat.

Google's Gemini API has a free tier for selected models, with usage limits. Google says free-tier prompts and responses may be used to improve its products. Check current terms and limits before sending private information.

### 2. Create the secure Cloudflare Worker
1. Open https://dash.cloudflare.com/ and sign in or create a free account.
2. Open **Workers & Pages**.
3. Choose **Create application** → **Create Worker** and deploy the starter Worker.
4. Open the Worker editor (Edit code).
5. In this repository, open `worker/index.js`, copy all its code, and replace the starter code in the Cloudflare editor.
6. Save and deploy. Your Worker will have an address ending in `.workers.dev`.

### 3. Add the Gemini key as a secret
1. In Cloudflare, open your Worker → **Settings** → **Variables and Secrets**.
2. Choose **Add** and select **Secret**.
3. Set the variable name to `GEMINI_API_KEY`.
4. Paste the Gemini API key as the secret value, then save and deploy.

Never use a plain text variable for the API key. Cloudflare Secrets are encrypted and hidden after being saved.

### 4. Connect the website to the Worker
1. Open https://kanuaaryan0-dev.github.io/Ka-interface/ in Chrome.
2. Find **Talk with KA**.
3. Paste your Worker URL (the `.workers.dev` address) into **Secure KA service URL**.
4. Tap **Save service URL**, then send KA a message.

The Worker only accepts requests from this GitHub Pages site. It uses Gemini 3.8 Flash and can query Wikipedia when a question looks like a lookup or research request.

## Privacy and limitations
- The Gemini key stays in Cloudflare, not in the public GitHub repository.
- Messages sent to KA are sent to Google Gemini through the Worker. Do not send passwords or sensitive private information.
- The conversation history is kept in the current browser page session and is not saved as a long-term memory.
- The camera sensor code remains browser-side and is not part of the AI chat request.
- Free API usage has quotas and may be temporarily rate-limited.
