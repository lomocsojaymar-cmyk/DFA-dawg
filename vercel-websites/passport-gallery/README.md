# Passport Screenshot Comparison Gallery

A separate gallery with nine original images, 33 prototype screenshots, before/after explanations, screenshot downloads, and source notes.

This project is independent. It has its own homepage, local assets, Vercel configuration, and deployment. It does not need the other project to be online.

## Run locally

```powershell
node server.mjs
```

Open http://127.0.0.1:4181. No dependency installation or build is needed. For the application, optional Google Fonts has system-font fallbacks.

## Deploy to Vercel

1. Put this folder in its own Git repository, or keep both projects in one repository.
2. Create a new Vercel project and import the repository.
3. Set **Root Directory** to this folder (`passport-gallery` if both project folders are at the repository root; `vercel-websites/passport-gallery` if the workspace is the repository root; `.` if this project has its own repository).
4. Use **Framework Preset: Other**, no Build Command, and **Output Directory: public**. The included `vercel.json` specifies these settings and skips dependency installation.
5. Deploy. Vercel assigns this project its own URL.

Only `public/` is served. Create a second Vercel project for the other folder to get two separate website addresses. Do not select the parent folder as one combined deployment.

Official configuration reference: https://vercel.com/docs/builds/configure-a-build

## Notes

The app is an academic demonstration with sample data, not an official DFA service. The gallery is a historical screenshot record; screenshots are not interactive forms. There are no cross-project links to unknown Vercel addresses. Links can be added later when both deployment URLs are known.
