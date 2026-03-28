# CarbonChain - Integration Architecture
## Registry + Frontend + Backend Complete Flow

---

## 1. SYSTEM COMPONENTS

### Frontend Layer (carbon2.html)
- **Location**: `apps/web/public/carbon2.html`
- **Type**: Standalone HTML5 + JavaScript
- **Size**: ~120KB
- **Dependencies**: None (pure HTML/CSS/JS)
- **Browser Support**: Chrome, Firefox, Safari, Edge

**Key Modules:**
- Cursor animation engine
- Project browser with filtering
- Search & sort functionality
- Verification form
- Result visualization
- FAQ accordion

### Registry Layer (Project Browser)
- **Data Source**: Fallback hardcoded projects (30 available)
- **Remote Source**: Carbon registry API (future)
- **Caching**: localStorage 24-hour cache
- **Update**: Manual refresh button + background fetch
- **Filters**: Status, Program, Country, Name
- **Sort**: Recent, Oldest, Name (A-Z)

**Available Projects:**
- 30 default projects across 12 countries
- Statuses: Verified, Validated, Under Development, Under Validation
- Programs: ICR, FCC

### Backend Layer (FastAPI)
- **Location**: `backend/app/main.py`
- **Port**: 8000
- **Framework**: FastAPI with Uvicorn
- **Database**: Supabase (PostgreSQL)
- **Authentication**: API Key (future)

**Endpoints:**
1. `GET /health` - Health check
2. `POST /api/verify` - Single credit verification
3. `GET /api/leaderboard` - Leaderboard rankings

### Database Layer (Supabase)
- **Service**: PostgreSQL hosted on Supabase
- **Tables**: 3 main tables
- **Backup**: Automatic daily backups
- **Replication**: High availability enabled

---

## 2. DATA FLOW ARCHITECTURE

### User Journey

```
┌──────────────┐
│   User       │
│  Browser     │
└──────┬───────┘
       │
       ↓ HTTP GET
   ┌─────────────────────┐
   │   Frontend          │
   │  carbon2.html       │
   │  (Port 3000)        │
   └──────┬──────────────┘
          │
          ├─ Loads project list
          │  (localStorage → fallback)
          │
          ├─ User selects project
          │  (ID #388, Saudi Aramco)
          │
          └─ User clicks "Run Verification"
             │
             ↓ HTTP POST (JSON)
          ┌──────────────────────┐
          │  Backend API         │
          │  /api/verify         │
          │  (Port 8000)         │
          └────────┬─────────────┘
                   │
                   ├─ Validate credit ID
                   ├─ Query database
                   ├─ Run ML model
                   ├─ Calculate trust_score
                   ├─ Save result
                   │
                   └─ HTTP Response (JSON)
                      │
                      ↓ 
          ┌──────────────────────┐
          │  Frontend            │
          │  Displays Result     │
          │  - Status badge      │
          │  - Trust score       │
          │  - Registry info     │
          │  - Risk level        │
          └──────────────────────┘
```

---

## 3. API CONTRACTS

### Verification Endpoint

**Request:**
```json
POST http://localhost:8000/api/verify
Content-Type: application/json

{
  "creditId": "VCS-2024-001"
}
```

**Response (Success):**
```json
HTTP/1.1 200 OK
{
  "credit_id": "VCS-2024-001",
  "trust_score": 85.5,
  "registry": "Verra",
  "status": "verified",
  "is_fraud": false,
  "confidence": 0.92,
  "risk_level": "low",
  "details": {
    "double_count_check": "CLEAR",
    "baseline_integrity": "PASS",
    "timestamp": "2026-03-28T10:30:00Z"
  }
}
```

**Response (Not Found):**
```json
HTTP/1.1 404 Not Found
{
  "credit_id": "UNKNOWN-999",
  "trust_score": 0,
  "status": "not_found",
  "is_fraud": false
}
```

**Response (Error):**
```json
HTTP/1.1 500 Internal Server Error
{
  "detail": "Database connection failed"
}
```

### Leaderboard Endpoint

**Request:**
```
GET http://localhost:8000/api/leaderboard?limit=10&category=vcs
```

