# Nexus.OS

A premium SaaS platform website built with Next.js, TypeScript, Tailwind CSS, Framer Motion, and Three.js.

## Local development

```bash
npm install
npm run dev
```

Open [http://localhost:3001](http://localhost:3001)

## Deploy to GitHub Pages

This project auto-deploys to GitHub Pages when you push to the `main` branch.

### First-time setup

1. Create a new repository on GitHub (e.g. `nexus-os`)
2. Push this project:

```bash
git init
git add .
git commit -m "Initial commit: Nexus.OS website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/nexus-os.git
git push -u origin main
```

3. In your GitHub repo go to **Settings → Pages**
4. Under **Build and deployment**, set **Source** to **GitHub Actions**
5. After the workflow runs, your site will be live at:

`https://YOUR_USERNAME.github.io/nexus-os/`

## Tech stack

- Next.js 15 (App Router)
- TypeScript
- Tailwind CSS 4
- Framer Motion + Lenis
- React Three Fiber
- Lucide React
