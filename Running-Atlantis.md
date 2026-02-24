# Running Atlantis

## Prerequisites

### Required Software
- **Python 3.11+** (tested on 3.11.7)
- **Node.js 20+** (for Next.js frontend)
- **npm** (package manager - standardized, no yarn/pnpm)
- **Git** (for cloning and version control)

### Required API Keys
- **Anthropic API Key** (Claude 4.5 family access)
  - Get from: https://console.anthropic.com/settings/keys
  - Store in `.env` file (see setup below)
- **Tavily API Key** (for Sydyn web search)
  - Get from: https://tavily.com
  - Optional for Atlantis governance, required for Sydyn

### System Requirements
- **RAM:** 4GB minimum, 8GB recommended (for large archive processing)
- **Disk:** 1GB free space (for output/ directory and node_modules/)
- **Network:** Stable internet connection (API calls, npm installs)

---

## Installation

### 1. Clone Repository
```bash
git clone https://github.com/teddygcodes/atlantis.git
cd atlantis
```

### 2. Backend Setup (Python)
```bash
# Create virtual environment (recommended)
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install Python dependencies (includes Sydyn)
pip install -r requirements.txt
pip install -r sydyn/requirements.txt

# Verify installation
python3 -c "from core.engine import AtlantisEngine; print('✓ Backend ready')"
python3 -c "from sydyn.engine import SydynEngine; print('✓ Sydyn ready')"
```

### 3. Frontend Setup (Next.js)
```bash
# Install Node dependencies
npm install

# Verify build
npm run build
```

### 4. Environment Configuration
Create `.env` file in project root:
```bash
# Copy example template
cp .env.example .env

# Edit with your API keys
nano .env
```

Add your API keys:
```
ANTHROPIC_API_KEY=sk-ant-api03-YOUR_KEY_HERE
TAVILY_API_KEY=tvly-YOUR_KEY_HERE
```

**Security:** `.env` is in `.gitignore` - never commit API keys to git.

---

## Running the Engine

### Quick Start (10-Domain Demo)
```bash
# Run with all 10 research domains (recommended first run)
python3 __main__.py --demo-10-domains
```

Expected output:
```
============================================================
  ATLANTIS V2.2
  The Lost Civilization, Rebuilt — Adversarial Knowledge Engine
============================================================

  [Phase 0] Founder Research — Free-Form Deposits
  Phase 0 complete. 20 Founder profiles archived.

  [Phase 1] Founding Era — Rival Pair Formation
  DEMO PAIR FORMED: Mathematics_Alpha vs Mathematics_Beta in 'Mathematics'
  ... (10 pairs total)
  Phase 1 complete. 10 rival pairs formed.

  [Phase 2] Autonomous Governance
  Cycle 1/3
  Processing 10 rival pairs...
```

### Command-Line Options

#### Mode Flags
```bash
# 10-domain demo (STEM + social sciences + humanities)
python3 __main__.py --demo-10-domains

# Electrical engineering demo (2 domains)
python3 __main__.py --demo-electrical

# Mock mode (fast, low-cost testing)
python3 __main__.py --mock

# Default mode (dynamic Founder voting, slower)
python3 __main__.py
```

#### Utility Flags
```bash
# Force clean start (delete previous run data)
python3 __main__.py --demo-10-domains --force-clean

# Dry run (show what would happen, no API calls)
python3 __main__.py --dry-run

# Verbose logging
python3 __main__.py --demo-10-domains --verbose
```

#### Combined Example
```bash
# Common dev workflow: fresh 10-domain run with verbose logs
python3 __main__.py --demo-10-domains --force-clean --verbose
```

---

## Running Sydyn API

Sydyn is Atlantis's standalone adversarial search engine with real-time SSE streaming.

### Start the API Server
```bash
# From project root
uvicorn sydyn.api:app --reload --port 8000

# Expected output:
# [SYDYN API] Starting up...
# [SYDYN API] ✓ Anthropic API key verified
# [SYDYN API] ✓ Tavily API key found
# [SYDYN API] ✓ Sydyn engine initialized
# [SYDYN API] 🚀 Server ready
# INFO:     Uvicorn running on http://127.0.0.1:8000
```

### Test the API

#### Health Check
```bash
curl http://localhost:8000/health

# Response:
# {
#   "status": "healthy",
#   "sydyn_ready": true,
#   "api_keys_valid": true
# }
```