**Response:**
```json
HTTP/1.1 200 OK
[
  {
    "rank": 1,
    "credit_id": "VCS-2024-001",
    "trust_score": 95,
    "category": "vcs"
  },
  ...
]
```

### Health Check

**Request:**
```
GET http://localhost:8000/health
```

**Response:**
```json
HTTP/1.1 200 OK
{
  "status": "healthy"
}
```

---

## 4. PROJECT BROWSER FLOW

```
┌─────────────────────────────────────┐
│   Page Load (carbon2.html)          │
└────────────────┬────────────────────┘
                 │
                 ↓
      ┌─────────────────────┐
      │  Check localStorage │
      │  "carbonProjects"   │
      └──────┬──────────────┘
             │
        ┌────┴────┐
        │          │
   Cache Hit   Cache Miss
        │          │
        ↓          ↓
  Load from    Try fetch from
  localStorage  Registry API
        │          │
        ├──────────┤
        │          
        ↓
    ┌──────────────┐
    │ Fallback to  │
    │  Hardcoded   │
    │ 30 projects  │
    └──────┬───────┘
           │
           ↓
    ┌──────────────────┐
    │ Render as list   │
    │ with status      │
    │ badges           │
    └──────┬───────────┘
           │
           ↓
  ┌────────────────────┐
  │ User interaction   │
  ├────────────────────┤
  │ • Search by name   │
  │ • Filter by status │
  │ • Sort by date     │
  │ • Select project   │
  └────────┬───────────┘
           │
           ↓
    ┌──────────────────┐
    │ Display selected │
    │ project details  │
    └──────────────────┘
```

---

## 5. VERIFICATION PROCESS FLOW

```
┌──────────────────────────────┐
│ User clicks "Run Verification"│
└────────────┬─────────────────┘
             │
             ↓
┌────────────────────────────────┐
│ Frontend: verifyCreditFrontend() │
├────────────────────────────────┤
│ 1. Validate selected project    │
│ 2. Extract creditId             │
│ 3. Log to console               │
│ 4. Disable verify button        │
│ 5. Show loading spinner         │
└────────────┬───────────────────┘
             │
             ↓ HTTP POST
┌────────────────────────────────┐
│ Backend: POST /api/verify      │
├────────────────────────────────┤
│ 1. Receive creditId             │
│ 2. Validate format              │
│ 3. Query carbon_credits table   │
│ 4. If not found: create entry   │
│ 5. Calculate trust_score        │
│ 6. Run fraud detection model    │
│ 7. Save to trust_scores table   │
│ 8. Update leaderboard_cache     │
│ 9. Return JSON response         │
└────────────┬───────────────────┘
             │
             ↓ HTTP Response
┌────────────────────────────────┐
│ Frontend: displayResult(data)   │
├────────────────────────────────┤
│ 1. Receive response JSON        │
│ 2. Determine verdict class      │
│    (genuine/fraud/unknown)      │
│ 3. Update result panel          │
│ 4. Animate confidence bar       │
│ 5. Display metadata             │
│ 6. Show status badge            │
│ 7. Re-enable verify button      │
└────────────────────────────────┘
```

---

## 6. CACHING STRATEGY

### Frontend Caching

**localStorage Cache:**
- **Key**: `carbonProjects`
- **TTL**: 24 hours
- **Size**: ~50KB typical
- **Strategy**: Load-first

```javascript
// Cache flow
1. Check localStorage for "carbonProjects"
2. If valid (not expired): Use cached data
3. If expired or missing: Fetch fresh data
4. Try remote registry API (with timeout)
5. Fallback to hardcoded projects
6. Save to localStorage with expiry timestamp
```

**Cache Expiry Check:**
```javascript
const cachedData = localStorage.getItem('carbonProjects');
const cacheExpiry = localStorage.getItem('carbonProjectsExpiry');
const now = Date.now();

if (cachedData && cacheExpiry && now < parseInt(cacheExpiry)) {
  // Cache valid, use it
} else {
  // Cache expired, refresh
}
```

### Backend Caching (Future)

**Redis Cache Layer:**
- Verification results: 1 hour
- Leaderboard: 30 minutes
- Registry data: 24 hours
- Cost: ~$5/month

