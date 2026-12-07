# Paint XP AI Lab v0.11.0

This directory is intentionally isolated from the existing Paint XP app at the repository root.

## Import
Extract the contents of the supplied `Paint_XP_AI_Kit_Clean.zip` directly into this `ai-lab/` directory, preserving the `api/` and `tests/` subfolders. Do not overwrite or delete anything at the repository root.

## Vercel
Create a Vercel project linked to this repository with Root Directory set to `ai-lab`. The project build settings are in `vercel.json`. Use Node.js 22.x.

## Required server-only environment variables
- `OPENAI_API_KEY`: your OpenAI Platform API key.
- `PAINT_AGENT_ACCESS_TOKEN`: a long random private token.
- `ALLOWED_ORIGINS`: initially `*` for first connection testing; later restrict this to the deployed app origin.

Never place the OpenAI API key in HTML, JavaScript shipped to the browser, or GitHub.

## Checks
Run `npm test` from this directory. The supplied kit has 18 automated tests. The app can be used locally without these server variables; they are needed only for cloud AI calls.

This branch does not change the existing production/root app.
