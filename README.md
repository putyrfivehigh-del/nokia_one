# Nokia One / V2
Unofficial academic smartphone concept. Four working browser modes: Life, Focus, Bharat, Trade. Light/dark/system themes, onboarding, local tasks, notes, timers, fictional sales, CRM, stock, voice input/output when browser supports them, image upload and live AI proposals with confirmation.

## Vercel
Import this repository (not its ZIP). Framework preset Other; root ./; leave build/output overrides disabled. The actual api/assistant.js function is at repository root. No custom functions glob. Set GEMINI_API_KEY and GEMINI_MODEL (gemini-3.5-flash-lite); optional GEMINI_FALLBACK_MODEL (gemini-3.1-flash-lite), GROQ_API_KEY, GROQ_MODEL, DEMO_ACCESS_CODE. Use Production and Preview. Verify model IDs in AI Studio; quotas and API access can change. Redeploy after environment changes. Never commit secrets.

## Test
Open Preview, choose mode, switch theme, add task, start timer, record sale, verify updated sales, ask a novel question, attach a fictional bill, test mic and read aloud. Enter classroom code in Settings if configured. Local functions are not live LLM requests. Gemini fallback is sequential, not a global queue; simultaneous requests may hit quotas. Offline app shell works after caching; speech may require network. Use only fictional data; no real payments, calls or OS restrictions. Browser and live deployment testing required. Public demo should use access code; it is not a per-user rate limiter.

## Presentation
Choose experience and Presentation view. Reset demo via Settings. All data stored per browser. No actual Nokia affiliation.
