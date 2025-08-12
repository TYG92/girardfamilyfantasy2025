# Family Fantasy Football (Custom League)

Dark-mode React app for your family league: draft with private rankings, weekly scoring, leaderboards, trades with Tyler approval, and season history.

## How to Put This on the Web (No Coding Needed)

### 1) Upload to GitHub (web UI)
1. Create a GitHub account (if needed) at https://github.com
2. Make a new repo: https://github.com/new → Name: `family-fantasy-football` → **Public** → Create.
3. Click **"uploading an existing file"**.
4. Drag all files/folders from this project (the SAME level as `package.json`) into the upload page.
5. Scroll down → **Commit changes**.

### 2) Deploy on Vercel
1. Go to https://vercel.com → **Add New… → Project**.
2. **Import Git Repository** → pick your `family-fantasy-football` repo.
3. Verify the settings (auto-detected):
   - Framework: **Vite**
   - Install Command: `npm install`
   - Build Command: `npm run build`
   - Output Directory: `dist`
4. Click **Deploy**. In ~1 minute you’ll get a live URL.

### Local Preview (optional)
```bash
npm install
npm run dev
```
Open http://localhost:5173

### Notes
- State persists in the browser via `localStorage` (key: `family-ff-app-v7`). Use **Settings → Backup/Restore** to export/import JSON.
- Tyler must be selected as the current user to approve/reject trades.
