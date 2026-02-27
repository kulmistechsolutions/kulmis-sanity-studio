# Deploy Sanity Studio to Vercel (Own Repository)

Follow these steps to put the studio in its own GitHub repo and deploy it on Vercel.

---

## 1. Create a new GitHub repository

1. On GitHub: **Repositories** → **New**.
2. Name it (e.g. `kulmis-sanity-studio`).
3. **Do not** add a README, .gitignore, or license (you already have them).
4. Create the repo and copy its URL, e.g. `https://github.com/kulmistechsolutions/kulmis-sanity-studio.git`.

---

## 2. Push only the studio to the new repo

On your machine, from the folder that **contains** `studio-kulmis-all-in-one-` (e.g. `LMS`):

```powershell
# Create a new clone that will become the studio-only repo
cd C:\Users\hp\Desktop
git clone https://github.com/kulmistechsolutions/kulmis-acadmy-LMS.git kulmis-sanity-studio-temp
cd kulmis-sanity-studio-temp

# Keep only the studio folder contents at the root
git rm -rf .
git clean -fdx
xcopy /E /I /H "C:\Users\hp\Desktop\LMS\studio-kulmis-all-in-one-\*" .
# Or on PowerShell: Copy-Item -Path "C:\Users\hp\Desktop\LMS\studio-kulmis-all-in-one-\*" -Destination . -Recurse -Force

# Remove the old remote and add the new studio repo
git remote remove origin
git remote add origin https://github.com/kulmistechsolutions/YOUR-STUDIO-REPO-NAME.git

git add .
git commit -m "Sanity Studio for Vercel"
git branch -M main
git push -u origin main

cd ..
rmdir /S /Q kulmis-sanity-studio-temp
```

**Simpler option (from your current LMS repo):**

```powershell
cd C:\Users\hp\Desktop\LMS
New-Item -ItemType Directory -Force -Path studio-repo | Out-Null
Copy-Item -Path "studio-kulmis-all-in-one-\*" -Destination "studio-repo\" -Recurse -Force
cd studio-repo
git init
git add .
git commit -m "Sanity Studio"
git branch -M main
git remote add origin https://github.com/kulmistechsolutions/YOUR-STUDIO-REPO-NAME.git
git push -u origin main
```

Replace `YOUR-STUDIO-REPO-NAME` with the repo you created in step 1.

---

## 3. Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) → **Add New** → **Project**.
2. **Import** the new GitHub repo (e.g. `kulmis-sanity-studio`).
3. Configure the project:
   - **Framework Preset:** Other
   - **Root Directory:** leave empty (repo root is the studio).
   - **Build Command:** `npm run build` (or leave default; `vercel.json` sets it).
   - **Output Directory:** `dist` (or leave default; `vercel.json` sets it).
   - **Install Command:** `npm install` (default).
4. Add **Environment Variables** if the studio needs any (e.g. API keys). For basic Sanity Studio, `projectId` and `dataset` are in the code; you only need env vars if you use them in the config.
5. Click **Deploy**.

Your studio will be available at `https://your-project.vercel.app`. For production, add the studio URL to your Sanity project’s CORS origins in [sanity.io/manage](https://sanity.io/manage).

---

## 4. CORS (important)

1. Open [sanity.io/manage](https://sanity.io/manage) → your project (**c4438gt0**).
2. **API** → **CORS origins**.
3. Add your Vercel URL, e.g. `https://kulmis-sanity-studio.vercel.app` (no trailing slash).
4. Save.

Without this, the studio on Vercel may be blocked by the API.

---

## Summary

| Step | Action |
|------|--------|
| 1 | New GitHub repo for the studio only |
| 2 | Push only `studio-kulmis-all-in-one-` contents to that repo |
| 3 | Vercel → Import repo → Framework: Other, Output: `dist` |
| 4 | Add studio URL to Sanity CORS origins |

The repo root **is** the studio (no subfolder). The included `vercel.json` sets build command and output directory for Vercel.
