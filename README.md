# DFA Passport Prototype

Two independently deployable websites for an academic HCI redesign of the Philippine passport appointment experience.

| Website | Folder | Includes |
| --- | --- | --- |
| Interactive prototype | [`vercel-websites/passport-app`](vercel-websites/passport-app) | Requirements, sample office search, individual/group booking, appointment management, and help |
| Screenshot comparison gallery | [`vercel-websites/passport-gallery`](vercel-websites/passport-gallery) | Nine original-site screenshots, 33 prototype screenshots, before/after comparisons, and source notes |

## Deploy as two Vercel projects

Import this repository twice into Vercel, once for each website. Select the following settings for each project:

| Setting | Interactive prototype | Screenshot gallery |
| --- | --- | --- |
| Root Directory | `vercel-websites/passport-app` | `vercel-websites/passport-gallery` |
| Framework Preset | Other | Other |
| Build Command | Leave empty | Leave empty |
| Output Directory | `public` | `public` |

Each folder includes its own `vercel.json`, which specifies the output directory and skips the build and installation steps. Each Vercel project receives its own website URL. No Vercel deployment is required for local use.

Official setup reference: [Vercel build configuration](https://vercel.com/docs/builds/configure-a-build).

## Run locally

Start each website in its own terminal. Node.js is required; no dependency installation is necessary.

```powershell
cd vercel-websites/passport-app
node server.mjs
```

Interactive prototype: http://127.0.0.1:4180

```powershell
cd vercel-websites/passport-gallery
node server.mjs
```

Screenshot gallery: http://127.0.0.1:4181

## Try the prototype

Select **Fill sample details** during booking, or **Load sample appointment** on the management page. The sample lookup uses `DEMO-2026` and `alex@example.com`.

This is not an official DFA website. It does not reserve appointments, process payments, or submit personal information to the DFA. Slots, appointment records, and fees are illustrative. Form entries stay in browser memory and reset on reload. The official service is [passport.gov.ph](https://www.passport.gov.ph/).

## Evidence and verification

The gallery includes original-site images extracted from the supplied HCI paper and new full-page screenshots of the redesigned prototype. The original paper labels the nine before-images as captured on 4 December 2026. Fresh automated access to the official site encountered security challenges. The private research document and participant-level data are not included in this repository.

The original prototype passed interaction checks and automated accessibility checks across 15 selected desktop/mobile states. The separated projects were checked for independent loading, sample appointment management, all 42 screenshot files, gallery filters, local source links, and browser errors. Automated checks do not establish full WCAG conformance; screen-reader and participant testing remain necessary.
