# Hina CORU Trainer

A Vercel-ready interactive study app for Hina Ashraf's CORU Aptitude Test preparation.

## What is included

- 30 interactive daily study modules
- Daily learning outcomes, study content, practice cases and sample answers
- Browser-saved checklist progress using localStorage
- Answer workspace for each day
- AI tutor panel connected through a secure server route
- Resource library with local PDFs and external links
- Print view for the current day

## Tech stack

- Next.js App Router
- React
- TypeScript
- OpenAI JavaScript SDK
- Vercel deployment

## Local setup

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000.

## Add ChatGPT / OpenAI tutor integration

Create an OpenAI API key and add it to `.env.local` locally:

```bash
OPENAI_API_KEY=sk-your-key-here
OPENAI_MODEL=gpt-4.1-mini
```

The tutor uses `/app/api/tutor/route.ts`. The key is read only on the server. It is not exposed to the browser.

## Deploy to Vercel

1. Create a new GitHub repository.
2. Upload all files from this folder.
3. Go to Vercel and import the GitHub repository.
4. Add these environment variables in Vercel Project Settings:
   - `OPENAI_API_KEY`
   - `OPENAI_MODEL` (optional)
5. Deploy.

Vercel supports Next.js with zero configuration. Environment variables are configured in the Vercel dashboard and become available to server-side code during deployment and function execution.

## Suggested GitHub commands

```bash
git init
git add .
git commit -m "Initial Hina CORU trainer app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/hina-coru-trainer.git
git push -u origin main
```

## Important notes

- Do not commit `.env` or `.env.local`.
- The app includes local resource files in `public/resources`.
- The AI tutor is a coaching tool. It should not replace official CORU, UCD, HSE or clinical guidance.
- For final clinical claims, check the linked official guidance and literature.
