# EstateHub

A responsive rental and property-management platform built with React, Vite, Tailwind CSS v4 and React Router. EstateHub combines property discovery, applications, visit requests and role-specific tenant/owner dashboards in a calm, premium interface.
https://estatehub-vggqsvhf.manus.space
> **Sample-data mode is ready to use.** Supabase credentials were not added to this project, so authentication and rental activity currently use the local demo experience. Add the two browser-safe Supabase variables below to enable live accounts and database persistence. All listings and people shown in sample mode are illustrative, not real offers or users.

## What’s included
https://estatehub-vggqsvhf.manus.space
- Home, Properties, Property Details, Visit Booking, Login/Signup, About Us, Help & Support, Privacy Policy, Tenant Dashboard and Owner Dashboard routes.
- Property search by text/city with price, bedroom, home-type and pet filters, plus recommended, price and date sorting.
- Property galleries, amenities, monthly pricing, saved homes, validated application and visit-request flows.
- Tenant dashboards for applications, rent history and maintenance requests; owners can add listings, change availability, review/approve/decline applications and view their resident roster.
- Supabase Auth and Postgres data-service integration, role profile trigger, lease records and Row Level Security policies in `supabase/schema.sql`.
- Persistent local demo sessions and workflows in browser localStorage when Supabase is not configured.
- Responsive loading, error, empty and success states; focused property-filter tests; Vercel SPA rewrite configuration.

## Project structure

```text
estatehub/
├── public/
│   ├── images/                 # Local copies of selected listing imagery
│   └── manus-routes.json       # Complete WebDev Preview route manifest
├── src/
│   ├── components/             # Navigation, cards, gallery, modals and shared states
│   ├── context/                # Authentication and role state
│   ├── data/                   # Sample listings, filter logic and unit tests
│   ├── lib/                    # Supabase client and rental data operations
│   ├── pages/                  # Marketing, discovery, auth and dashboards
│   ├── types/                  # Shared product data models
│   ├── App.tsx                 # Route declarations
│   ├── main.tsx                # React entry point
│   └── styles.css              # Tailwind import, design system and responsive styles
├── supabase/schema.sql         # Tables, profile trigger and RLS policies
├── .env.example                # Supabase browser configuration names
├── vercel.json                 # React Router SPA rewrite
└── README.md
```

## Local development

Requirements: Node.js 20 or newer and pnpm 10.18.0 (the repository pins the package manager version).

```bash
corepack pnpm@10.18.0 install
corepack pnpm@10.18.0 dev
```

Vite serves the app at `http://localhost:3000`.

```bash
corepack pnpm@10.18.0 check  # TypeScript
corepack pnpm@10.18.0 test   # Property-filter unit tests
corepack pnpm@10.18.0 build  # Type-check and production Vite build
```

Copy `.env.example` to `.env.local` for a local Supabase connection. The app does not need environment values in demo mode.

## Supabase setup

1. Create a Supabase project.
2. Open **SQL Editor** and run `supabase/schema.sql`. It creates `profiles`, `properties`, `rental_applications`, `visit_requests`, `rent_transactions`, `maintenance_requests` and owner-scoped `rental_leases`, along with a signup trigger and RLS policies.
3. In the project environment, configure:

   ```dotenv
   VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_PUBLISHABLE_OR_ANON_KEY
   ```

4. For local work, put these values in `.env.local`. For Vercel, set them under **Project → Settings → Environment Variables** for Preview and Production, then redeploy.
5. Confirm your Supabase Auth email-confirmation and redirect URLs include the development and deployed EstateHub origins.

The browser uses only the Supabase URL and publishable/anon key. Never place a Supabase `service_role` key in frontend code or any `VITE_` variable. Review the policies against the actual rental business before onboarding residents. The included policies restrict tenant data to its tenant, owner operations to that owner’s listings and lease roster, and do not grant normal authenticated clients profile-role edits. Live rent-history rows are expected to be entered through a trusted administrative/backend workflow.

If either environment variable is missing, EstateHub deliberately stays in sample mode. The demo session can be cleared by signing out; demo activity remains in the current browser’s localStorage until site data is cleared. Avoid entering real personal, financial or rental application information while in demo mode.

## Deploy to Vercel

1. Push this repository to GitHub.
2. In Vercel, import the repository and keep the Vite defaults:
   - **Framework preset:** Vite
   - **Install command:** `pnpm install --frozen-lockfile`
   - **Build command:** `pnpm build`
   - **Output directory:** `dist`
3. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` to the desired Vercel environments if using live mode.
4. Deploy. `vercel.json` rewrites client-side React Router paths to `index.html`; Vercel serves the built static files from `dist`.
5. Review the deployed site and Supabase Auth redirect settings after the first deployment.

## Browser and responsive checks

The app includes a compact mobile navigation, responsive listing/dashboard layouts, reduced-motion support, semantic form controls and keyboard-accessible dialogs. The current session’s cloud browser smoke-tested the core flows in one Chromium-based engine: city search, tenant demo access and maintenance submission, visit booking, application submission, and owner listing/availability/application actions. Visual captures were reviewed at 390×844, 768×1024 and 1280×900.

Firefox and Safari were not installed or available as separate browser engines in this environment, so cross-engine compatibility is **not verified**. Before production, run the following matrix against the deployment and its configured Supabase project:

| Browser | Desktop | Mobile/tablet |
| --- | --- | --- |
| Chrome / Edge (Chromium) | Home, filtering/sorting, property detail, demo sign-in and dashboards | 375 px and 768 px layouts; menu, filter and forms |
| Firefox | Navigation, date inputs, modal keyboard close, cards | 375 px layout and form controls |
| Safari | Navigation, gallery, date inputs, modal and storage | iOS-sized layout, menu and booking form |

`pnpm check`, `pnpm test` and `pnpm build` cover the repository’s static/unit/build checks. `pnpm test` currently includes three property-filter/sort unit cases. No Vercel production deployment or live Supabase session was available for this browser run.

## Listing images

Three listing photos were sourced through image search from Unsplash result pages, copied to `public/images/` and uploaded to the project’s managed storage for use in the site. They are illustrative listing imagery, not photos of the sample addresses. Confirm image licensing and attribution requirements for your intended production use.

Source image files used for the local copies: [photo 1](https://files.manuscdn.com/search-media/310519663951259919/2WYYIIzfvrqKglBV8bfFSV/Bu5SRxB2s3jT996qeA5UJh.jpg), [photo 2](https://files.manuscdn.com/search-media/310519663951259919/2WYYIIzfvrqKglBV8bfFSV/koCBxVyGQKB6cPnDPZhoja.jpg), and [photo 3](https://files.manuscdn.com/search-media/310519663951259919/2WYYIIzfvrqKglBV8bfFSV/UsDASviuTrGzRfu3moq959.jpg).

## Important production notes

- Sample properties, tenants, rental values and dashboard activity are fictional demonstration data.
- Vercel SPA configuration and deployment instructions are included, but the site was not deployed because no Vercel account/repository authorization was configured in this task.
- Sample mode stores activity in one browser; it is not a multi-user database and is not suitable for real applications, payments or tenant records.
- Rent collection and payment processing are not implemented. The dashboard demonstrates rent-history display only.
- Add operational email, file/image upload, audit logging, data retention and jurisdiction-specific privacy/legal terms before using the platform with real renters.
- This codebase is a production-style foundation, not a substitute for a security review or legal review.
