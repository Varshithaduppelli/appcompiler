# AppCompiler — Natural Language → Production App Schema

> A multi-stage AI pipeline that behaves like a compiler: natural language → structured config → validated → executable app schema.

**Live Demo:** [your-deployment-url-here]

---

## What It Does

Users input open-ended product descriptions like:

> _"Build a CRM with login, contacts, dashboard, role-based access, and premium plan with payments. Admins can see analytics."_

The system compiles this into a strict, complete, cross-validated configuration:

| Output | Contents |
|--------|----------|
| **UI Schema** | Pages, routes, components, layouts, navigation, roles |
| **API Schema** | Endpoints, methods, auth rules, request/response shapes |
| **DB Schema** | Tables, columns, types, indexes, foreign keys |
| **Auth Schema** | Roles, permissions, JWT config, protected routes |

---

## Architecture — 4-Stage Pipeline

```
User Prompt
    │
    ▼
┌─────────────────────────┐
│  Stage 1: Intent         │  Parse → app_type, features, roles, ambiguities
│  Extraction              │  Handles vague/conflicting inputs
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Stage 2: System         │  Entities, modules, auth strategy,
│  Architecture            │  key workflows, deployment hints
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Stage 3: Schema         │  Generates all 4 schemas in one pass
│  Generation              │  (UI + API + DB + Auth)
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Stage 4: Validate       │  8 cross-layer consistency checks
│  & Repair                │  Smart targeted repair (not brute retry)
└─────────────────────────┘
             │
             ▼
     Executable Schema JSON
```

**Why multi-stage?**  
A single prompt cannot guarantee cross-layer consistency. By separating intent → architecture → schema → validation, each stage has a focused contract. The validation stage can then do targeted repairs on specific layers without re-running the entire pipeline.

---

## Validation & Repair Engine

The core of the system. After schema generation, 8 checks run:

| Check | What It Detects |
|-------|----------------|
| All schema sections present | Missing ui/api/db/auth sections |
| DB covers all entities | Entities in architecture without DB tables |
| Auth roles match intent | Roles in requirements missing from auth schema |
| UI pages well-formed | Pages missing routes or names |
| API endpoints well-formed | Endpoints missing method or path |
| Payment schema present | Payment required but no payment tables/endpoints |
| Protected routes declared | Auth-required pages not in protected routes |
| Cross-layer field consistency | API resource paths vs DB table names |

**Repair strategy:** Issues are repaired surgically — only the failing part is re-generated or patched. Full pipeline retry is never triggered, keeping latency and cost low.

---

## Failure Handling

| Input Type | Behavior |
|------------|----------|
| Vague prompt ("make an app") | Lists ambiguities, applies reasonable defaults, shows assumptions |
| Conflicting requirements | Detects contradictions in intent stage, documents them, picks pragmatic path |
| Underspecified inputs | Infers missing details from app_type context |
| Malformed API response | JSON repair attempt before failing |

---

## Evaluation Dataset

### 10 Real Product Prompts

1. CRM with contacts, pipeline, role-based access, Stripe payments
2. SaaS task manager with workspaces, Kanban, team collab
3. E-learning platform with courses, quizzes, progress tracking
4. E-commerce store with inventory, orders, admin dashboard
5. Healthcare appointment booking with doctor/patient portals
6. Real estate listing platform with search, agents, inquiries
7. HR management system with employees, leave, payroll
8. Social media dashboard with analytics, scheduling, multi-account
9. Restaurant management with POS, menu, reservations, kitchen view
10. Project management tool with Gantt, time tracking, billing

### 10 Edge Cases

1. "make an app" — maximally vague
2. Conflicting: "free but also paid, offline but also real-time"
3. Single word: "crm"
4. No verbs: "users payments dashboard"
5. Extremely long (500+ words) with contradictions
6. Non-English input
7. Highly technical with jargon: "CQRS event-sourced microservice with saga pattern"
8. Consumer app with no obvious auth need
9. Internal tool with complex role hierarchy
10. MVP request: "simplest possible todo app"

### Tracked Metrics

- ✅ Success rate per prompt category
- 🔄 Retries / API calls per request  
- 🛠 Repairs applied per run
- ⚡ End-to-end latency (p50, p95)
- 🔍 Failure types (JSON parse, missing keys, schema mismatch)

---

## Cost vs Quality Tradeoffs

| Approach | Latency | Cost | Quality |
|----------|---------|------|---------|
| Single prompt | ~2s | Low | ❌ Inconsistent |
| 4-stage pipeline | ~8–12s | Medium | ✅ Consistent + validated |
| 4-stage + full retry on failure | ~15–25s | High | ✅ But expensive |
| **4-stage + targeted repair** *(this system)* | **~10–14s** | **Medium** | **✅ Best tradeoff** |

The targeted repair approach avoids re-running all 4 stages on failure. Only the specific failing layer is re-generated, saving ~60% of cost vs full retry while achieving the same consistency guarantees.

---

## Project Structure

```
appcompiler/
├── public/
│   └── index.html          # Complete single-file application
├── evaluation/
│   ├── test_prompts.json   # 10 real + 10 edge case prompts
│   └── results.json        # Benchmark results
├── src/
│   └── pipeline.md         # Pipeline design documentation
└── README.md
```

---

## Running Locally

1. Clone the repo
2. Open `public/index.html` in a browser
3. The app calls the Anthropic API directly from the browser

> **Note:** The API key is handled server-side in the deployed version. For local use, you can add your own Anthropic API key.

---

## Deployment

The app is a single HTML file — deployable anywhere:

```bash
# Netlify Drop
drag public/index.html to netlify.com/drop

# GitHub Pages
# Push to repo → Settings → Pages → Deploy from /public

# Vercel
vercel --prod
```

---

## Tech Stack

- **Frontend:** Vanilla HTML/CSS/JS (zero dependencies, zero build step)
- **AI:** Anthropic Claude Sonnet via `/v1/messages` API
- **Pipeline:** 4-stage sequential with targeted repair
- **Deployment:** Static file — works on any CDN

---

## Submission

- **GitHub:** [this repo]
- **Live URL:** [deployment link]
- **Loom Video:** [5–10 min walkthrough]

Built for the Base44 AI Engineer Internship Demo Task.
