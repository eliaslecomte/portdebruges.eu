# Port de Bruges

Weather and wind dashboard for kitesurfing in Zeebrugge: Next.js with the Pages
Router, Tailwind 4 and SWR. Pushing to `main` deploys production on Vercel.

- `meetnet/`, `openWeather/` and `windfinder/` each own one data source: API
  client, parsing and components. Shared code is in `core/`.
- `pages/index.tsx` fetches the data on the server and revalidates hourly.
- Copy `.env.local.example` to `.env.local` for the API keys. Set
  `WINDFINDER_USE_MOCK=true` to use mock Windfinder data. The build fails while
  prerendering `/` without a real `OPENWEATHER_API_KEY`.
- There are no tests or CI. Verify with `npx tsc --noEmit`, `npx eslint .` and,
  when the keys are available, `npm run build`. `npm run lint` rewrites files.

Commit scopes: `meetnet`, `openweather`, `windfinder`, `core`, `ui`, `pages`,
`api`, `styles`, `build`, `deps`, `lint`, `analytics`.

Before finishing work, follow the
[apply-guidelines skill](.agents/skills/apply-guidelines/SKILL.md).

Read `.agents/skills/update-dependencies/SKILL.md` before updating dependencies.
