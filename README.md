# Courtside Rally v0.2.4

Find someone to hit with. Sister app to Courtside Tracker (same Supabase project and login).

## Files (upload all of them to the root of the repository)
- index.html: the whole app (page, styles, code). Nothing to build.
- icon.svg: the app icon (Grass: navy map pin with a tennis ball on grass green).
- favicon-32.png: browser tab icon.
- apple-touch-icon.png: iPhone/iPad home screen icon (Share > Add to Home Screen).
- icon-192.png, icon-512.png, manifest.webmanifest: Android home screen icon and install info (Chrome menu > Add to Home screen / Install app).

## Deploy
1. Upload all files to the courtside-rally GitHub repository (Add file > Upload files > Commit changes).
2. Vercel redeploys automatically within about a minute.
3. Supabase > Authentication > URL Configuration: add the Rally Vercel address under Redirect URLs (for password reset emails).

Database notes: rally/SUPABASE.md in the Claude project.
