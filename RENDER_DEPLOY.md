# Deploy CarbonCheck on Render.com

Render.com is **completely free forever** for small projects. This guide walks you through deploying the entire CarbonCheck stack.

---

## Prerequisites

- GitHub account (free)
- Render.com account (free, no credit card needed)
- Your project pushed to GitHub

---

## Step 1: Push Project to GitHub

If not done already:

```bash
cd /home/beni/Downloads/test/carb/carboncheck

git init
git add .
git commit -m "Initial CarbonCheck commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/carboncheck.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

---

## Step 2: Create Render.com Account

1. Go to [render.com](https://render.com)
2. Click **Sign Up**
3. Connect with GitHub (choose "GitHub")
4. Authorize Render to access your repositories

---

## Step 3: Deploy Backend (FastAPI)

### Create New Web Service

1. In Render dashboard, click **New +** → **Web Service**
2. Select your `carboncheck` repository
3. Configure as follows:

| Field | Value |
|-------|-------|
| **Name** | `carboncheck-backend` |
| **Environment** | `Python 3` |
| **Region** | `Oregon (US West)` |
| **Branch** | `main` |
| **Root Directory** | `backend` |
| **Build Command** | `pip install -r requirements.txt` |
| **Start Command** | `gunicorn -w 4 -k uvicorn.workers.UvicornWorker app.main:app --bind 0.0.0.0:$PORT` |

### Add Environment Variables

Click **Environment** and add:

```
SUPABASE_URL=your_supabase_url_here
SUPABASE_KEY=your_supabase_key_here
FRONTEND_URL=https://carboncheck-frontend.onrender.com
```

(You'll get `FRONTEND_URL` after deploying frontend in Step 4)

### Deployment

Click **Deploy** and wait ~3 minutes. You'll get a URL like:
```
https://carboncheck-backend.onrender.com
```

---

## Step 4: Deploy Frontend (Next.js)

### Create New Web Service for Frontend

1. In Render dashboard, click **New +** → **Web Service**
2. Select your `carboncheck` repository
3. Configure as follows:

| Field | Value |
|-------|-------|
| **Name** | `carboncheck-frontend` |
| **Environment** | `Node` |
| **Region** | `Oregon (US West)` |
| **Branch** | `main` |
| **Root Directory** | `apps/web` |
| **Build Command** | `npm install && npm run build` |
| **Start Command** | `npm run start` |

### Add Environment Variables

Click **Environment** and add:

```
NEXT_PUBLIC_API_URL=https://carboncheck-backend.onrender.com
```

### Deployment

Click **Deploy** and wait ~5 minutes. You'll get a URL like:
```
https://carboncheck-frontend.onrender.com
```

---

## Step 5: Update Backend with Frontend URL

1. Go back to **carboncheck-backend** service
2. Click **Environment**
3. Update `FRONTEND_URL` to your Render frontend URL from Step 4

---

## Step 6: Verify Deployment

1. Open your frontend URL in browser:
   ```
   https://carboncheck-frontend.onrender.com
   ```

2. Select a project and click "Run Verification"

3. Verify you get a trusted/fraud result

---

## Troubleshooting

### Backend Won't Start

**Error:** `ModuleNotFoundError: No module named 'app'`

**Fix:** Make sure root directory is set to `backend`

---

### Frontend Shows "Cannot reach API"

**Error:** Verification fails silently

**Check:**
1. Ensure `NEXT_PUBLIC_API_URL` is set correctly
2. Backend environment variables are set (`SUPABASE_URL`, `SUPABASE_KEY`)
3. Click **Logs** on both services to see error messages

---

### Build Fails

**Error:** `npm install` fails

**Fix:** Add build cache to frontend:
1. In Render dashboard, go to **carboncheck-frontend**
2. Click **Settings** → **Build & Deploy**
3. Check "Auto-deploy" ✓
4. Redeploy by clicking **Manual Deploy**

---

### Slow Performance

**Issue:** First request takes 30+ seconds

**Normal on free tier** - Render spins down services after 15 minutes of inactivity. First request after spin-down is slow.

**Workaround:** Use [uptimerobot.com](https://uptimerobot.com) to ping your backend every 5 minutes (keeps it alive)

---

## Cost

- **Render.com:** $0 (completely free forever)
- **Supabase:** $0 (free tier)
- **Total:** **$0**

---

## Environment Variables Reference

### Backend (.env)
```
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_KEY=your-anon-key
FRONTEND_URL=https://carboncheck-frontend.onrender.com
```

### Frontend (.env.local)
```
NEXT_PUBLIC_API_URL=https://carboncheck-backend.onrender.com
```

---

## Next Steps

1. ✅ Deploy backend
2. ✅ Deploy frontend
3. ✅ Test verification flow
4. 📈 Monitor with Render logs
5. 🔄 Auto-redeploy on GitHub push (enabled by default)

---

## Continuous Deployment

Once deployed, every time you push to GitHub on the `main` branch, Render automatically redeploys both services. No manual steps needed!

```bash
git push origin main  # Automatically triggers redeploy
```

---

## Getting Your URLs

After deployment:
- **Frontend:** `https://carboncheck-frontend.onrender.com`
- **Backend API:** `https://carboncheck-backend.onrender.com`
- **Health Check:** `https://carboncheck-backend.onrender.com/health`

---

## Database

Your Supabase database is already hosted and connected. No changes needed for Render deployment - it automatically connects to the same PostgreSQL instance using the credentials in your environment variables.

---

## Additional Resources

- [Render Docs](https://render.com/docs)
- [Render Python Guide](https://render.com/docs/deploy-python)
- [Render Node Guide](https://render.com/docs/deploy-node)

