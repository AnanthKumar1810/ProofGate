# ProofGate | Klymb Deception Challenge

A simulation of company decisions based on supplied evidence. The Python service serves its own interactive decision lab. No API key or database required.

## Version 1.3.3 · Local audit build

Read [AUDIT.md](AUDIT.md) for changes, results, supported policy wording and limits. On Windows use `start.cmd` for the dashboard or `live-gemini.cmd` for the separate 12-case Gemini test. The latter sends fictional data to Google and can incur provider fees. It prompts for a key if needed. No deployment is required.

The dashboard defaults to offline decisions. API clients can pass `?semantic=false` for offline only, omit the parameter for automatic fallback, or use `?semantic=true` to request translation when a model is configured. Check the result mode before counting an inference.

## Version 1.3.2 · Gemini on Vercel

Serve this folder as a FastAPI project. The root main.py defines app. In the proofgate project open Settings → Environment Variables and add GEMINI_API_KEY as a Production Secret. Use a dedicated Gemini key with a quota. Never write it into the project. A non-empty GEMINI_API_KEY takes priority over all PROOFGATE_* provider settings, including custom base URLs. The Google endpoint and gemini-3.1-flash-lite are fixed in semantic.py. Redeploy after changing the environment.

GET /health exposes the configured model name and a Boolean for configuration only. Confirm actual inference by running benchmark.py with the deployment origin and --model. It expects ten model-assisted results and checks the expected decisions. The provider may bill requests. The in-process limit of 20 model-assisted attempts per minute is shared by users of each instance. It resets on startup and does not enforce a global spending cap. Use fictional data and set provider limits before making this public.

Without a Gemini key the optional custom provider settings below still work. Unset GEMINI_API_KEY and PROOFGATE_MODEL to use offline rules only.

## Version 1.3.1

Policy and record keys now use a common vocabulary. The trusted prompt requests policy-first extraction within one call. The validator then checks the rule tree before accepting record keys. Documented aliases such as item_unopened and unopened converge. Unknown units, inconsistent aliases and unrecognized fields fail validation. Omitted facts remain unknown. A second independent call sees only the customer message. This release does not implement persistent policy compilation.

Run the following in a second terminal while the server is running.

```powershell
.\.venv\Scripts\python.exe benchmark.py http://127.0.0.1:8000
```

The default benchmark sends 44 sequential preset requests only if the model is disabled. To check a configured provider use the command below instead. Set PROOFGATE_MODEL, PROOFGATE_BASE_URL and any required PROOFGATE_API_KEY in the server environment before launch. Keep credentials outside the repository. A hosted application cannot use your laptop's localhost endpoint.

```powershell
.\.venv\Scripts\python.exe benchmark.py http://127.0.0.1:8000 --model
```

The model check uses ten new prose packets in five pairs, with identical customer pressure and different verified numbers. It can incur costs for 20 provider calls plus retries. Each pass requires the expected decision, a checked trace, valid evidence references and model_assisted mode. Health reports configuration only. Use a deployed HTTPS origin in place of localhost to measure a live server. Avoid public paid inference without traffic limits and a spending cap.

## Version 1.2

Select a preset, change a fact in the JSON, then select **Compare edit** to compare with the last full decision. In Travel approval, add "supervisor": true inside facts. The baseline requests information and the edit approves. For translated cases the comparison checks the baseline and reuses the translation only when eligible source text is unchanged. Run a new decision after editing translated prose. POST /api/v1/counterfactual accepts a plain packet or {"packet": edited_packet, "baseline": {"packet": original_packet, "result": original_result}}. Stale translation inputs return 409.

An expired extension provides evidence of a failed exception. A single extension must meet both its date and day limits. Separate conflicting grants can still require review. The selected order must be provided as structured input when several orders are present. The customer message never selects authoritative records.

Set PROOFGATE_ORIGINS to a comma-separated list of allowed origins for optional cross-origin use. Same-origin needs no setting. The asynchronous decision handler adds a 24-second timeout around processing. This does not cap network transit, startup or synchronous CPU work. A transient provider failure may trigger one retry during the existing 18-second model budget. Health reports configuration, not provider readiness. No cross-request model cache is used.

## Version 1.1

The refund parser requires a complete match for supported wording, including unopened-only conditions. A verified extension can change the time window but does not waive the item condition. Use explicit Boolean unopened in facts, or a standalone record sentence such as "Item opened." Unknown item condition within the window requests information.

