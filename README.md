# Portfolio_Site

My personal portfolio and resume site, built with Next.js 15, React 19 and Tailwind CSS. It is exported as a static site and deployed to GitHub Pages.

Sections: hero and contact bar, about me, experience, education and skills, projects, and a contact form.

## Editing content

Much of the content lives in JSON. The about-me and experience text is in their components under `src/app/components/home/`.

| File | What it holds |
|---|---|
| `public/data/page-data.json` | Contact bar, contact links, education, skills |
| `public/data/work-data.json` | Projects |
| `public/resume/Muhammad_Hassaan.pdf` | Downloadable resume |
| `public/images/` | Images and icons |

The contact form sends messages through [FormSubmit](https://formsubmit.co).

## Run locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Deploy

Every push to `main` runs `.github/workflows/deploy.yml`, which builds the static site into `out/` and publishes it to GitHub Pages. In production all paths are served under `/Portfolio_Site` (see `next.config.ts`).

To build locally: `npm run build` (output in `out/`).

## Credits

Started from the [Resume-Nextjs](https://github.com/themewagon/Resume-Nextjs) template by ThemeWagon.
