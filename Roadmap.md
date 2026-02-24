# Roadmap

## Version History and Future Plans

---

## v3.0 (Current - February 2026)

### What Shipped

#### Sydyn: Adversarial Search Engine
- ✅ **FastAPI Server** - Production-ready REST API with SSE streaming
  - POST `/api/query` endpoint with real-time pipeline status updates
  - Server-Sent Events stream shows each agent execution step
  - CORS configured for atlantiskb.com and localhost
  - Health check endpoint with API key validation
  - Automatic startup verification (Anthropic + Tavily keys)

- ✅ **Knowledge Base Caching** - Intelligent result caching with full metadata
  - 90-day revalidation period for cached answers
  - Cached results include: confidence_band, sources, violations, audit_trail
  - Cache metadata: `cached: true`, `cache_age_days`, `validation_count`
  - Instant retrieval (no LLM calls) for cache hits
  - Full result reconstruction from database (sources, claims counts, mode)

- ✅ **Real-Time SSE Streaming** - Live pipeline progress updates
  - Status callbacks from engine to API layer
  - Thread-safe queue-based communication
  - Emits status at key points: classification, evidence building, researcher, adversary, critic, judge
  - Different messages for cached vs. non-cached results

- ✅ **Three Query Modes** - Automatic classification with override option
  - **Fast**: Researcher + Adversary + Judge (~$0.05/query)
  - **Strict**: + Critic for controversial topics (~$0.10/query)
  - **Liability**: Stricter thresholds for legal/medical/financial (~$0.12/query)

- ✅ **Constitutional Governance** - All answers validated against Atlantis rules
  - Evidence quality checks (source credibility, citation grades)
  - Adversarial pressure (attacks must survive counter-arguments)
  - Judge evaluation (PASS/WARN/FAIL verdicts with violations)
  - Confidence scoring (citation quality, attacks survived, source diversity)

#### Infrastructure Improvements
- ✅ **SQLite Threading Fix** - Added `check_same_thread=False` for FastAPI async compatibility
- ✅ **WAL Mode** - Write-Ahead Logging for better concurrency
- ✅ **Enhanced Metadata** - Full audit trail in API responses (mode, claims, attacks, verdict, reasoning)

### Known Issues
- ⚠️ Evidence fetching can fail for sites with SSL issues (mitigated with fallback)
- ⚠️ No rate limiting on API endpoints (consider adding for production)
- ⚠️ KB cache doesn't auto-revalidate (requires manual query after 90 days)

---

## v2.2 (February 2026)

### What Shipped

#### Core Engine
- ✅ **10 Research Domains** - Expanded from 3 to 10 domains via `--demo-10-domains` mode
  - Mathematics, Physics, Biology, Finance, Technology, Medicine, Geography, History, Economics, Philosophy
  - 20 rival States (Alpha/Beta pairs per domain)
  - Guaranteed epistemological diversity: STEM + social sciences + humanities

- ✅ **Validation Persistence** - Archive entries now preserve full validation results
  - `validation_json` column in database
  - Exports to frontend: `{all_passed, flags, warnings, info}`
  - Enables post-hoc analysis of objective validator performance

- ✅ **Dynamic Domain Pairs** - Frontend no longer hardcoded
  - `generate_site_data.py` extracts domain pairs from actual State names
  - TypeScript export: `DOMAIN_PAIRS: DomainPair[]`
  - States page shows all 20 States dynamically

- ✅ **Hypothesis Format Compatibility** - Dual-format support (backward compatible)
  - Old format: `POSITION`, `STEP N`, `CONCLUSION`
  - New format: `HYPOTHESIS`, `OPERATIONAL DEF`, `PREDICTION`, `CONCLUSION`
  - Validation, normalization, and display layers handle both

#### Researcher Agent Fixes
- ✅ **Increased Max Tokens** - 1200 → 2500 tokens for researcher claims
  - Prevents truncation of complex Discovery hypotheses
  - Allows 5+ step reasoning chains for high-tier States

