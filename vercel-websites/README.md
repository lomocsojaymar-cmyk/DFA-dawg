# Two separate websites

| Project | Local preview | Vercel output |
| --- | --- | --- |
| `passport-app` | http://127.0.0.1:4180 | `public` |
| `passport-gallery` | http://127.0.0.1:4181 | `public` |

Deploy each project folder separately in Vercel. Each has its own `vercel.json`, `package.json`, preview server, and README. The prototype contains no screenshot gallery, and the gallery contains no booking application. Both work independently.

If using one Git repository, create two Vercel projects and select a different Root Directory for each. If using separate repositories, put one project at the root of each repository. Both use Framework Preset **Other**, an empty Build Command, and Output Directory **public**.

When importing this GitHub repository into Vercel, use `vercel-websites/passport-app` as the first project's Root Directory and `vercel-websites/passport-gallery` as the second project's Root Directory. No Vercel deployment has been made by this preparation step.

Edit the files under these project folders for future independent changes. Each website is self-contained and does not require the original combined project.

Official Vercel guide: https://vercel.com/docs/builds/configure-a-build