#### Query Endpoint (SSE Streaming)
```bash
curl -N -X POST http://localhost:8000/api/query \
  -H "Content-Type: application/json" \
  -d '{"query":"What is the speed of light?"}'

# Response (Server-Sent Events):
# data: {"type":"status","message":"Initializing Sydyn pipeline..."}
# data: {"type":"status","message":"Checking knowledge base..."}
# data: {"type":"status","message":"Classifying query..."}
# data: {"type":"status","message":"Query classified as FAST mode"}
# data: {"type":"status","message":"Building evidence pack..."}
# data: {"type":"status","message":"Researcher drafting 3 claims"}
# data: {"type":"status","message":"Adversary generated 2 attacks"}
# data: {"type":"status","message":"Judge evaluating..."}
# data: {"type":"status","message":"Judge verdict: PASS"}
# data: {"type":"result","data":{
#   "answer_bullets": ["• The speed of light in vacuum is 299,792,458 m/s", ...],
#   "confidence": "HIGH",
#   "confidence_score": 0.92,
#   "sources": [{"title":"Speed of light","url":"https://...","credibility":"0.95"}],
#   "constitutional_violations": [],
#   "audit_trail": {
#     "mode": "fast",
#     "researcher_claims": 3,
#     "adversary_attacks": 2,
#     "attacks_survived": 1,
#     "judge_verdict": "PASS",
#     "reasoning": "High citation quality, no constitutional violations",
#     "cached": false,
#     "cache_age_days": 0
#   }
# }}
# data: {"type":"done"}
```

### Production Deployment
```bash
# Install production server
pip install gunicorn

# Run with gunicorn (for production)
gunicorn sydyn.api:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000

# Or use Docker
docker build -t atlantis-sydyn -f sydyn/Dockerfile .
docker run -p 8000:8000 --env-file .env atlantis-sydyn
```

### API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | API info and version |
| `/health` | GET | Health check with API key validation |
| `/api/query` | POST | Execute Sydyn query with SSE streaming |

### Query Modes

Sydyn automatically classifies queries into three modes:

- **Fast** (Researcher + Adversary + Judge) - For factual/scientific queries
- **Strict** (+ Critic) - For controversial/liability topics
- **Liability** (stricter thresholds) - For legal/medical/financial advice

Override with manual mode selection:
```bash
curl -N -X POST http://localhost:8000/api/query \
  -H "Content-Type: application/json" \
  -d '{"query":"What is quantum entanglement?","mode":"strict"}'
```

### Knowledge Base Caching

Sydyn caches validated answers for 90 days. Cached results:
- Return instantly (no LLM calls)
- Include full metadata (confidence, sources, violations, audit trail)
- Show cache age and validation count
- Marked with `"cached": true` in response

Example cached response:
```json
{
  "audit_trail": {
    "cached": true,
    "cache_age_days": 7,
    "reasoning": "Cached result validated 7 days ago"
  }
}
```

---

## Data Pipeline: Engine → Frontend

### Step 1: Run Engine (Governance Cycles)
```bash
python3 __main__.py --demo-10-domains
```

**Outputs:**
- `output/atlantis.db` - SQLite database with full archive
- `output/logs/cycle_N.md` - Human-readable cycle logs
- `output/domain_health.json` - DMI metrics per domain
- `output/cost_summary.json` - API cost tracking

### Step 2: Generate Site Data
```bash
python3 generate_site_data.py
```

**What it does:**
- Reads `output/atlantis.db`
- Extracts archive entries, states, debates, domain pairs
- Exports TypeScript file: `lib/data.ts`

**Outputs:**
```typescript
// lib/data.ts
export const HYPOTHESES: Hypothesis[] = [...];
export const DEBATES: Debate[] = [...];
export const STATES: StateEntity[] = [...];
export const DOMAIN_PAIRS: DomainPair[] = [...];
```

### Step 3: Run Frontend (Next.js)
```bash
# Development server
npm run dev
# Visit: http://localhost:3000

# Production build
npm run build
npm start
```

### Step 4: Deploy to Vercel
```bash
# First time setup
npm install -g vercel
vercel login

# Deploy
vercel --prod
```

**Note:** Vercel reads `lib/data.ts` at build time - regenerate before deploying.

---

## Troubleshooting

### Engine Issues

#### Problem: `KeyError: 'model'` on startup
```
KeyError: 'model'
  File "core/llm.py", line 147, in complete
    model = model or API_CONFIG["model"]
```

**Fix:** Missing API_CONFIG keys in `config/settings.py`. Verify:
```python
API_CONFIG = {
    "model": "claude-sonnet-4-5-20250929",  # ADD THIS
    "max_tokens": 4096,                      # ADD THIS
    "temperature": 0.7,                      # ADD THIS
    "rate_limit_seconds": 0.1,
    ...
}
```

#### Problem: `ANTHROPIC_API_KEY not found`
**Fix:**
1. Check `.env` file exists in project root
2. Verify key format: `ANTHROPIC_API_KEY=sk-ant-api03-...`
3. No quotes needed around key
4. Restart terminal to reload environment

