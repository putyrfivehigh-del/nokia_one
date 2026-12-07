# Nokia One — academic concept prototype
Unofficial, fictional demonstration. No affiliation with Nokia. Vanilla web frontend and Vercel Node serverless function; no package installation required for the static interface. The simplified stack is deliberate.

## Deploy
1. Extract the ZIP. Upload the contents (including api/ and vercel.json) to a GitHub repository. Do not upload real keys.
2. Import the repo on Vercel as Other/no framework. Keep the root at the folder containing index.html. No build command required; output directory should be the project root/default for Other.
3. In Vercel project Settings > Environment Variables, configure GEMINI_API_KEY and optionally GROQ_API_KEY. Set GEMINI_MODEL and GROQ_MODEL to models available in your account if defaults are unavailable. Redeploy after changes.
4. Strongly recommended: set DEMO_ACCESS_CODE to a private presentation code. Enter it in the app Settings on each demo device. This is a simple shared-secret gate, not full authentication or robust rate limiting. Do not expose an unrestricted paid API publicly. Use provider quota limits, and disable keys after the demonstration.
5. Open deployed URL on a phone; use Chrome or another compatible browser. Allow microphone permission. Speech recognition and language voices vary by platform and may require internet. Typed input always works.

## Local preview
Run `python -m http.server 8000` in this folder and open http://localhost:8000. This serves the local tools only. To test live serverless AI locally, use `npx vercel dev` with your own Vercel setup and environment variables. Never put keys in client JavaScript.

## Live demonstration
- Focus: Add task Revise organic chemistry; confirm; open Tasks. Ask for a 45-day revision plan (live AI if configured, labelled sample fallback otherwise). Start focus for 45 minutes; confirm and open Focus.
- Life: Plan my day; confirm and open Tasks. Save notes and complete tasks.
- Bharat: set Hindi voice language in Settings. Ask “ये बिजली का बिल समझाओ” for fictional sample; attach a fictional bill image and ask for explanation with Gemini configured. Read aloud. Use larger text.
- Trade: ask “आज कितनी बिक्री हुई?” (₹2,650 initial demo total). Record sale 250 and confirm; ask again (₹2,900). Open CRM, draft reminder, inspect Stock and update quantities.
- Reset demo data on desktop sidebar before presenting; on mobile use browser site-data clearing if necessary.

## Implementation and limits
Local tasks, notes, timer, sales ledger, CRM and stock persist via localStorage. AI uses structured JSON action proposals, validated server-side and confirmed client-side. Live AI is optional and untested without credentials. Browser microphone, camera upload, speech synthesis and PWA support require target-device testing. No real calls, payments, private messages, device-wide app blocking or system-level controls. No real customer data or bills; AI providers receive submitted context and images. Offline cache available after initial successful load where supported. No guarantee of provider free quotas. No backend database or multi-user synchronisation. Not production security.
