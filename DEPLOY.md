# PAX-Dashy V1 - Quick Deploy to Vercel

## Option 1: Vercel CLI (Fastest - 2 minutes)

**If you have Vercel CLI installed:**

```bash
cd [folder-with-these-files]
vercel --prod
```

**If you DON'T have Vercel CLI:**

```bash
# Install Vercel CLI globally (one-time setup)
npm install -g vercel

# Then deploy
cd [folder-with-these-files]
vercel login  # Login with your Vercel account
vercel --prod # Deploy to production
```

The CLI will give you a live URL immediately (e.g., `pax-dashy-v1.vercel.app`)

---

## Option 2: Vercel Web Interface (No CLI needed - 3 minutes)

1. **Go to:** https://vercel.com/new
2. **Login** with GitHub/GitLab/Bitbucket
3. **Click:** "Add New..." → "Project"
4. **Drag & drop** this entire folder OR click "Browse" and select:
   - `pax-dashy-v1-simplified.html`
   - `vercel.json`
   - `package.json`
5. **Click:** "Deploy"
6. **Done!** Vercel will give you a URL like `pax-dashy-v1-abc123.vercel.app`

---

## Option 3: GitHub + Vercel (Best for updates - 5 minutes)

**If you want to deploy and auto-update on changes:**

1. **Create GitHub repo:**
   ```bash
   cd [folder-with-these-files]
   git init
   git add .
   git commit -m "Initial PAX-Dashy V1"
   gh repo create pax-dashy-v1 --public --source=. --remote=origin --push
   ```

2. **Connect to Vercel:**
   - Go to https://vercel.com/new
   - Click "Import Git Repository"
   - Select your `pax-dashy-v1` repo
   - Click "Deploy"

3. **Auto-updates:** Any push to GitHub will auto-deploy to Vercel

---

## What Gets Deployed

**Files needed:**
- ✅ `pax-dashy-v1-simplified.html` (the dashboard)
- ✅ `vercel.json` (Vercel config)
- ✅ `package.json` (project metadata)

**Files NOT needed for deployment:**
- ❌ `PAX-Dashy_v1_PRD.md` (documentation only)
- ❌ `PAX-Dashy_v1_Quick_Reference.md` (documentation only)

---

## After Deployment

**Your URL will be:**
- Default: `pax-dashy-v1.vercel.app`
- Custom domain (optional): Add in Vercel dashboard → Settings → Domains

**To update the dashboard:**
- **Option 1:** Re-run `vercel --prod` (CLI)
- **Option 2:** Push to GitHub (if connected)
- **Option 3:** Drag new file to Vercel dashboard

---

## Custom Domain Setup (Optional)

**If you want:** `dashy.baselayr.co`

1. **In Vercel dashboard:**
   - Settings → Domains → Add Domain
   - Enter: `dashy.baselayr.co`

2. **In your DNS provider (e.g., Cloudflare):**
   - Add CNAME record:
     - Name: `dashy`
     - Value: `cname.vercel-dns.com`
   - Wait 5-10 minutes for DNS propagation

3. **Done!** Dashboard now at `dashy.baselayr.co`

---

## Recommended: Use Option 1 (CLI)

**Why:**
- Fastest (literally 30 seconds after `npm install -g vercel`)
- Easy to update (just run `vercel --prod` again)
- No GitHub needed for simple static site
- Can deploy from this exact folder

**Command:**
```bash
npm install -g vercel  # One-time setup
vercel login           # One-time login
vercel --prod          # Deploy! (repeat this to update)
```

---

## Need Help?

**Common issues:**

1. **"vercel: command not found"**
   - Install CLI: `npm install -g vercel`
   - Or use Option 2 (web interface)

2. **"Not logged in"**
   - Run: `vercel login`
   - Follow browser prompt

3. **"Build failed"**
   - This is just a static HTML file, should never fail
   - If it does, use Option 2 (drag & drop)

4. **Want to change the URL?**
   - Vercel dashboard → Settings → Domains → Add Domain
   - Or edit `vercel.json` → `"name": "your-name-here"`
