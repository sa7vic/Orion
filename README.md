# Orion — AI Defense Lab for Payment Security

*Mastercard Innovation Challenge @ GFF 2026*

A closed-loop red-team/blue-team system: **Identify** emerging GenAI payment
fraud patterns → **Generate** realistic synthetic attacks at scale →
**Defend** with a mixture of specialist detectors + a generalist safety net
that feeds discoveries back into Identify. Fully working, runs on free-tier
infrastructure, one API dependency (Groq).

---

## 1. Architecture recap

```
Identify (research agent + real web search)  →  Taxonomy Store (shared schema)
        ↑                              ↓
        |                    Generate (tabular + LLM-scripted content)
        |                              ↓
        |                    Defend: Router → [4 deep specialists,
        |                                       3 auto-trained specialists,
        |                                       1 generalist]
        |                              ↓
        |                    Policy engine (ALLOW/MONITOR/STEP_UP/BLOCK)
        |                              ↓
        └──── feedback_loop.py ← unclaimed anomalous cases (web-search-grounded)

                    Adversarial evolution (separate, on-demand):
                    generate → detect (round 1) → mutate to evade →
                    detect (round 2) → report whether it evaded
```

- **Identify**: `app/identify/research_agent.py` + `web_research.py` — real
  DuckDuckGo search (free, open-source `ddgs` package, no API key), run
  on-demand (button in the UI) or automatically when the closed loop is
  about to name a new pattern. **Not** a background scraper — see
  `web_research.py`'s docstring for exactly when this runs and why.
- **Generate**: `app/generate/` — `tabular_generator.py` (structured
  session/transaction data, profiles now grounded in real published
  statistics where they exist — see `RESEARCH.md`), `llm_attacker.py`
  (Groq-scripted transcripts/documents), `fidelity.py` (discriminator +
  KS-test scoring), `case_builder.py` (server-side case construction,
  used by the adversarial evolution endpoint).
- **Defend**: `app/defend/` — `router.py` (TF-IDF + channel-match routing,
  no LLM in the hot path), `pipeline.py` (the single shared detection
  flow used by both `/api/detect` and adversarial evolution), 4 deep
  specialists + auto-tier in `specialists/` and `auto_specialist.py`,
  `generalist.py` (IsolationForest fallback + novelty sensor),
  `policy.py` (risk score → ALLOW/MONITOR/STEP_UP/BLOCK), `adversarial.py`
  (red team vs blue team evolution loop), `feedback_loop.py` (the
  closed-loop promotion mechanism, now web-search-grounded).

### The 4 deep specialists (picked for real-world fraud volume)
1. **Voice-clone vishing** — Groq semantic scoring of call transcripts + rule-based call metadata
2. **Fake app / QR substitution** — deterministic registry verification (no ML needed)
3. **Account takeover** — GradientBoostingClassifier on session/behavioral features
4. **Synthetic identity / deepfake KYC** — Groq field-consistency check + image-artifact heuristic

### The 3 auto-trained specialists (and every future-discovered entry)
LLM-adaptive chat scams, agentic-AI prompt-injection abuse, AI-generated
B2B invoice fraud. These are **not placeholders** — each gets a real
`LogisticRegression` classifier, trained the moment its taxonomy entry
exists, on synthetic data generated from an LLM-inferred feature profile
(`app/generate/profile_inference.py`). Every one reports real precision/
recall/F1/AUC via `/api/metrics`.

**The two tiers differ in depth of engineering, not in whether they
work.** Deep specialists have hand-built logic tuned to their specific
attack type (a Groq semantic prompt, a deterministic registry check, a
model trained on curated feature distributions). Auto specialists get a
generic-but-real pipeline: infer a plausible feature profile from the
taxonomy description, generate synthetic legit-vs-attack data, train a
classifier, cache it. **This is also exactly what happens when the closed
loop discovers a brand-new pattern at runtime** — promotion isn't just
"give it a name," it trains a working detector on the spot
(`feedback_loop.py::_promote`). Nothing in this system is a dead end.

---

## 2. Tech stack (all free tier)

| Layer | Tool | Notes |
|---|---|---|
| LLM | **Groq API** — `openai/gpt-oss-20b` (fast) / `openai/gpt-oss-120b` (smart) | See §5 on model deprecation |
| Router | scikit-learn `TfidfVectorizer` + cosine similarity | No LLM call — latency-critical path |
| Account-takeover model | scikit-learn `GradientBoostingClassifier` | See §4 for why this replaced the original GNN plan |
| Generalist | scikit-learn `IsolationForest` | Trained on synthetic data at startup, cached to disk |
| Synthetic data | Custom numpy/scipy Gaussian-copula generator | See §4 for why this replaced SDV/CTGAN |
| Fidelity scoring | scikit-learn discriminator + `scipy.stats.ks_2samp` | |
| Backend | FastAPI + Uvicorn | |
| Frontend | React 19 + Vite + Tailwind + Recharts + lucide-react | |
| Hosting (backend) | Render free tier / Hugging Face Spaces (Docker) | |
| Hosting (frontend) | Vercel free tier | |

No paid API anywhere. No GPU required anywhere.

---

## 3. Running it locally

### Backend
```bash
cd backend
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # add your GROQ_API_KEY (optional, see below)
uvicorn app.main:app --reload --port 8000
```
Visit `http://localhost:8000/docs` for interactive API docs.

**No Groq key? The app still runs.** Every Groq call has a deterministic
offline fallback, so the whole pipeline — routing, specialists, generalist,
the closed loop — works end-to-end without any API key. Useful for local
dev, CI, or judges running it without setting up a key. Semantic scoring
quality is naturally better with a real key.

### Frontend
```bash
cd frontend
npm install
cp .env.example .env            # points at http://localhost:8000 by default
npm run dev
```
Visit `http://localhost:5173`.

### Try the closed loop live
1. Open the **Simulate** tab, generate a couple of attacks.
2. Open **Agent Roster** — 4 deep specialists, 3 auto-trained specialists, all reporting real metrics.
3. Back in **Simulate**, click **Trigger pattern discovery** — this
   fast-forwards the organic feedback-loop process (which normally needs
   several real generalist-only catches to accumulate) so you can demo it
   in seconds. Watch a new specialist appear in the roster **with real
   precision/recall/F1/AUC already attached** — it trains on the spot,
   it isn't just a label.

---
