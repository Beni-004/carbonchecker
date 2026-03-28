# Render.com Deployment Checklist

Complete these steps in order to deploy CarbonCheck on Render.com in ~15 minutes.

## Pre-Deployment (5 minutes)

- [ ] Choose your GitHub username (you'll need it for repo URL)
- [ ] Get your database credentials:
  - [ ] `SUPABASE_URL` from Supabase dashboard
  - [ ] `SUPABASE_KEY` (anon key) from Supabase dashboard
- [ ] Verify locally that app works:
  - [ ] Backend responds to `curl http://localhost:8000/health`
  - [ ] Frontend loads at `http://localhost:3000`

## GitHub Setup (2 minutes)

- [ ] Have GitHub account ready
- [ ] Initialize git in project:
  ```bash
  cd /home/beni/Downloads/test/carb/carboncheck
  git init
  git add .
  git commit -m "Initial CarbonCheck"
  git branch -M main
  git remote add origin https://github.com/YOUR_USERNAME/carboncheck.git
  git push -u origin main
  ```

## Render Setup (1 minute)

- [ ] Go to [render.com](https://render.com)
- [ ] Sign up with GitHub
- [ ] Authorize Render to access your repos

## Deploy Backend (3 minutes)

- [ ] Click **New +** → **Web Service**
- [ ] Select `carboncheck` repo
- [ ] Set name: `carboncheck-backend`
- [ ] Set root directory: `backend`
- [ ] Set build command: `pip install -r requirements.txt`
- [ ] Set start command: `gunicorn -w 4 -k uvicorn.workers.UvicornWorker app.main:app --bind 0.0.0.0:$PORT`
- [ ] Add environment variables:
  - `SUPABASE_URL=your_supabase_url`
  - `SUPABASE_KEY=your_supabase_key`
  - `FRONTEND_URL=https://carboncheck-frontend.onrender.com`
- [ ] Click **Deploy** and wait for green checkmark
- [ ] Copy backend URL (you'll need it next)

## Deploy Frontend (3 minutes)

- [ ] Click **New +** → **Web Service**
- [ ] Select `carboncheck` repo
- [ ] Set name: `carboncheck-frontend`
- [ ] Set root directory: `apps/web`
- [ ] Set environment: `Node`
- [ ] Set build command: `npm install && npm run build`
- [ ] Set start command: `npm run start`
- [ ] Add environment variable:
  - `NEXT_PUBLIC_API_URL=https://carboncheck-backend.onrender.com` (use your backend URL from previous step)
- [ ] Click **Deploy** and wait for green checkmark
- [ ] Copy frontend URL

## Final Config (1 minute)

- [ ] Go back to **carboncheck-backend** service
- [ ] Click **Environment**
- [ ] Update `FRONTEND_URL` to your frontend URL from previous step
- [ ] **Save** and Render auto-redeploys

## Test Deployment (1 minute)

- [ ] Open frontend URL in browser
- [ ] Select a carbon project
- [ ] Click "Run Verification"
- [ ] Verify you see a result (genuine/fraud/unknown)
- [ ] Check backend logs for any errors

## Success Indicators ✅

- [ ] Frontend loads without errors
- [ ] Backend health check passes (`/health` endpoint)
- [ ] Verification returns a trust score
- [ ] Project browser shows 30 projects
- [ ] API URL in browser console shows correct backend URL

## If Something Breaks

1. **Check Render logs:**
   - Go to service → **Logs** tab
   - Look for red error messages
   - Check troubleshooting in [RENDER_DEPLOY.md](./RENDER_DEPLOY.md)

2. **Test locally first:**
   ```bash
   cd backend && python3 -m uvicorn app.main:app --reload
   cd apps/web && npm run dev
   ```

3. **Verify environment variables:**
   - Backend: Has `SUPABASE_URL`, `SUPABASE_KEY`, `FRONTEND_URL`
   - Frontend: Has `NEXT_PUBLIC_API_URL`

4. **Check database connection:**
   ```bash
   curl https://carboncheck-backend.onrender.com/health
   ```

---

## Continuous Deployment Ready

Once deployed, every `git push` to `main` automatically redeploys both services!

```bash
# Make changes locally
git add .
git commit -m "Updated verification logic"
git push origin main  # Automatically redeploys
```

---

**Time to deployment: ~15 minutes**
**Cost: $0 (completely free)**

