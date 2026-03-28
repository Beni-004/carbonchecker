# CarbonChain - Quick Deploy Reference
## One-Sheet Deployment Guide

---

## ⚡ 5-Minute Setup

### 1. Backend Start
```bash
cd carboncheck/backend
PYTHONPATH=$(pwd) python3 -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

### 2. Frontend Start (New Terminal)
```bash
cd carboncheck/apps/web
npm run dev
```

### 3. Access
- Frontend: http://localhost:3000
- API Docs: http://localhost:8000/docs
- Health Check: http://localhost:8000/health

---

## 🗂️ File Structure

```
carboncheck/
├── DEPLOYMENT_GUIDE.md          ← Full deployment guide
├── INTEGRATION.md               ← System architecture
├── QUICK_DEPLOY.md              ← This file
├── backend/
│   ├── requirements.txt          ← Install: pip install -r requirements.txt
│   ├── .env                      ← Configure Supabase URL & key
│   ├── app/
│   │   ├── main.py               ← FastAPI app
│   │   ├── db.py                 ← Database client
│   │   ├── routers/
│   │   │   ├── verify.py         ← POST /api/verify
│   │   │   └── leaderboard.py    ← GET /api/leaderboard
│   │   └── services/
│   │       └── verify_service.py ← Verification logic
│   └── supabase_local/
│       └── migrations/
│           └── 20260324_001_init_carboncheck.sql ← DB schema
└── apps/web/
    ├── .env.local                ← Set NEXT_PUBLIC_API_URL
    ├── public/
    │   └── carbon2.html          ← Main UI
    └── app/page.tsx              ← Entry point
```

---

## 🔧 Configuration

### Backend (.env)
```env
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-api-key
FRONTEND_URL=http://localhost:3000
```

### Frontend (.env.local)
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

---

## 🧪 Testing Quick Commands

```bash
# Health check
curl http://localhost:8000/health

# Test verification
curl -X POST http://localhost:8000/api/verify \
  -H "Content-Type: application/json" \
  -d '{"creditId": "VCS-2024-001"}'

# Test leaderboard
curl http://localhost:8000/api/leaderboard?limit=5

# Frontend smoke test
curl http://localhost:3000 | grep -q "CarbonChain" && echo "✅ OK" || echo "❌ Failed"
```

---

## 🚀 API Endpoints Reference

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/health` | Health check |
| POST | `/api/verify` | Verify a credit |
| GET | `/api/leaderboard` | Get top frauds |

### Verify Credit
```bash
curl -X POST http://localhost:8000/api/verify \
  -H "Content-Type: application/json" \
  -d '{
    "creditId": "VCS-2024-001"
  }'
```

**Response:**
```json
{
  "credit_id": "VCS-2024-001",
  "trust_score": 85.5,
  "registry": "Verra",
  "is_fraud": false
}
```

---

## 🛠️ Common Issues & Fixes

| Issue | Fix |
|-------|-----|
| Port 8000 in use | `lsof -i :8000` then `kill -9 <PID>` |
| Module not found | `export PYTHONPATH=$(pwd)` before running |
| Database connection failed | Check .env SUPABASE_URL and SUPABASE_KEY |
| CORS error | Ensure backend running, check API_URL in .env.local |
| npm install fails | `rm -rf node_modules package-lock.json` then `npm install` |

---

## 📊 Project Browser

**Default Projects:** 30 test projects available
- Filters: Status, Program, Country
- Countries: Turkey, India, USA, Iceland, Saudi Arabia, etc.
- Status: Verified, Validated, Under Development

**How it works:**
1. Loads from localStorage (24hr cache)
2. Falls back to hardcoded list
3. Shows in browser sidebar
4. Select → Click "Run Verification"

---

## 🎯 Production Checklist

- [x] Backend starts without errors
- [x] Frontend redirects to `/carbon2.html`
- [x] API returns 200 on health check
- [x] Verification flow works end-to-end
- [x] Results display correctly
- [x] No console errors
- [x] Database backups enabled
- [x] Logs collected & monitored

---

## 📈 Performance Targets

| Operation | Target |
|-----------|--------|
| Page Load | <2s |
| Verification | <500ms |
| Leaderboard | <200ms |
| Search | <100ms |

---

## 🔐 Security Notes

- API keys in `.env` (not in git)
- CORS limited to frontend URL
- Input validation on all endpoints
- Database uses parameterized queries
- Rate limiting on endpoints (future)

---

## 📝 Database Tables

### carbon_credits
- Stores verification results
- Indexed by: credit_id

### trust_scores
- Stores fraud probabilities
- Indexed by: credit_id

### leaderboard_cache
- Cached rankings
- Updated every hour

---

## 🔄 One-Click Deploy Script

**Create `deploy.sh`:**
```bash
#!/bin/bash
echo "Starting CarbonChain..."
(cd backend && PYTHONPATH=$(pwd) python3 -m uvicorn app.main:app --host 0.0.0.0 --port 8000) &
(cd apps/web && npm run dev) &
wait
```

**Run:**
```bash
chmod +x deploy.sh
./deploy.sh
```

---

## 📞 Support

| Topic | Location |
|-------|----------|
| Full Setup | See DEPLOYMENT_GUIDE.md |
| Architecture | See INTEGRATION.md |
| API Docs | http://localhost:8000/docs |
| Database | Supabase dashboard |
| Frontend Code | `apps/web/public/carbon2.html` |

---

## 🎓 Learning Path

1. Read this file (5 min)
2. Run `deploy.sh` (2 min)
3. Test endpoints (5 min)
4. Read INTEGRATION.md (15 min)
5. Modify & extend (as needed)

**Total: ~30 minutes to full understanding**

---

**Version:** 1.0  
**Last Updated:** March 28, 2026  
**Status:** ✅ Ready to Deploy
