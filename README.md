# Meharpreet Singh — Portfolio

Personal portfolio for Meharpreet Singh, an SDET focused on Playwright UI and API automation, API testing, SQL data validation, k6 load testing and CI with GitHub Actions.

Built with Next.js 16, React 19, Tailwind CSS 4 and the App Router.

## Sections

- Hero and about
- Experience
- Skills
- Projects
- Education
- Contact

The resume button serves `public/resume.pdf`.

## Getting started

Requires Node.js 20.9 or later.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Editing content

All page content lives in `utils/data/`:

| File | Contents |
| --- | --- |
| `personal-data.js` | Name, role, bio, email, phone, location, social links, resume path |
| `experience.js` | Work history and role summaries |
| `projects-data.js` | Project descriptions, tools and links |
| `skills.js` | Skills shown in the marquee |
| `educations.js` | Degrees and institutions |

Replace `public/profile.png` with your own photo and `public/resume.pdf` with your latest resume.

## Build

```bash
npm run build
npm start
```

## Deploy to Netlify

`netlify.toml` already sets the build command (`npm run build`), publish directory (`.next`) and Node version (22).

1. Push the repository to GitHub.
2. In Netlify, choose **Add new project → Import an existing project** and select the repo.
3. Keep the detected settings and deploy.

Every push to `main` redeploys automatically.

## Optional analytics

To enable Google Tag Manager, set `NEXT_PUBLIC_GTM` in Netlify's environment variables. See `.env.example`.
