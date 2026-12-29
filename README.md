# predict.infiniteweb.dev

Standalone AI Predictions & Public Track Record site.

## Deploy to GitHub Pages

1. Create a **Public** empty repository on GitHub: `https://github.com/new` → name: `infinite-predict`
2. Open PowerShell inside this folder and run:

```powershell
git init
git add .
git commit -m "Initial deploy for predict.infiniteweb.dev"
git branch -M main
git remote add origin https://github.com/kanchu12345/infinite-predict.git
git push -u origin main
```

3. Go to GitHub repo → **Settings** → **Pages**:
   - **Source:** Deploy from a branch → `main` / `/ (root)` → **Save**
   - **Custom domain:** `predict.infiniteweb.dev` → **Save**
   - Wait for DNS check, then enable **Enforce HTTPS** ✅

4. Submit `https://predict.infiniteweb.dev/sitemap.xml` in Google Search Console.
