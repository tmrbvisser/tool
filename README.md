# Bund Layout Demo (Next.js)

This is a Vercel-ready Next.js app bundling your `app/layout.tsx`, `app/page.tsx`, and `app/globals.css`.

## Local Dev
```bash
npm install
npm run dev
# open http://localhost:3000
```

## Deploy to Vercel
1. Push this folder to a GitHub repo.
2. Go to https://vercel.com → New Project → Import your repo.
3. Framework preset: **Next.js** (auto-detected)
4. Root Directory: the repo root (where `package.json` is).
5. Deploy.

## Quick Online Preview
- **StackBlitz**: https://stackblitz.com/fork/nextjs → drop the files in.
- **CodeSandbox**: create Next.js sandbox and upload the files.

## Notes
- Dependencies include `clipper-lib` and `jszip` as required by your page logic.
- If you also want the plain static HTML version, host it separately (e.g., GitHub Pages).