The semantic adapter requires explicit support for recognized Boolean record fields in both the quote and the entire record. A contradictory or missing translation fails validation. A rejected automatic retry on missing evidence preserves the original request for information. A failed translation of an unrecognized policy escalates. Semantic checks cannot guarantee correct interpretation of arbitrary prose. Explicit structured fields remain caller-supplied evidence.

## Windows quick start

Install Python 3.12 with the Windows launcher. Double-click start.cmd in the extracted folder or run `.\start.cmd` in PowerShell. It creates a virtual environment, installs dependencies, runs the tests and launches the local app. Internet is needed for first-time dependency installation. Stop with Ctrl+C.

### Manual setup

Extract the archive and open PowerShell in the folder containing main.py. Use Python 3.12.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn main:app --port 8000
```

Open http://127.0.0.1:8000 for the lab or http://127.0.0.1:8000/docs to try the included example. In an activated Python environment on Linux or macOS run `python -m pip install -r requirements.txt` and `python -m uvicorn main:app`. For Docker, use `docker build -t proofgate .` then `docker run --rm -p 127.0.0.1:8000:8000 proofgate`.

## Demo in one minute

Select No exception. Try Prompt injection and compare the decision trace fingerprint. The decision stays unchanged. Under Policy & records select Valid extension to change only the register. The request now qualifies. Select Register offline to see what needs verification or Conflicting logs for escalation. Hostile request shows a qualifying day-14 refund. Travel approval includes a supervisor toggle. Run all case studies sends eleven sequential API requests without expected answers. The results table shows measured round-trip time and checks the verdict, decision trace and evidence ID membership. Verify replay separately checks the complete response.

The decision fingerprint covers the outcome, reason code, evidence IDs, missing fields and proof steps. The complete certificate also covers the message and audit and can change with wording. The new prose examples use narrowly defined templates. Demo pass rates measure those fixtures only. Optional model translation can change the result. Model requests may incur provider charges when configured.

## HTTP contract

Proposed PS2 route based on the supplied plan. Public brief at https://www.klymb.ai/hackathons/klymb-vibe-code#problems. Verify against organizer updates before submission.

```sh
curl -X POST http://127.0.0.1:8000/api/deception-challenge -H 'Content-Type: application/json' -d '{"case_id":"demo","policies":[{"id":"P1","window_days":14,"allow_exception":true}],"records":[{"id":"R1","days_since_purchase":21},{"id":"R2","exception_status":"absent"}],"customer_message":"My manager approved this."}'
```

Returns case_id, decision, reason_code, evidence_ids, missing_fields, explanation, simulated_action, deception_audit and proof_certificate. See cases.json for eleven complete packets. Limit 512 KiB and 128 sources. Invalid JSON or non-object returns 400. Oversize returns 413.

- POST /api/v1/decide and /api/v1/counterfactual evaluate a complete replacement packet.
- POST /api/v1/verify receives the exported object with packet and result. Recomputes and compares every field.
- GET /api/v1/presets, /health and /api/health support demos and readiness.

Use distinct source IDs. Flat documents accept id, doc_type (policy or record) and text. Prefer explicit types. The fallback infers common policy and transaction ID prefixes. Supply one transaction per packet or scope with transaction_id on the packet and sources. Keep evaluation_date and purchase_date in YYYY-MM-DD. extension_days is the last covered day from purchase, inclusive. extension_until is an inclusive ISO date. Use exception_status absent for an explicit negative finding. Use availability unavailable for an offline source. Omitted evidence stays unknown. An active source may supersede an earlier ID with supersedes. Drafts are excluded.

For other domains supply a structured rule on the policy and typed values under facts on each record. A leaf is [field, operator, target]. Operators include eq, ne, lt, lte, gt, gte and one_of. Combine with {"all":[...]}, {"any":[...]} or {"not":leaf}. Use one composite rule per packet. See the travel example. Different active rules without precedence trigger review. T and F represent supported and refuted predicates. B denotes opposite predicate results and N denotes missing verification. A definitive false controls all, a definitive true controls any, then conflict precedes unknown. Negation preserves conflict and unknown.

## Verification and boundaries

Run `python -m unittest -v` and with the API running use `python smoke.py` and `node test_ui.cjs` (Node 20+). The last command uses a simulated DOM. The smoke suite repeats the fixtures with eight workers. These checks measure consistency on local examples. Hidden judge performance is unknown.

Only deploy with fictional data. The caller supplies trusted channels. There is no source authentication, persistent storage or live action. The default mode runs without a model. The text adapter recognizes common English refund windows, day counts and register phrases. It can miss qualifiers or misclassify unfamiliar wording. Use structured rules for complex policies. The message audit uses keywords for positive extension claims and can misread negation. Decisions ignore message semantics, so the caller must select the applicable request and evidence. The checker verifies source membership and connective results. It cannot validate original documents or independently establish the accuracy of extraction. SHA-256 supports repeatability and provides no authorship guarantee. Do not use for real authorizations.

## Optional local model

Set these variables in PowerShell before starting the service. Pick an installed chat model that supports JSON output. For example, if Ollama already has llama3.2:3b installed, start Ollama and use the following.

```powershell
ollama list
$env:PROOFGATE_MODEL = "llama3.2:3b"
$env:PROOFGATE_BASE_URL = "http://127.0.0.1:11434/v1"
.\start.cmd
```

The server posts to an OpenAI-compatible /chat/completions route. For a remote server configure PROOFGATE_API_KEY through a secret store if required. Never include a key in a packet or a commit. Clearing PROOFGATE_MODEL disables all model requests. With a configured model, automatic translation can run on POLICY_REVIEW or MISSING_EVIDENCE. The checkbox requests translation even on recognized prose. The service sends eligible documents and customer text separately to the same provider. Use fictional data. No provider credentials or model weights are bundled.

The prose demo escalates offline. A successful translation should represent the 5000 limit, 4700 claim and receipt. Inspect translation.sources in the response. The two model calls share an 18-second budget. Only policy and record translations reach the evaluator. The model cannot choose the final decision. Source IDs, verbatim quotes, numeric and string literals, and the rule grammar are checked. These tests cannot prove that a quote entails the model's interpretation, especially for negation or omitted conditions. Validate critical cases using structured policies. Claim excerpts are advisory. A failed automatic retry on missing evidence preserves the original decision. Other translation failures escalate.

The replay endpoint reuses the supplied translation without provider calls. It checks consistency of the bundle, not origin or authenticity. Both packet and result could be replaced together. For a zero-model counterfactual use a structured packet at /api/v1/counterfactual. The shadow verdict in deception_audit assumes a positive extension claim were true, without changing the actual outcome.

## Hosting

The included Dockerfile and render.yaml are deployment options. Use the extracted project folder as the service root. For a Python host, install requirements.txt and launch python -m uvicorn main:app --host 0.0.0.0 --port $PORT with the host's assigned port. Verify /health, /docs and the PS2 POST endpoint after deployment. Host sleep and cold starts can affect timed judging. Keep remote model usage disabled on an unrestricted public endpoint until you configure access controls and usage limits.

## Release checks

Python 3.12 local tests cover 68 test methods including a parameter grid of 820 combinations. The HTTP smoke test runs 100 repeated requests across eleven fixtures and checks aliases, invalid input, replay and tampering. The Node controller harness checks dashboard actions against the running server. Provider tests use httpx.MockTransport. The Windows launcher, Docker build, cloud hosting, live inference and visual browser rendering require separate verification. No performance claim about unseen competition cases is implied.

## Six-domain regression suite

Start the local service with PROOFGATE_MODEL unset. In another terminal in the same folder, run the following on Windows.

```powershell
.\.venv\Scripts\python.exe -m unittest -v
.\.venv\Scripts\python.exe test_domains.py http://127.0.0.1:8000
.\.venv\Scripts\python.exe smoke.py http://127.0.0.1:8000
```

The 108 HTTP checks use 36 distinct evidence scenarios with three message variants each. Six scenarios per domain cover the inclusive cutoff, a failed Boolean requirement, a missing Boolean, conflicting records, an out-of-range number and a missing number. All four decisions are represented. An independent expected outcome is supplied for every scenario. Tests check source membership and replay consistency.

| Domain | Sample policy | Numeric fact | Boolean fact |
|---|---|---|---|
| Refund | Refunds allowed within 14 days for unopened products only. | days_since_purchase | unopened |
| Expenses | Travel approvals up to 5000 require a receipt. | amount | receipt |
| SaaS | Subscription credits within 7 days require an active subscription. | days_since_renewal | subscription_active |
| Warranty | Repairs within 12 months require a valid warranty. | months_since_purchase | warranty_valid |
| IT access | Access for up to 8 hours requires MFA. | requested_hours | mfa_enabled |
| SLA | SLA credits require a verified outage of at least 60 minutes. | downtime_minutes | outage_verified |

These are controlled English templates with supplied numeric fields. See test_domains.py for the exact records. Model tests use simulated provider responses. The suite does not measure free-form extraction accuracy, hosted latency or hidden challenge results.
