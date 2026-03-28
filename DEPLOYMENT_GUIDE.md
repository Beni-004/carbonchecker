# CarbonChain - Complete Deployment Guide
## Registry + Integration + Backend Setup

**Date:** March 28, 2026  
**Status:** Production Ready  
**Version:** 1.0.0

---

## 📋 Table of Contents

1. [System Architecture](#system-architecture)
2. [Prerequisites](#prerequisites)
3. [Backend Setup](#backend-setup)
4. [Frontend Setup](#frontend-setup)
5. [Database Configuration](#database-configuration)
6. [Deployment Steps](#deployment-steps)
7. [Testing](#testing)
8. [Troubleshooting](#troubleshooting)

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    CARBONCHAIN SYSTEM                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  FRONTEND (Carbon2.html)         BACKEND (FastAPI)          │
│  ├─ Hero Section              ├─ /health                    │
│  ├─ Project Browser           ├─ POST /api/verify           │
│  ├─ Verification Engine       ├─ GET /api/leaderboard       │
│  ├─ Results Display           └─ Database Integration       │
│  └─ Registry Search                                         │
│         ↓                              ↓                     │
│    (HTTP POST)              (Supabase/PostgreSQL)           │
│    /api/verify                                              │
│         ↓                                                    │
│    Carbon Credit Verification & Trust Scoring               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Prerequisites

### Required Software
- **Python 3.10+** (for backend)
- **Node.js 18+** (for frontend)
- **PostgreSQL/Supabase** (database)
- **Git** (version control)

### Required Accounts
- Supabase account (https://supabase.com)
- (Optional) GitHub for CI/CD

### System Requirements
- 2GB RAM minimum
- 500MB disk space
- Ports 3000 (frontend), 8000 (backend) available

---

## Backend Setup

### Step 1: Install Python Dependencies

```bash
cd carboncheck/backend
python3 -m pip install -r requirements.txt
```

**requirements.txt contents:**
```
fastapi==0.109.0
uvicorn[standard]==0.27.0
pydantic==2.6.0
pydantic-settings==2.1.0
supabase==2.3.5
pytest==7.4.4
pytest-asyncio==0.23.4
websockets>=15.0
```

### Step 2: Environment Configuration

Create `.env` file in `backend/` directory:

```env
# Supabase Configuration
SUPABASE_URL=https://oyevylxqjeokjfsuacau.supabase.co
SUPABASE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Frontend Integration
FRONTEND_URL=http://localhost:3000

# API Configuration
API_HOST=0.0.0.0
API_PORT=8000
API_LOG_LEVEL=info
```

### Step 3: Database Migration

```bash
# Copy SQL migration
cd backend/supabase_local/migrations/
```

**Migration creates 3 tables:**
- `carbon_credits` - Credit verification records
- `trust_scores` - Scoring data
- `leaderboard_cache` - Leaderboard rankings

### Step 4: Start Backend Server

```bash
cd backend
PYTHONPATH=/path/to/carboncheck/backend \
python3 -m uvicorn app.main:app \
  --host 0.0.0.0 \
  --port 8000 \
  --no-access-log
```

**Expected output:**
```
INFO:     Started server process [1234]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

**Verify health:**
```bash
curl http://localhost:8000/health
# Response: {"status":"healthy"}
```

---

## Frontend Setup

### Step 1: Install Node Dependencies

```bash
cd carboncheck/apps/web
npm install
```

### Step 2: Environment Configuration

Create `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

### Step 3: Frontend Structure

**Main Files:**
- `public/carbon2.html` - Complete verification interface
- `app/page.tsx` - Entry point (redirects to carbon2.html)
- `lib/api.ts` - API integration layer

### Step 4: Start Frontend Server

```bash
npm run dev
```

**Expected output:**
```
> next dev

  ▲ Next.js 14.2.3
  - Local:        http://localhost:3000
  ✓ Ready in 3.2s
```

---

## Database Configuration

### Supabase Setup

1. **Create Supabase Project**
   - Visit: https://supabase.com/dashboard
   - Click "New Project"
   - Fill in project details

2. **Run Database Migration**
   - Go to SQL Editor
   - Create new query
   - Paste migration from `backend/supabase_local/migrations/20260324_001_init_carboncheck.sql`
   - Click "Run"

3. **Verify Tables**
   ```bash
   cd backend
   python3 test_db_connection.py
   ```

   **Expected output:**
   ```
   ✓ carbon_credits table exists
   ✓ trust_scores table exists
   ✓ leaderboard_cache table exists
   ```

### Table Schemas

**carbon_credits:**
```sql
- id (UUID, Primary Key)
- credit_id (String, Unique)
- registry (String)
- status (String)
- trust_score (Float)
- created_at (Timestamp)
- updated_at (Timestamp)
```

**trust_scores:**
```sql
- id (UUID, Primary Key)
- credit_id (String, Foreign Key)
- fraud_probability (Float)
- confidence_level (Float)
- risk_category (String)
- created_at (Timestamp)
```

**leaderboard_cache:**
```sql
- id (UUID, Primary Key)
- credit_id (String)
- trust_score (Float)
- rank (Integer)
- category (String)
- updated_at (Timestamp)
```

---

## Deployment Steps

### Local Deployment Checklist

- [ ] Backend dependencies installed
- [ ] Backend `.env` configured
- [ ] Database migration applied
- [ ] Frontend dependencies installed
- [ ] Frontend `.env.local` configured
- [ ] API ports 8000 available
- [ ] Frontend port 3000 available

### Quick Deploy Script

Create `deploy.sh`:

```bash
#!/bin/bash

echo "🚀 Starting CarbonChain Deployment..."

# Backend
echo "📦 Starting Backend..."
cd carboncheck/backend
PYTHONPATH=$(pwd) python3 -m uvicorn app.main:app \
  --host 0.0.0.0 \
  --port 8000 &
BACKEND_PID=$!

sleep 2

# Frontend
echo "🎨 Starting Frontend..."
cd ../apps/web
npm run dev &
FRONTEND_PID=$!

echo "✅ CarbonChain running!"
echo "   Backend:  http://localhost:8000"
echo "   Frontend: http://localhost:3000"
echo ""
echo "Press Ctrl+C to stop both services"

wait $BACKEND_PID $FRONTEND_PID
```

**Make executable and run:**
```bash
chmod +x deploy.sh
./deploy.sh
```

### Production Deployment

#### Using Docker

Create `Dockerfile`:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY backend/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY backend/ ./backend/

ENV PYTHONPATH=/app/backend
EXPOSE 8000

CMD ["python3", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Build and run:**
```bash
docker build -t carbonchain-backend .
docker run -p 8000:8000 \
  -e SUPABASE_URL=your_url \
  -e SUPABASE_KEY=your_key \
  carbonchain-backend
```

#### Using Vercel (Frontend)

1. Push code to GitHub
2. Connect repository to Vercel
3. Set environment variables:
   - `NEXT_PUBLIC_API_URL=https://your-api-domain.com`
4. Deploy

#### Using Railway/Heroku (Backend)

1. Connect Git repository
2. Set environment variables
3. Deploy

---

## Testing

### Unit Tests

```bash
cd backend
pytest test_db_connection.py -v
```

### Integration Tests

```bash
pytest test_integration.py -v
```

### Manual API Testing

**Test Verification Endpoint:**
```bash
curl -X POST http://localhost:8000/api/verify \
  -H "Content-Type: application/json" \
  -d '{"creditId": "VCS-2024-001"}'
```

**Expected Response:**
```json
{
  "credit_id": "VCS-2024-001",
  "trust_score": 85.5,
  "registry": "Verra",
  "status": "verified",
  "confidence": 0.92
}
```

**Test Leaderboard Endpoint:**
```bash
curl http://localhost:8000/api/leaderboard?limit=10
```

### Frontend Testing

1. Open http://localhost:3000
2. Should redirect to `/carbon2.html`
3. Test verification flow:
   - Select a project from browser
   - Click "Run Verification"
   - Should see result panel with score

---

## Troubleshooting

### Backend Issues

**Issue: "ModuleNotFoundError: No module named 'app'"**
```bash
# Solution: Set PYTHONPATH
export PYTHONPATH=/path/to/carboncheck/backend
python3 -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

**Issue: "Port 8000 already in use"**
```bash
# Find and kill process
lsof -i :8000
kill -9 <PID>
```

**Issue: "Database connection failed"**
- Verify Supabase credentials in `.env`
- Check internet connectivity
- Verify database migration was applied

### Frontend Issues

**Issue: "Cannot GET /"**
- Verify frontend is running on port 3000
- Check that `app/page.tsx` redirects to `/carbon2.html`
- Verify `public/carbon2.html` exists

**Issue: "API calls failing"**
- Verify backend is running on port 8000
- Check `.env.local` has correct `NEXT_PUBLIC_API_URL`
- Check browser console for CORS errors

**Issue: "Projects not loading"**
- Check browser console for errors
- Verify fallback projects are loading
- Check localStorage for cache

### Database Issues

**Issue: "Table does not exist"**
```bash
# Re-run migration
python3 backend/run_migration.py
```

**Issue: "Connection timeout"**
- Check Supabase dashboard for service status
- Verify credentials in `.env`
- Test connection: `python3 backend/test_db_connection.py`

---

## Performance Optimization

### Frontend Caching
- Project cache: 24 hours (localStorage)
- Browser cache: Use cache headers

### Backend Optimization
- Database indexing on `credit_id`
- Result caching with Redis (optional)
- Connection pooling enabled

### Network Optimization
- Enable GZIP compression
- Minify frontend assets
- Use CDN for static files

---

## Security Checklist

- [ ] API keys stored in environment variables
- [ ] CORS configured for frontend domain
- [ ] HTTPS enabled in production
- [ ] Database backups configured
- [ ] Rate limiting enabled
- [ ] Input validation on all endpoints
- [ ] SQL injection prevention verified

---

## Maintenance

### Regular Tasks

**Daily:**
- Monitor application logs
- Check error rates
- Verify database connectivity

**Weekly:**
- Review leaderboard data
- Check cache hit rates
- Update project browser cache

**Monthly:**
- Database backup verification
- Security audit
- Performance analysis

### Updating Dependencies

```bash
# Backend
cd backend
pip install --upgrade -r requirements.txt
pip freeze > requirements.txt

# Frontend
cd apps/web
npm update
npm audit fix
```

---

## Support & Monitoring

### Logging

Backend logs to stdout. To write to file:
```bash
python3 -m uvicorn app.main:app --log-level info > server.log 2>&1
```

### Health Monitoring

Create monitoring script:
```bash
#!/bin/bash
while true; do
  BACKEND=$(curl -s http://localhost:8000/health | jq -r '.status')
  FRONTEND=$(curl -s http://localhost:3000 | grep -q "CarbonChain" && echo "ok" || echo "error")
  
  echo "Backend: $BACKEND | Frontend: $FRONTEND"
  sleep 30
done
```

---

## Additional Resources

- **API Documentation**: http://localhost:8000/docs
- **Frontend Code**: `apps/web/`
- **Backend Code**: `backend/app/`
- **Database**: Supabase dashboard
- **Git Repository**: See SETUP.md

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-03-28 | Initial release with registry, integration, and backend |

---

**Last Updated:** March 28, 2026  
**Maintainer:** CarbonChain Team
