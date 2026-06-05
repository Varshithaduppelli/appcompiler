# Pipeline Design — AppCompiler

## Why Multi-Stage?

A single prompt approach fails because:

1. **Context overload**: One prompt must generate UI + API + DB + Auth simultaneously → hallucinations increase
2. **No consistency guarantee**: A single LLM call cannot cross-validate fields across layers
3. **No repair target**: If output is wrong, you must retry everything

The multi-stage approach treats the LLM like a compiler with distinct passes:
- Each stage has a narrow, focused contract
- Each stage's output is the next stage's input (grounded context)
- The validation stage knows exactly *which layer* failed and can repair surgically

---

## Stage Contracts

### Stage 1: Intent Extraction
**Input:** Raw natural language  
**Output:** Structured requirements object  
**Key fields:** app_type, user_roles, core_features, auth_required, payment_required, ambiguities, assumptions  
**Failure mode:** Vague/conflicting input → documents ambiguities, applies defaults

### Stage 2: System Architecture
**Input:** Intent JSON  
**Output:** Architecture blueprint  
**Key fields:** entities, modules, auth_strategy, key_workflows  
**Failure mode:** Missing entities → inferred from intent features

### Stage 3: Schema Generation
**Input:** Intent + Architecture  
**Output:** 4 schema layers (UI, API, DB, Auth)  
**Key fields:** All schema layers with complete type information  
**Failure mode:** JSON malform → targeted re-generation of schema layer only

### Stage 4: Validation & Repair
**Input:** All previous stages  
**Output:** Validated + repaired schema + validation report  
**8 checks run:** See README for full list  
**Repair strategy:** Surgical patch of failing layer only

---

## JSON Schema Contracts

### Intent Schema
```json
{
  "app_type": "string",
  "app_name": "string",
  "core_features": ["string"],
  "user_roles": ["string"],
  "auth_required": "boolean",
  "payment_required": "boolean",
  "realtime_required": "boolean",
  "ambiguities": ["string"],
  "assumptions": ["string"],
  "complexity": "low|medium|high",
  "tech_stack_hints": ["string"]
}
```

### Architecture Schema
```json
{
  "entities": [{ "name": "string", "fields": ["string"], "relations": ["string"] }],
  "modules": ["string"],
  "auth_strategy": "string",
  "payment_gateway": "string|null",
  "api_style": "REST",
  "key_workflows": ["string"]
}
```

### Full App Schema (Stage 3 output)
- ui_schema: pages, navigation, theme
- api_schema: base_url, endpoints[]
- db_schema: dialect, tables[]
- auth_schema: strategy, roles[], jwt_config, protected_routes[]

---

## Repair Decision Tree

```
Schema received
    │
    ▼
JSON valid? ──No──► Re-generate same stage (1 retry max)
    │
   Yes
    │
    ▼
All 4 sections? ──No──► Inject empty defaults for missing sections
    │
   Yes
    │
    ▼
DB covers entities? ──No──► Scaffold missing tables
    │
    ▼
Auth roles match intent? ──No──► Append missing roles
    │
    ▼
Pages have routes? ──No──► Generate default routes
    │
    ▼
Payment schema present (if needed)? ──No──► Add payment table + endpoints
    │
    ▼
✓ Schema validated and repaired
```

---

## Determinism Strategy

To ensure same input → consistent output:

1. **Structured prompts**: Each stage prompt specifies exact JSON schema with field names and types
2. **Grounded context**: Each stage receives all previous stage outputs (no hallucination of prior work)
3. **Repair instead of retry**: Validation patches specific issues rather than re-running the pipeline
4. **Constraint enforcement**: System prompts instruct the model to never refuse and always produce valid JSON

---

## Cost Analysis

| Component | Avg tokens | Approx cost |
|-----------|-----------|-------------|
| Stage 1 (intent) | ~800 in, ~300 out | $0.0008 |
| Stage 2 (arch) | ~1200 in, ~500 out | $0.0013 |
| Stage 3 (schema) | ~2000 in, ~1000 out | $0.0024 |
| Stage 4 (validation) | 0 (local logic) | $0 |
| Avg repair (if needed) | ~1500 in, ~800 out | $0.0017 |
| **Total (no repair)** | | **~$0.0045** |
| **Total (with 1 repair)** | | **~$0.0062** |

vs. full retry on failure: ~$0.012 per run (2x cost)

**Targeted repair saves ~50% cost vs full retry.**
