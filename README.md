# Beta Madhuri Portfolio Website

This is a clean, minimal, bold portfolio website built with [Astro](https://astro.build) and [Tailwind CSS v4](https://tailwindcss.com/).

## 🚀 Running Locally

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm run dev
   ```
3. Open `http://localhost:4321` in your browser.

## ☁️ Deployment (Cloudflare Pages)

This project is configured to be deployed directly to Cloudflare Pages.

1. Push your repository to GitHub, GitLab, or Bitbucket.
2. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/) and navigate to **Workers & Pages** -> **Pages**.
3. Click **Connect to Git** and select your repository.
4. Configure the build settings:
   - **Framework preset**: `Astro`
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
5. Click **Save and Deploy**. Cloudflare will automatically build and deploy your site on every commit to the main branch!

## 🛠️ Placeholder Content

Before going live, make sure to replace the placeholder texts and form logic in:
- `src/pages/index.astro`
- `src/pages/about.astro`
- `src/pages/projects.astro`
- `src/components/NewsletterForm.astro` (Connect to your email provider)

Built for Beta Madhuri.
