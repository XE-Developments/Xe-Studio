# XE Minimal Gallery — R2-only edition

This package is configured for Cloudflare R2 only, using one private Standard bucket named `xe-wedding-studio`. The backend contains no Backblaze B2 client or region setting. The S3 client uses `region: auto` and constructs the endpoint from `R2_ACCOUNT_ID`.

## Contents
- `index.html`: public gallery
- `studio.html`: admin studio
- `config.js`: Render API URL
- `assets/`: frontend scripts and styles
- `backend/server.js`: Express API, login, uploads, thumbnail generation, signed URLs, replacement and deletion
- `backend/supabase-schema.sql`: fresh database schema
- `backend/r2-existing-database-migration.sql`: existing database migration
- `backend/.env.example`: environment variable template
- `R2-SETUP-GUIDE.txt`: deployment guide

## Features
- Single Cloudflare R2 bucket; no secondary bucket or overflow routing
- Private bucket with one-hour signed viewing/download URLs
- Original images retained; WebP thumbnails generated at up to 640 px, quality 65
- No fixed total photo-count limit in the admin picker; selected photos upload sequentially in groups of up to 10; maximum 100 MB per image; minimum 6 megapixels
- Temporary disk upload processing on Render
- Admin login, caption editing, reorder, replace, individual delete and Delete All
- Delete All is restricted to the `gallery/` object prefix and matching Supabase gallery rows
- No automatic photo expiration
- Gallery appearance settings and download toggle
- Thin 2 px white separators between gallery photos, matching the supplied collage reference
- Admin cloud-storage meter: reads the R2 bucket's current object sizes, displays used storage, object count, and estimated remaining space against the 10 GB Standard free storage allowance

## Critical note for existing photos
This package does not copy files from Backblaze or any other storage provider. If existing photo records refer to object keys that are not already present in `xe-wedding-studio`, those photos will not load with this R2-only backend. First copy each original and thumbnail into R2 using the same object key. Only then run `backend/r2-existing-database-migration.sql`, which marks all existing rows as `r2`. Back up Supabase before running any migration.

## Cloudflare R2 setup
1. Activate R2 in Cloudflare if prompted. Review checkout/payment details before confirming.
2. Create one private Standard bucket named `xe-wedding-studio`; Automatic location is suitable.
3. Create an R2 API token with Object Read & Write, restricted to `xe-wedding-studio` only.
4. Save Access Key ID and Secret Access Key. Copy Account ID.
5. Endpoint used by the backend: `https://ACCOUNT_ID.r2.cloudflarestorage.com`. Region is fixed to `auto`; do not set `B2_REGION`, `R2_REGION`, or placeholder `YOUR_REGION`.

## Supabase
- New database: run `backend/supabase-schema.sql`.
- Existing database: back up, ensure all existing object keys exist in R2, then run `backend/r2-existing-database-migration.sql`.
- Use the server-side Supabase service-role/secret key in Render only. Never expose it in GitHub or frontend files.

## Render
- Root Directory: `backend`
- Build Command: `npm install`
- Start Command: `npm start`
- Configure variables from `backend/.env.example`. Set `R2_BUCKET=xe-wedding-studio`.
- Remove old `B2_ENDPOINT`, `B2_REGION`, `B2_BUCKET`, `B2_KEY_ID`, and `B2_APPLICATION_KEY` variables from Render. No region environment variable is needed; code uses `auto`.

## GitHub Pages
- Keep `index.html`, `studio.html`, `config.js`, and `assets/` at repository root.
- Set `config.js` `API_BASE_URL` to the actual Render service URL, without trailing slash.
- GitHub Settings > Pages > Deploy from a branch > `main` > `/(root)`.
- Example public URL: `https://xe-developments.github.io/xe-minimal-gallery/`.

## Admin cloud-storage meter
- The admin studio calls the authenticated `/api/admin/storage-usage` endpoint.
- The backend paginates through the configured R2 bucket and totals object sizes and object count.
- The display shows current bucket usage and an estimate against 10 GB.
- This is a bucket-level live listing, not Cloudflare's billing meter. The 10 GB free storage allowance is account-level and shared across R2 buckets; if other buckets contain data, the admin meter will not include them. Cloudflare billing/metrics remain authoritative.

## Test checklist
1. Render `/health` returns `{"ok":true}`.
2. Render `/api/status` identifies Cloudflare R2 single bucket + Supabase.
3. Upload a disposable photo; confirm original in `gallery/` and thumbnail in `gallery/thumbs/`.
4. Test gallery display, download, replacement and individual deletion.
5. Test Delete All only with disposable photos; it deletes only `gallery/` objects in `xe-wedding-studio` and the gallery rows.

## Verification status
`backend/server.js` passed `node --check` locally. This package has not been deployed or end-to-end tested against your Cloudflare, Supabase, Render or GitHub accounts. Test with disposable photos before using real wedding photos.


## Private albums update
See `PRIVATE-ALBUMS-SETUP.txt`. Run `backend/supabase-albums-migration.sql` after backing up Supabase. Album passwords are salted scrypt hashes. Album access links use `?album=custom-id`; users must enter the album password before photo URLs are issued.

## Album management updates
- Admins can rename an album, change its custom album ID/share URL, and change its password from the selected album management panel.
- Leave the new password field blank to keep the current password. New passwords must be at least 6 characters.
- A failed album password attempt places a one-minute retry lock on that browser client for that album only. The browser client identifier is stored locally; other visitors using different browsers/devices can still log in with the correct credentials. This is an application-level per-client cooldown, not a global album lock.
- The private album photo layout uses three columns with 2px white horizontal and vertical separators and no extra image margins/padding.