- ✅ **Format Requirements** - Explicit prompting for Extension/Foundation claims
  - `DEPENDS ON: #[prior claim ID]` enforced
  - `SCOPE BOUNDARY: [what this doesn't cover]` required for Foundation
  - Reduces rejection rate for structural validation failures

- ✅ **Section Reordering** - Logical prompt structure
  - Archive context → Meta-learning → Lab hypothesis → Format requirements
  - Improved claim quality from better context flow

#### Frontend Improvements
- ✅ **Complete UI Rebrand** - "Claims" → "Hypotheses" across all components
  - Archive, Debates, Graveyard, State Profile pages
  - Scientific terminology consistency

- ✅ **Navigation Fixes** - Route mapping corrected
  - Knowledge Base → `/archive`
  - Peer Review → `/debates`
  - Refuted → `/graveyard`

- ✅ **Null Safety** - State profile no longer crashes on empty arrays
  - Guard clauses for `stateHypotheses.length === 0`
  - Graceful fallback messages

- ✅ **Archive Filters** - Now shows "SURVIVED" claims (was broken)
  - Filter includes: `SURVIVED`, `REVISE`, `PARTIAL`
  - Stats page reflects actual survival counts

#### Infrastructure
- ✅ **Critical Bug Fixes** - 8 high-priority issues resolved
  - API_CONFIG keys (model, max_tokens, temperature) added
  - Cost tracking model IDs corrected
  - Ruling type mapping fixed (REJECT_SCOPE → destroyed)
  - Retracted outcome handling added

- ✅ **Documentation** - 10 comprehensive wiki pages
  - Home, Architecture Overview, How Claims Work
  - Objective Validators, Token Economy, Knowledge Tiers
  - Model Routing, Research Domains, Running Atlantis, Roadmap

### Known Issues
- ⚠️ Knowledge graph performance degrades with >100 nodes (O(n²) force calculations)
- ⚠️ No log rotation for `api_errors.log` (can grow to gigabytes)
- ⚠️ Federal Lab rotation cooldown can skip cycles if only one domain eligible

---

## v3.1 (Next - March 2026)

### Planned Features

#### Anchor Teeth - Make Validators Enforceable
**Status:** Proposed

**Problem:** Domain anchors currently "inform" the judge but don't enforce hard constraints. A claim flagged for `speed > c` can still survive if the rebuttal is persuasive, even if the physics violation remains.

**Solution:** Add "fatal flag" category that auto-destroys claims without judge review.

**Implementation:**
```python
# governance/anchors.py
class AnchorResult:
    fatal_flags: List[str]   # Auto-reject (e.g., "claimed speed 5×10⁹ m/s exceeds c")
    soft_flags: List[str]    # Judge evaluates (e.g., "missing citation to main-tier claim")
    warnings: List[str]      # Info only (e.g., "cites quarantine-tier claim")

# governance/states.py
if validation_result.get("fatal_flags"):
    # Skip judge, auto-destroy
    return {
        "outcome": "destroyed",
        "reasoning": f"Fatal validation failure: {validation_result['fatal_flags'][0]}",
        "scores": {"drama": 1, "novelty": 1, "depth": 1}
    }
```

