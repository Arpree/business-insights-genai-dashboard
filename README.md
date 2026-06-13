# Business Insights Dashboard

A lightweight business dashboard with a GenAI insights panel.

## Run locally

```powershell
$env:OPENAI_API_KEY="your_api_key"
node server.js
```

Then open:

`http://localhost:3000`

## Optional environment variables

- `OPENAI_API_KEY`: enables real AI insights
- `OPENAI_MODEL`: optional model override, defaults to `gpt-4.1-mini`
- `PORT`: optional local port, defaults to `3000`

## What GenAI does here

- Summarizes dashboard performance
- Answers natural-language questions about the displayed data
- Highlights risks and opportunities
- Suggests next actions for teams

## Deploy on Render

This repo is ready for Render deployment.

1. Push the repository to GitHub
2. In Render, choose `New +` -> `Blueprint`
3. Select this repository
4. Render will detect `render.yaml`
5. Add your `OPENAI_API_KEY` in the environment settings
6. Deploy and open the generated public URL

If you do not set `OPENAI_API_KEY`, the dashboard still deploys, but the AI panel will use fallback responses instead of live OpenAI output.
