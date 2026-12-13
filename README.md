# IELTS Reading Sets — Free Hosting & Friend Leaderboard Guide

This folder is ready to deploy as a live website with **301 verified IELTS Academic Reading sets (1,574 questions)** across all 8 question types, including **33 Matching Headings sets**.

## Option A: Fastest Free Link (Netlify Drop — 30 seconds)
1. Unzip `ielts-reading-site-deploy.zip`.
2. Open **https://app.netlify.com/drop** in your browser.
3. Drag and drop the unzipped folder containing `index.html` onto the page.
4. Copy the live `https://...netlify.app` link and send it to your friend!
   - You can also send direct set links like `https://your-site.netlify.app/#set=mh-1` (opens Matching Headings Set 1 directly).

## Option B: Free Permanent Link (GitHub Pages)
1. Create a new public GitHub repository (e.g. `ielts-reading-sets`).
2. Upload `index.html` to the root of the repository.
3. Go to **Settings -> Pages -> Deploy from a branch -> main -> / (root) -> Save**.
4. Your live link will be `https://<your-username>.github.io/ielts-reading-sets/`.

## Optional: Live Friend Leaderboard (Free Supabase)
1. Create a free project at **https://supabase.com**.
2. Open the app, click **Leaderboard -> Cloud Sync Setup**, copy the SQL snippet, and run it once in your Supabase **SQL Editor**.
3. Open `index.html` in any text editor, find `CLOUD_CONFIG` near the top of the `<script>` tag, and paste your `supabaseUrl` and `supabaseAnonKey` before uploading. That way both you and your friend sync automatically with zero setup!