**Benefits:**
- Reduces API costs (skip judge LLM call for obvious violations)
- Enforces computational correctness (math errors can't survive via rhetoric)
- Clearer distinction: anchors verify facts, judges evaluate reasoning

**Risk:** Over-aggressive fatal flags could reject valid edge cases. Requires careful anchor design and escape hatch for "but this is a special case because..." explanations.

---

#### Sydyn Evidence Fetching Improvements
**Status:** Planned

**Current Issues:**
- SSL certificate failures block source fetching
- 3s timeout too short for slow sites
- No verbose error logging

**Planned Fixes:**
- Increase timeout to 5s
- Add requests library fallback for aiohttp failures
- Verbose error logging (✓/✗ for each source)
- Retry logic if <3 sources fetched

---

## v4.0 (Future - 2026 Q3)

### The Beast - Commercial Application Integration

**Vision:** Atlantis's adversarial validation system applied to real-world commercial estimation problems, starting with electrical lighting design.

**Use Case: Lighting Takeoffs**

Current process:
1. Estimator receives architectural plans (PDF)
2. Manually counts fixtures, calculates labor hours
3. Submits bid ($50K-$500K projects)
4. 20-30% error rate (missed fixtures, wrong labor multipliers)

**Atlantis Integration:**
```
PDF Plans
    ↓
[Researcher Agent A]: Extract fixture counts using vision model
    ↓
[Researcher Agent B]: Calculate labor hours using NEC code + local rates
    ↓
[Critic Agent]: Challenge both (missed rooms? wrong fixture types?)
    ↓
[Judge Agent]: Validate final takeoff
    ↓
Confidence Score: 95% ± $2,500
```

**Why Adversarial Helps:**
- **Researcher A** (optimistic): "This is a 2-gang box, 0.5 labor hours"
- **Critic** (skeptical): "Plans show GFCI required, that's 0.8 labor hours + $45 device cost"
- **Judge**: "Critic correct. NEC 210.8 requires GFCI in wet locations. Adjust estimate."

**Revenue Model:**
- SaaS: $500/month per estimator seat
- Pay-per-takeoff: $50-$200 per project (based on size)
- API: $0.10 per fixture analyzed

**Target Market:**
- Electrical contractors (10K+ companies in US)
- MEP engineering firms
- General contractors (subcontractor validation)

---

## Experimental Features (Research)

### Multi-Model Judging (Ensemble Validation)
**Idea:** Instead of single Sonnet judge, use 3 independent models:
- Claude Sonnet 4.5
- GPT-4o
- Gemini 1.5 Pro

Majority vote determines outcome. Reduces single-model bias.

**Cost:** 3x judge calls (~$0.90/cycle vs $0.30)
**Benefit:** More robust rulings, less vulnerable to model-specific quirks

---

### Human-in-the-Loop Validation
**Idea:** High-stakes appeals (drama ≥ 9) require human expert review before finalization.

**UI:** Web dashboard showing:
- Original claim, challenge, rebuttal
- Judge's proposed ruling
- Validation flags, anchor warnings
- "Approve" or "Override" buttons

**Use Case:** Before destroying a claim with 10+ dependents, human expert verifies the chain collapse is justified.

**Challenge:** Sourcing domain experts, compensating them, maintaining speed

---

## Community Requests

### Feature Voting (Top 5)
1. **Export to Obsidian** - Archive entries as linked markdown notes
2. **Mobile App** - iOS/Android for reading debates on-the-go
3. **RSS Feed** - Subscribe to high-drama governance events
4. **LaTeX Support** - Render math equations in claims
5. **Collaborative Mode** - Multiple humans can submit claims as States

Vote at: https://github.com/teddygcodes/atlantis/discussions

---

## Version Numbering

- **v2.x** - Adversarial governance engine (10 domains, knowledge tiers)
- **v3.x** - Sydyn API + real-time search (current)
- **v4.x** - Commercial applications (The Beast + industry integrations)
- **v5.x** - Full autonomy (self-improving Constitution, RL-trained agents)

**Semantic Versioning:**
- Major (2 → 3): Breaking changes, new architecture
- Minor (3.0 → 3.1): New features, backward compatible
- Patch (3.0.0 → 3.0.1): Bug fixes only

---

## Contributing

See [CONTRIBUTING.md](../CONTRIBUTING.md) for:
- How to propose features
- Pull request guidelines
- Roadmap prioritization process

**Roadmap Updates:** Reviewed quarterly based on user feedback and technical feasibility.
