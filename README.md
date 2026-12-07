# LandGuide — frontend

The web app for [LandGuide](https://github.com/keteone-dv/LandGuide): look up a land plot in Georgia by its cadastral code, see its zoning and building coefficients, and ask legal questions answered from the real zoning regulation with a cited source.

🔗 **Live:** [landguide-frontend.vercel.app](https://landguide-frontend.vercel.app) · **Backend (LangGraph agents, FastAPI):** [LandGuide](https://github.com/keteone-dv/LandGuide)

The interface is in Georgian.

## Pages

| Route | What it does |
|---|---|
| `/` | Landing page: what LandGuide does, how it works, plans |
| `/demo` | Enter a 10-digit cadastral code and choose the Regular or Pro plan; shows plot data, or zoning and K1/K2/K3 coefficients for Pro |
| `/demo/chat?code=…` | Legal Q&A about the plot. Each answer shows its source clause from the regulation and a fixed advisory notice |

## How it talks to the backend

`lib/api.ts` sends one `POST /api/query` request with the cadastral code, the plan and an optional question. The backend's agents do the lookup, the calculations and the grounded legal answer; the frontend only renders the result.

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · lucide-react · deployed on Vercel

## Run locally

Start the [backend](https://github.com/keteone-dv/LandGuide) first, then:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

The app calls `http://127.0.0.1:8000` by default. To point it at another backend, set:

```bash
NEXT_PUBLIC_API_URL=https://your-backend-url
```

---

Final project of EduCity's 3-month programming course, by [Ketevan Davitadze](https://www.linkedin.com/in/ketevan-davitadze-8507a2330).
