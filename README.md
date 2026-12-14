# Analytica

An AI-powered learning platform for aspiring data analysts. Analytica turns real-world datasets into guided analytics projects, with an AI mentor and feedback that reflects how professional analysts think.

**[Live app](https://analytica-app-flame.vercel.app/)** · **[Case study](https://obasantomime.vercel.app/work/analytica)**

![Analytica landing page](docs/images/landing.jpg)

## What it does

- **Real projects from real data.** Each project starts from a World Bank Data API indicator, country and time window. Gemini turns a cleaned summary of the data into a business brief, a falsifiable hypothesis and five to seven questions, each tagged with the skill it trains.
- **Fresh datasets.** Project generation holds dataset repetition to roughly 2%, so learners keep meeting new data and build broader context.
- **Graded feedback.** A second Gemini pass reviews each submission like a senior analyst: an overall grade, scores across cleaning, visualisation, storytelling, statistical awareness and insight, and an ideal answer for every question.
- **A skill profile that shows growth.** Scores feed a skill radar as a moving average, so one great or poor project nudges the profile instead of resetting it.
- **A grounded mentor.** The AI mentor beside each project reasons only from that project's dataset summary and says so when a question needs more data.

![AI feedback with an overall grade and per-skill scores](docs/images/feedback.jpg)

## How it is built

- **Next.js (App Router) and TypeScript** across the marketing site, onboarding, dashboard and API routes.
- **PostgreSQL with Prisma** for users, projects, submissions and skill history.
- **NextAuth** with Google and email/password sign-in, and protected sessions.
- **Gemini (`@google/genai`)** for project generation, feedback and mentoring. Output is generated against a JSON schema derived from the same Zod schema that validates it, so malformed AI output is rejected instead of rendering half a project.
- **On-demand CSV export.** Projects store the dataset query, not the data, so downloads are rebuilt from the World Bank source when requested.
- **Framer Motion** for a scrollytelling landing page, and **Recharts** for the skill radar and charts.

## Running locally

```bash
npm install
cp .env.example .env   # then fill in the values below
npx prisma migrate dev
npm run dev            # http://localhost:3000
```

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `NEXTAUTH_SECRET`, `NEXTAUTH_URL` | NextAuth session signing and base URL |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google OAuth sign-in |
| `GOOGLE_GENAI_API_KEY` | Gemini API key |

## Author

Built solo, from product design to deployment, by [Tomilola Obasan](https://obasantomime.vercel.app/).
