# Senior_Web-Developer_Interview_Assignment_MALIN

A rebuild of the NŌTA landing page (https://nota.uprock.pro/) with a Next.js frontend and a Strapi CMS. Everything
on the page (copy, images, links, price, nav, SEO) comes from Strapi, nothing is hardcoded in the frontend.

This README is a setup and deployment guide you can follow on your own machine and your own Railway account. Values
in angle brackets, like `<cms domain>`, are placeholders for your own setup.

```
frontend/   Next.js 15 (app router, TypeScript)
cms/        Strapi 5
```

## Contents

1. [Requirements](#requirements)
2. [Run it locally](#run-it-locally)
3. [Deploy to Railway](#deploy-to-railway)
4. [Check the deployment](#check-the-deployment)
5. [Troubleshooting](#troubleshooting)
6. [Editing the content](#editing-the-content)
7. [How it works](#how-it-works)
8. [About npm audit](#about-npm-audit)

## Requirements

- Node 24 (npm 11). The cms lockfile uses `overrides` that npm 10 reads differently, so `npm ci` fails on Node 22.
  The Docker images and CI use Node 24 too.
- Locally: nothing else, the cms uses SQLite by default.
- For deployment: a GitHub account with a fork or copy of this repo, and a Railway account.

## Run it locally

Start the cms first, the frontend reads its content from it.

```bash
# 1. cms
cd cms
cp .env.example .env        # replace every "tobemodified" / "change-me" value with a random string
npm install
npm run develop             # opens http://localhost:1337/admin, create the first admin user there
npm run seed                # in a second terminal: loads all content + media
                            # (skips what already exists, --force overwrites)

# 2. frontend
cd frontend
cp .env.example .env.local  # REVALIDATE_SECRET, SUBSCRIBE_SECRET and PREVIEW_SECRET must match cms/.env
npm install
npm run dev                 # http://localhost:3000
```

Generate secrets with `openssl rand -base64 32`. `APP_KEYS` takes several of them, comma separated.

Checks (both apps): `npm run lint` (frontend), `npm run typecheck`, `npm test`. GitHub Actions runs the same plus a
production build on every push (`.github/workflows/ci.yml`).

## Deploy to Railway

One Railway project with three services: **Postgres**, **cms** and **frontend**. Both apps have a `Dockerfile` and a
`railway.json`, so Railway builds them as Docker images. The order below matters: the cms needs its public domain
before it can start, and the frontend needs the cms running before its build.

### 1. Create the project and the database

1. Railway -> **New Project** -> **Deploy from GitHub repo** -> pick your copy of this repo. This creates one
   service; it becomes the cms in the next step.
2. In the project, **Create** -> **Database** -> **PostgreSQL**.

### 2. cms service

1. **Settings** of the service from step 1:
   - Rename it to `cms` (any name works, the rest of this guide calls it the cms service).
   - **Root directory**: `cms`
   - **Config file path**: `/cms/railway.json`
2. **Volume**: right-click the service -> **Attach volume**, mount path `/app/public/uploads`. Uploaded media lives
   there, so it survives redeploys.
3. **Settings -> Networking -> Generate domain**, target port **1337**. Write the domain down, this is
   `<cms domain>` below.
4. **Variables** (use **Raw editor** to paste them at once):

   | Variable | Value |
   | --- | --- |
   | `PORT` | `1337`, must be the same as the domain's target port from step 3 |
   | `DATABASE_CLIENT` | `postgres` |
   | `DATABASE_URL` | `${{<postgres service name>.DATABASE_URL}}`, e.g. `${{Postgres.DATABASE_URL}}` |
   | `APP_KEYS` | 4 random values, comma separated |
   | `API_TOKEN_SALT` | random |
   | `ADMIN_JWT_SECRET` | random |
   | `JWT_SECRET` | random |
   | `TRANSFER_TOKEN_SALT` | random |
   | `ENCRYPTION_KEY` | random |
   | `PUBLIC_URL` | `https://<cms domain>`, typed out in full (see the note below) |
   | `FRONTEND_URL` | `https://<frontend domain>`, fill in after step 3; leave it out for now |
   | `REVALIDATE_SECRET` | random, the frontend gets the same value |
   | `SUBSCRIBE_SECRET` | random, the frontend gets the same value |
   | `PREVIEW_SECRET` | random, the frontend gets the same value |

   > **Type `PUBLIC_URL` out in full**, including `https://`. Don't use a reference variable such as
   > `https://${{RAILWAY_PUBLIC_DOMAIN}}`: it can resolve to an empty value, and Strapi then crashes on boot with
   > `Invalid server url config`.

5. **Deploy**. On the first boot the container runs the seed (all content + media into Postgres and the volume) and
   then starts Strapi. The seed does nothing on later boots.
6. Open `https://<cms domain>/admin` and **create the first admin user**. Do this straight away: until an admin
   exists, anyone who opens `/admin` can create one.
7. **Private hostname**: in the cms service, **Settings -> Networking -> Private networking**, copy the internal
   hostname (it ends in `.railway.internal`). This is `<cms private host>` below.

### 3. frontend service

1. In the project, **Create** -> **GitHub Repo** -> the same repo. In its **Settings**:
   - Rename it to `frontend`.
   - **Root directory**: `frontend`
   - **Config file path**: `/frontend/railway.json`
2. **Settings -> Networking -> Generate domain**, target port **3000**. This is `<frontend domain>`.
3. **Variables**:

   | Variable | Value |
   | --- | --- |
   | `STRAPI_URL` | `http://<cms private host>:1337`, the private hostname from step 2.7 (plain `http`, port 1337) |
   | `NEXT_PUBLIC_STRAPI_URL` | `https://<cms domain>`, typed out in full (see the note below) |
   | `NEXT_PUBLIC_SITE_URL` | `https://<frontend domain>` |
   | `REVALIDATE_SECRET` | same value as the cms |
   | `SUBSCRIBE_SECRET` | same value as the cms |
   | `PREVIEW_SECRET` | same value as the cms |

   > **Type `NEXT_PUBLIC_STRAPI_URL` out in full** as well. It's read at build time (`next.config.ts` turns it into
   > the allowed image host). If a reference variable resolves to empty, the build sees just `https://` and fails
   > with an invalid URL error.
   >
   > `STRAPI_URL` uses the private network so server-side fetches don't leave Railway. Use the hostname shown in
   > *your* cms service's Networking settings, not one copied from somewhere else.

4. **Deploy**.

### 4. Connect the two

1. Back in the **cms** service, set `FRONTEND_URL` to `https://<frontend domain>`. The cms redeploys. This turns on
   instant updates on publish and the **Open preview** button.
2. **Redeploy the frontend** (Deployments -> ⋮ -> Redeploy) now that the cms is running and has an admin, so the
   new build starts from a working cms.

## Check the deployment

- `https://<frontend domain>` shows the full page with images.
- In `https://<cms domain>/admin`, change a heading in **Home page**, click **Publish**, reload the site: the change
  shows within a few seconds.
- Click **Open preview** on an unpublished change: the site opens with a red preview bar showing the draft.
- Submit the "Stay ahead" form on the site: the email appears under **Collection types -> Subscriber**.
- Redeploy the cms: images still load (they're on the volume).

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| cms domain returns **502** | `PORT` on the cms isn't the domain's target port. Set `PORT=1337` and keep the domain on 1337. |
| cms crashes with `Invalid server url config` | `PUBLIC_URL` is empty or not a full URL. Type it out as `https://<cms domain>`. |
| frontend build fails with an invalid URL / `https://` | `NEXT_PUBLIC_STRAPI_URL` resolved to empty. Type it out as `https://<cms domain>`. |
| site shows "Content is being prepared" | The frontend couldn't read content from the cms. Check `STRAPI_URL` uses the cms's own private hostname and port 1337, the cms is running, and both documents are published. Railway's private network isn't available during builds, so a fresh build can start with this placeholder; the page refreshes itself within 5 minutes, or straight away when you publish anything in Strapi. |
| publishing doesn't update the site | `FRONTEND_URL` or `REVALIDATE_SECRET` is missing or different on the cms. The cms logs `[revalidate] ...` on every publish. |
| images don't load | `NEXT_PUBLIC_STRAPI_URL` doesn't match the cms domain. It's baked in at build time, so redeploy the frontend after changing it. |
| form says something went wrong | `SUBSCRIBE_SECRET` differs between the two services. |
| **Open preview** missing or returns 401 | `FRONTEND_URL` or `PREVIEW_SECRET` missing on the cms, or `PREVIEW_SECRET` differs. |

## Editing the content

Content Manager -> Single types has **Global** (header, footer, popup, preloader, fallback SEO) and **Home page**
(SEO and the seven sections). Change what you need, check it with Open preview, then hit Publish. The site picks
it up within a few seconds.

- Header: logo, nav links (label + a dropdown of which section it scrolls to), order button (label, product, price, currency)
- Sections: numbered in page order, each has a link id used in the address bar. Lists can be dragged to reorder.
- Images: one crop per screen size, only desktop is required. Alt text is set on the image in the media library.
- Signup popup: all the text, including the error and success messages
- SEO: title, description, keywords, share image, canonical url and whether it can be indexed
- The signups themselves are under Collection types -> Subscriber

## How it works

**Content model.** Two single types:

```
Global        header, footer, signupPopup, preloader, defaultSeo     (same on every page)
Home page     seo, hero, specifications, audience, paperScenes,      (one field per section,
              insideBox, details, colors                              in page order)
```

I first had the sections as a dynamic zone, but on desktop the page is one long scroll scene where the order is
fixed, so letting editors reorder or duplicate sections would only have changed mobile. A field per section is
more honest about how the page works and every section gets a clear name in the admin. Anything that's a list
(spec rows, cards, slides, nav links, team names) is a repeatable component, so an editor can add/remove/reorder
them without touching rich text. Menu links don't store an anchor string, they're a dropdown of sections
("Scrolls to: Who it's for") and the frontend looks up that section's link id, so a link can't point at
nothing.

**Editing screens.** Strapi keeps labels, help text and list titles in its database, not in the schema files,
so `cms/src/bootstrap/admin-layout.ts` sets them on every boot: field labels, a help line under the fields that
need one, repeatable items listed by their title instead of "#1, #2", and the Subscriber list sorted newest
first. The admin also has the NŌTA logo (`cms/src/admin/app.tsx`).

**Preview.** "Open preview" in the content manager opens the frontend's `/api/preview`, which checks
`PREVIEW_SECRET` and turns on Next's draft mode, so the page shows the unpublished draft (with a red bar to exit).

The original site uses a different image crop on almost every breakpoint, so I made a
`shared.responsive-image` component with a slot per screen size. Only desktop is required, the rest fall back
to the next size up.

**Publishing without a deploy.** The page is statically generated. In `cms/src/index.ts` I added a lifecycle
hook that calls the frontend's `/api/revalidate` (with a shared `REVALIDATE_SECRET`) whenever Global or the
home page is published/unpublished or a media file changes, and that clears the cached page. Saving a draft
doesn't call it, the live page hasn't changed then. I did it in code instead of a Strapi webhook so there's
nothing to configure in the admin after deploying. There's also a 5 minute revalidate in case the call fails.

**Media.** Strapi's local upload provider, with `/app/public/uploads` on a Railway volume so uploads survive a
redeploy.

**Form.** The "Stay ahead" popup posts to `/api/subscribe` on the Next side, which validates with zod and has a
honeypot, a same-origin check and a small rate limit. That forwards to a custom Strapi route that checks
`SUBSCRIBE_SECRET`. The subscriber collection isn't open on the public API. Duplicate emails are only saved once.

**Animations.** On desktop it's GSAP ScrollTrigger + Lenis. I pulled the scroll timings from the original
site's animation config into `frontend/lib/motion/motion.json` so the scenes line up with the original. Under
992px the original switches to stacked sections and sliders, so mine does too. If reduced motion is on I keep
the scroll-scrubbed scenes (some content only shows through them) but drop the smoothing and the other
animations.

## About npm audit

Both apps come back with 0 vulnerabilities. Strapi and Next were already on their latest versions, all the
warnings were coming from sub-dependencies, so I pinned patched versions with `overrides` in the package.json
files instead of running `npm audit fix --force` (that one wants to downgrade Strapi to 5.40).

A couple of these needed a bit more than a version bump:
- Strapi's admin declares `react-router-dom` v6, but every v6 release is flagged. v7 kept the v6 api, so I moved
  it to v7 and clicked through the admin (content manager, media library, settings, content-type builder) to
  make sure nothing broke.
- `koa-session` is still written against zod 3, which is flagged too. I force zod 4 for it and
  `cms/scripts/patch-koa-session.js` (runs on postinstall) points it at `zod/v3`, the old api that ships inside
  zod 4. That script can go once koa-session moves to zod 4.
- `broadcast-channel` (from react-query in users-permissions) pulled in an old rimraf/glob. It only uses rimraf
  in its node code, which isn't part of the admin bundle, so a newer rimraf is fine there.