---

## 7. ERROR HANDLING

### Frontend Error Handling

```javascript
try {
  const response = await fetch(`${API_BASE}/api/verify`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ creditId }),
  });

  if (!response.ok) {
    throw new Error(`API error: ${response.status}`);
  }

  const data = await response.json();
  displayResult(data);
} catch (error) {
  console.error('[CarbonChain] Error:', error);
  alert('Error verifying credit. Please try again.');
  panel.style.display = 'none';
}
```

### Backend Error Handling

**Error Codes:**
- `200`: Success
- `400`: Invalid input
- `404`: Credit not found
- `500`: Server error
- `503`: Database unavailable

**Example Error Response:**
```json
{
  "detail": "Database connection failed",
  "status_code": 503,
  "timestamp": "2026-03-28T10:30:00Z"
}
```

---

## 8. INTEGRATION CHECKLIST

### Pre-Deployment

- [ ] Backend dependencies installed (`pip install -r requirements.txt`)
- [ ] Frontend dependencies installed (`npm install`)
- [ ] Supabase database created and configured
- [ ] Database migration applied
- [ ] Environment variables set (.env and .env.local)
- [ ] API endpoints tested with curl
- [ ] Frontend can reach backend API
- [ ] Project browser loads projects
- [ ] Verification flow works end-to-end

### Ready to Deploy

- [ ] All tests pass (`pytest`)
- [ ] No console errors in browser
- [ ] Backend responds to `/health` check
- [ ] Verification returns real trust scores
- [ ] Results display correctly
- [ ] Leaderboard endpoint works
- [ ] Performance acceptable (<1s response time)
- [ ] Database backups configured

---

## 9. PERFORMANCE METRICS

### Expected Performance

| Metric | Target | Acceptable |
|--------|--------|-----------|
| Page Load | <2s | <3s |
| Verification | <500ms | <1s |
| Leaderboard | <200ms | <500ms |
| Project Search | <100ms | <200ms |
| DB Query | <50ms | <100ms |
| API Response | <100ms | <200ms |

### Load Testing

```bash
# With Apache Bench
ab -n 1000 -c 10 http://localhost:8000/health

# Expected: ~1000 requests/second
```

---

## 10. MONITORING & ALERTS

### Key Metrics to Monitor

**Frontend:**
- Page load time
- JavaScript errors
- API call failures
- Browser compatibility

**Backend:**
- Request latency
- Error rate
- Database connections
- CPU/Memory usage

**Database:**
- Query performance
- Connection pool status
- Backup status
- Data sync status

### Alert Thresholds

- API response time > 1 second: Warning
- Error rate > 5%: Critical
- Database unavailable: Critical
- Disk space < 10%: Warning

---

## 11. DEPLOYMENT CONFIGURATION

### Environment Variables

**Backend (.env):**
```
SUPABASE_URL=https://oyevylxqjeokjfsuacau.supabase.co
SUPABASE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
FRONTEND_URL=http://localhost:3000
API_HOST=0.0.0.0
API_PORT=8000
```

**Frontend (.env.local):**
```
NEXT_PUBLIC_API_URL=http://localhost:8000
```

---

## 12. ROLLBACK PROCEDURE

If deployment issues occur:

1. **Stop services:**
   ```bash
   kill $(lsof -t -i:8000)  # Backend
   kill $(lsof -t -i:3000)  # Frontend
   ```

2. **Check logs for errors:**
   ```bash
   # Backend logs
   cat server.log | tail -50
   
   # Database logs
   # Check Supabase dashboard
   ```

3. **Verify database:**
   ```bash
   python3 backend/test_db_connection.py
   ```

4. **Retry deployment:**
   ```bash
   ./deploy.sh
   ```

---

## Summary

This integrated system provides:
- ✅ Beautiful, responsive frontend
- ✅ Real backend verification
- ✅ Persistent database storage
- ✅ Project registry browser
- ✅ Smart caching strategies
- ✅ Error handling & recovery
- ✅ Easy deployment

**Total Setup Time:** ~30 minutes
**Deployment Time:** ~2 minutes
**Zero Downtime Updates:** Yes (with proper deployment)