### Sydyn API Issues

#### Problem: `SQLite objects created in a thread can only be used in that same thread`
**Fix:** Already resolved in v2.2 with `check_same_thread=False` in `sydyn/schema.py`

#### Problem: Sydyn returns cached results but missing metadata
**Fix:** Already resolved in v2.2 - cached results now include full metadata (confidence_band, sources, violations, audit_trail)

#### Problem: No real-time status updates during query
**Fix:** Ensure you're using `-N` flag with curl (no buffering):
```bash
curl -N -X POST http://localhost:8000/api/query ...
```

#### Problem: CORS errors when calling from frontend
**Fix:** Update `allow_origins` in `sydyn/api.py`:
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://yourdomain.com",
        "http://localhost:3000",
    ],
    ...
)
```

### Frontend Issues

#### Problem: `npm run build` fails with TypeScript errors
```
Type 'string | undefined' is not assignable to type 'string'
```

**Fix:** Missing null checks. Common in:
- `components/state-profile.tsx:304` - Empty stateHypotheses array
- `lib/data.ts` - Missing field exports from generate_site_data.py

**Resolution:**
```bash
# Regenerate data file
python3 generate_site_data.py

# Rebuild
npm run build
```

---

## Performance Tips

### Speed Up Development Cycles

1. **Use Mock Mode for Testing**
   ```bash
   python3 __main__.py --mock  # No API calls, instant
   ```

2. **Reduce Governance Cycles**
   ```python
   # config/settings.py
   DEMO_10_DOMAINS_CONFIG = {
       "governance_cycles": 1,  # Was 3
   }
   ```

3. **Use Haiku for Sydyn (Cost Optimization)**
   - Sydyn already uses Haiku for classification, normalization
   - Sonnet used only for Judge evaluation

---

## Development Workflow

### Typical Iteration Loop

```bash
# 1. Make code changes (e.g., fix researcher prompt)
nano governance/states.py

# 2. Run engine with fresh data
python3 __main__.py --demo-10-domains --force-clean

# 3. Check output
cat output/logs/cycle_1.md
sqlite3 output/atlantis.db "SELECT COUNT(*) FROM archive_entries;"

# 4. Generate frontend data
python3 generate_site_data.py

# 5. Test frontend
npm run dev
# Visit http://localhost:3000

# 6. Commit changes
git add .
git commit -m "fix: researcher prompt max_tokens"
git push
```

### Testing Sydyn Changes

```bash
# 1. Make changes to Sydyn
nano sydyn/engine.py

# 2. Restart API server
uvicorn sydyn.api:app --reload --port 8000

# 3. Test with curl
curl -N -X POST http://localhost:8000/api/query \
  -H "Content-Type: application/json" \
  -d '{"query":"test query"}'

# 4. Check database
sqlite3 sydyn_api.db "SELECT * FROM queries ORDER BY created_at DESC LIMIT 1;"

# 5. Commit changes
git add sydyn/
git commit -m "feat: improve Sydyn evidence scoring"
git push
```

---

## Logs and Debugging

### Important Log Files
- `output/logs/cycle_N.md` - Full exchange records per cycle
- `output/logs/api_errors.log` - LLM API failures
- `output/cost_summary.json` - Cost tracking breakdown
- `output/domain_health.json` - DMI metrics evolution

### Enable Verbose Logging
```bash
python3 __main__.py --demo-10-domains --verbose
```

**Shows:**
- LLM prompt/response pairs
- Validation failures with reasons
- Token budget changes
- Domain health calculations

### Database Queries (Debugging)
```bash
# Atlantis database
sqlite3 output/atlantis.db

# Check claim counts by status
SELECT status, COUNT(*) FROM archive_entries GROUP BY status;

# Find destroyed claims with reasons
SELECT display_id, outcome_reasoning FROM archive_entries WHERE status='destroyed' LIMIT 5;

# Sydyn database
sqlite3 sydyn_api.db

# Check recent queries
SELECT query_text, mode, created_at FROM queries ORDER BY created_at DESC LIMIT 10;

# Check KB cache hits
SELECT query_text, validation_count FROM kb ORDER BY last_validated DESC LIMIT 10;
```

---

## Next Steps

After successful run:
1. Explore **[Knowledge Tiers](Knowledge-Tiers.md)** - Understand State progression
2. Read **[Token Economy](Token-Economy.md)** - Learn budget mechanics
3. Check **[Model Routing](Model-Routing.md)** - Optimize API costs
4. Review **[Roadmap](Roadmap.md)** - See what's coming in v2.3

For questions or issues: https://github.com/teddygcodes/atlantis/issues
