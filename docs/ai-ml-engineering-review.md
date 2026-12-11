# AI and ML Engineering Project Review

**Target roles:** Graduate AI Engineering roles, calibrated against the user-supplied FDM Agentic Engineering and Build Capability programme and Compare the Market AI Engineering Graduate descriptions. The existing ML Engineering lens is retained as a secondary portfolio assessment.
**Review basis:** Repository evidence plus the two pasted job descriptions; live service behavior and the candidate's degree, interview, or AI-assistant usage are outside repository review.
**Review date:** 7 December 2026

## 1. Executive Summary

StudyBuddy is a Django study-planning app for authenticated users to manage sessions and notes, review progress, and generate simple insights from their own notes. Its insight feature is deterministic text processing: normalization, term-frequency keywords, extractive sentence selection, a rule-based content score, and an explanation. It does not train or serve a machine-learning model or call a generative AI service.

The strongest evidence is in sound product boundaries: insight generation is separated into a service and NLP helpers, results are stored and reused for unchanged notes, user ownership is enforced, and a substantial set of tests covers the behavior. The repository also includes deployment settings, a Docker path, CI configuration, and clear product and NLP contracts.

For the supplied AI Engineering roles, the project has credible software foundations but does not yet demonstrate LLM integration, retrieval-augmented generation, a defined AI feature specification, an evaluation harness with a golden set, prompt-injection tests, or model observability and cost controls. These are capability gaps in the portfolio, not defects in a V1 that intentionally avoids generative AI. The strongest next iteration is a spec-first, evaluation-first study coach: retrieve only relevant passages from the current user's notes, generate a small active-recall item with source evidence, validate it, and measure its behavior. A narrow server-side retrieval capability is enough; an autonomous agent is not justified for this read-only task.

The existing deterministic pipeline remains a useful baseline and fallback. It demonstrates explainable processing and ownership boundaries, while a new local-model path can demonstrate integration and evaluation without silently sending study notes to a hosted service. Production use should remain gated on data-flow, security, operational, and cost decisions.

The current README and NLP contract describe the V1 boundary accurately. The main presentation risk is implying that the existing feature already demonstrates generative AI or RAG; keep that distinction clear until the new workflow is implemented and evaluated.

The draft issue list separates V1 reliability work from a target-role portfolio iteration. Completing it would create stronger evidence for these job descriptions, not guarantee role readiness or employment.

## 2. Project Context and Review Scope

The README describes the workflow as signup/login, a personal dashboard, study sessions, notes, and deterministic insights (`README.md:13-45, 80-101`). The architecture uses Django apps, templates, PostgreSQL, selectors for owner-scoped queries, and services for business logic (`docs/architecture.md:9-12, 145-162`). The principal insight code is in `apps/insights/services.py` and `apps/insights/nlp/`; output is persisted as `StudyInsight` and keyed for reuse by session and source hash (`apps/insights/models.py:20-44`, `apps/insights/services.py:82-119`).

The review covered repository instructions and current documentation, Django settings, the insight/session/user implementation, relevant templates and tests, dependency/build configuration, CI, Docker Compose, and Render configuration. The repository contains 176 tracked files. Generated files, caches, dependency directories, and the archived implementation outline and day-by-day sprint scripts were not reviewed in depth. No secret values were copied into this report. No live Render or browser verification was performed.

The configured local workflow expects Docker and PostgreSQL (`docs/local-setup.md:5-16`). Docker was unavailable in this environment, and the host Python environment did not have Django, pytest, Ruff, Black, or isort installed. No packages were installed.

## 3. Current Strengths

- **Clear product and capability boundary.** The README explicitly says there is no LLM or external AI API, embeddings, uploaded-file analysis, or claim that the score is a probability (`README.md:80-101`). The NLP contract repeats the boundary and describes the actual algorithm (`docs/ai-nlp-contract.md:60-84`). Preserve this directness.
- **Useful separation of concerns.** `apps/insights/services.py:58-79` orchestrates analysis, while functions in `apps/insights/nlp/` handle text processing, keywords, summaries, confidence, and explanations. The view delegates to the service (`apps/insights/views.py:37-63`).
- **Deterministic and source-grounded output.** Keyword ranking has a stable tie-breaker (`apps/insights/nlp/keyword_extraction.py:12-35`), and summaries select source sentences and return them in source order (`apps/insights/nlp/summarisation.py:15-67`).
- **Ownership and persistence protections.** The generation service checks ownership; insight queries filter through `session__owner`; the database enforces uniqueness by session and source hash (`apps/insights/services.py:100-117`, `apps/insights/selectors.py:19-23`, `apps/insights/models.py:35-44`).
- **Behavioral test coverage exists.** Tests cover normalization, sentence splitting, keyword extraction, summaries, confidence, explanations, idempotency, ownership, and view behavior (`apps/insights/tests/test_nlp_text_processing.py`, `test_nlp_keyword_extraction.py`, `test_summarisation.py`, `test_confidence.py`, `test_explanations.py`, `test_insight_generation.py`, `test_insight_permissions.py`). These are good foundations for adding evaluation and boundary tests.
- **Deployment and engineering foundations.** The project separates local, test, and production settings (`config/settings/`), runs a CI quality gate (`.github/workflows/ci.yml:13-88`), uses a non-root Docker user (`Dockerfile:11-32`), and documents deployment and release verification.

## 4. Readiness Against the Target Roles

Statuses describe evidence present in the repository, not independently verified runtime behavior. “Demonstrated” means there is concrete implementation or test evidence; it does not mean checks passed during this review.

| Lens | Area | Status | Evidence |
|---|---|---|---|
| General engineering | Product architecture and boundaries | Demonstrated | Django app boundaries; service and selector layers; templates render prepared data (`docs/architecture.md:145-162`). |
| General engineering | Code quality and maintainability | Demonstrated | Small NLP functions, typed service result, formatting/lint configuration, and architecture boundary tests. |
| General engineering | Testing | Partially demonstrated | Broad unit and database-backed tests exist, but none could be executed in this environment. |
| General engineering | Security and access control | Partially demonstrated | Owner-scoped session and insight access plus production security settings; note-size limits and a user-facing data handling/retention statement were not found. |
| General engineering | Configuration and deployment | Partially demonstrated | Docker, Render Blueprint, health check, and CI are defined; a live deployment and CI run were not verified. |
| General engineering | Tutor dashboard scope | Partially demonstrated | Tutor and student roles exist, but dashboard selection distinguishes only admin from generic user; sessions are owner-linked and no tutor-to-student/group relation exists. |
| General engineering | Operational dashboard accuracy | Partially demonstrated | Platform metrics exist, but `health_status` is hard-coded to `OK` (`apps/dashboard/services.py:132-137`) rather than sourced from a defined health check. |
| General engineering | Dependency reproducibility | Partially demonstrated | Runtime and development dependencies use open version ranges in `requirements.txt` and `pyproject.toml`; CI and Docker install without a committed lock/constraints file. |
| AI Engineer | Product integration and inference path | Demonstrated | Authenticated owner-only request flows through a service and persists reusable results. |
| AI Engineer | Remote model/service integration | Not applicable | There is no remote model or paid AI service in the current product. |
| AI Engineer | Local inference latency and input bounds | Missing | Local text processing is synchronous and has no explicit input-size or latency contract. |
| AI Engineer | Output evaluation and monitoring | Missing | The NLP contract states there is no evaluation dataset (`docs/ai-nlp-contract.md:259-276`); no insight quality or latency monitoring is present. The `/health/` endpoint checks service/database reachability only. |
| AI Engineer | Explainability and safe-use communication | Partially demonstrated | Extractive summaries and rule explanations are present. The confidence score is explicitly qualified in docs and one dashboard card, but individual session detail shows a percentage without that nearby qualification (`templates/sessions/session_detail.html:91-106`). |
| Target role | Problem specification and acceptance criteria | Missing for a model feature | Current docs specify the deterministic V1, but there is no LLM/RAG feature spec with measurable success criteria, explicit non-goals, a human owner, and risk decisions. |
| Target role | LLM integration and prompt engineering | Missing | No LLM provider, prompt, structured generation contract, or model API integration is present. |
| Target role | Retrieval-augmented generation | Missing | Insights analyze the complete note text for one session with deterministic rules; there is no chunking, retrieval step, or retrieved context passed to a model. |
| Target role | Agent and tool design | Not applicable to V1; design judgment needed next | There is no agent runtime or model-callable tool. A read-only study coach can use one typed, least-privilege retrieval capability without an autonomous planning loop or write-capable tools. |
| Target role | Evaluation before build | Missing | There is no golden dataset or evaluation harness. Existing tests check implementation behavior, not task success or model quality. |
| Target role | AI security and governance | Partially demonstrated | Existing session ownership checks are a strong foundation; no model data-flow policy, prompt-injection testing, model-specific risk/owner record, or release gate exists. |
| Target role | Observability and AI FinOps | Missing | The app has no inference events, traces, token/latency measures, provider budget, or AI-specific cost controls because it makes no model calls. |
| Target role | AI-assisted engineering evidence | Not assessable from repository alone | CI, tests, Docker, and version control are present, but repository state cannot establish daily coding-agent use, human review decisions, or collaboration with a product owner. |
| ML Engineer | Data preprocessing and feature generation | Partially demonstrated | Deterministic normalization, token filtering, frequency extraction, and sentence scoring exist. Tokenization is ASCII-alphanumeric (`apps/insights/nlp/text_processing.py:8, 153-195`) and is not multilingual NLP. |
| ML Engineer | Training and model selection | Not applicable | The feature has no learned model or training process; the README states this boundary. |
| ML Engineer | Evaluation, baselines, and error analysis | Missing | Tests assert expected behavior and repeatability, but there is no annotated evaluation set or measured output-quality baseline. |
| ML Engineer | Model artifact packaging and deployment | Not applicable | No trained model artifact is produced or deployed. Persisted insights are application data, not model artifacts. |
| ML Engineer | Reproducible inference and versioning | Partially demonstrated | Hashing is deterministic, but it lowercases the source while summaries preserve source casing, and persisted-result reuse does not record which NLP implementation produced an output. |

## 5. Highest-Impact Improvements

### P1 — Specify and evaluate the AI study coach before building it

- **Evidence:** The supplied role descriptions emphasize testable specifications and evaluation criteria before implementation. StudyBuddy currently has no LLM, retrieval, prompt, or AI feature specification; its existing tests are implementation tests for deterministic behavior.
- **Impact:** A model call by itself would show API wiring, but not the product judgment, evaluation discipline, or accountability these roles ask candidates to demonstrate.
- **Change:** Specify one user task: “Quiz me on a topic using notes from this study session.” Define the user, expected output, measurable acceptance criteria, data scope, failure states, a named human owner, and non-goals. Use a golden synthetic set and evaluation rubric before selecting a model. Explicitly decide that this read-only learning task needs retrieval plus generation, not an autonomous agent, direct database access, or write-capable tools.
- **Verify:** Have the spec map each acceptance criterion to a deterministic test or evaluation measure. Include answerability, source support, retrieval quality, prompt-injection resilience, latency, and resource/cost limits. Get a human review of the criteria before implementation.
- **Effort:** Medium.

### P1 — Build a minimal, least-privilege RAG path

- **Evidence:** Current insight generation analyzes notes deterministically and does not retrieve passages for a model (`apps/insights/services.py:58-79`). Existing session ownership checks provide a strong authorization foundation (`apps/insights/services.py:100-103`).
- **Impact:** A bounded retrieval-augmented workflow demonstrates LLM integration, retrieval, prompt design, tool boundaries, and production-minded security while staying within the existing StudyBuddy product.
- **Change:** Start with bounded note chunks and a simple lexical retriever over the requesting user's selected session; pass only the top relevant passages to a local model to generate a question, answer, and source excerpts. Expose retrieval through one typed server-side capability that verifies ownership. Treat notes as untrusted content. Do not add a vector database, autonomous agent loop, or external actions unless evaluation demonstrates a need.
- **Verify:** Test retrieval relevance on the golden set, exact source support for output, cross-user/session isolation, prompt-injection cases, and model-unavailable behavior. Consider embeddings only if measured lexical-retrieval failures justify the added complexity.
- **Effort:** Large.

### P1 — Make inference measurable, observable, and safe to operate

- **Evidence:** The current product has no model inference path, so it has no model-specific latency, token, cost, trace, or safety evidence.
- **Impact:** Both descriptions expect evidence that AI behavior can be evaluated, monitored, governed, and defended, including cost-awareness and failure testing.
- **Change:** Add a repeatable evaluation harness and privacy-safe structured events for request ID, provider/model and prompt/retriever versions, retrieved passage IDs, latency, token usage when available, validation result, and failure category. Never log note text, full prompts, or generated private content. Keep model calls disabled in deployment until the data policy, provider terms, resource ceiling, and release owner are documented.
- **Verify:** Demonstrate a redacted trace for a successful and failed request; report measured latency and local resource use (or hosted token/cost usage if later approved). Run adversarial, timeout, malformed-response, and permission tests before enabling the feature.
- **Effort:** Medium.

### P1 — Establish an output-quality baseline

- **Evidence:** The NLP contract lists no evaluation dataset (`docs/ai-nlp-contract.md:259-276`). Existing tests validate deterministic rules and selected fixtures, not whether keywords or selected sentences are useful across representative study notes.
- **Impact:** This is the clearest gap for an ML Engineer review and limits claims about the feature’s usefulness. Passing unit tests proves the implementation follows its current rules, not that those rules produce good study summaries.
- **Change:** Add a small, version-controlled evaluation set made from synthetic or explicitly consented notes, with a short annotation guide and examples of empty, short, repetitive, list-form, punctuation-heavy, and non-English input. Record human judgments for keyword relevance and summary usefulness/faithfulness. Keep the set separate from implementation unit tests and do not describe heuristic scores as measured accuracy.
- **Verify:** Run the current pipeline over the fixed examples; report sample count, annotation method, simple quality summaries, and representative failure cases. Have a second reviewer inspect a subset before treating the numbers as a baseline. Suggested paths: `proposed: apps/insights/evaluation/examples.jsonl` and `proposed: docs/insight-evaluation.md`.
- **Effort:** Medium.

### P1 — Version persisted insight outputs

- **Evidence:** `generate_insight_for_session` reuses rows using only `session` and `source_hash` (`apps/insights/services.py:105-117`); the uniqueness constraint has the same two fields (`apps/insights/models.py:35-44`). No pipeline revision is stored.
- **Impact:** After changing keyword, sentence, or confidence rules, unchanged notes can continue returning results generated by the old code. This weakens reproducibility and makes comparisons between algorithm revisions unreliable.
- **Change:** Store a simple NLP pipeline version on each insight and include it in the reuse key/constraint, or otherwise define and implement a deliberate regeneration policy. Keep the version constant close to the pipeline entry point and document how it changes.
- **Verify:** Add a service test showing that repeated requests at one version reuse a row, while a version change creates or intentionally refreshes the result. Confirm migrations and historical rows have a safe default.
- **Effort:** Medium.

### P1 — Make the source fingerprint cover all output-affecting input

- **Evidence:** `source_text_hash()` lowercases and collapses whitespace before hashing (`apps/insights/nlp/text_processing.py:153-165, 325-335`), while `summarise_text()` returns the selected source sentences verbatim (`apps/insights/nlp/summarisation.py:61-67`). The service reuses an insight solely by session and that normalized hash (`apps/insights/services.py:105-117`).
- **Impact:** A case-only edit can produce a different displayed summary but the same source hash, so generation reuses a summary from the previous note text. The cache identity therefore does not currently cover every input detail that affects persisted output.
- **Change:** Either hash the exact source representation used to generate the persisted summary, or canonicalize the analysis input consistently before both hashing and summarization. Preserve deterministic behavior and document the chosen equivalence rule.
- **Verify:** Add a service regression test that changes only note capitalization and confirms generation either reuses byte-identical output or creates the updated summary with a distinct source identity.
- **Effort:** Small.

### P1 — Bound note analysis cost

- **Evidence:** Notes are an unbounded `TextField` (`apps/sessions/models.py:120-126`) and `StudyNoteForm.clean_content` strips whitespace without a maximum (`apps/sessions/forms.py:71-95`). In sentence splitting, `_ends_with_non_boundary_abbreviation` copies and scans the prefix at each candidate punctuation character (`apps/insights/nlp/text_processing.py:259-278`), which can become quadratic for long punctuation-heavy input.
- **Impact:** A sufficiently large note can make synchronous insight generation slow and tie up a web request. There is no upload or worker path to absorb that cost.
- **Change:** Define an explicit combined-input size contract, enforce it in the form/service boundary with a clear validation response, and replace prefix rescanning with a bounded suffix check or a linear scanner. Keep limits configurable only if deployment needs show that configuration is useful.
- **Verify:** Test accepted/rejected length boundaries and punctuation-heavy input; run a small local timing comparison over increasing input sizes to check that processing grows approximately linearly within the chosen cap. Suggested test path: `proposed: apps/insights/tests/test_nlp_input_limits.py`.
- **Effort:** Medium.

### P1 — Make the score meaning clear wherever it is shown

- **Evidence:** The score is a hand-weighted sum of token-count, uniqueness, keyword-count, and summary-presence rules (`apps/insights/nlp/confidence.py:8-52`). The insight dashboard calls it a “quality signal, not a factual accuracy score” (`templates/insights/insight_list.html:37-43`), but session detail labels it “Confidence” and displays a percentage without that qualification (`templates/sessions/session_detail.html:91-106`).
- **Impact:** A percentage labeled confidence can be mistaken for calibrated probability or factual correctness. The documentation correctly disclaims that interpretation, but the disclaimer should travel with the product output.
- **Change:** Use a label such as “Input sufficiency” or “Content coverage” with a short explanation that it measures the heuristic’s input conditions, not correctness. Apply the same wording in the session and insight dashboards; retain the existing formula only if the label matches its actual meaning.
- **Verify:** Update template tests to assert consistent labels and explanatory text in both views. Suggested test paths: existing `apps/insights/tests/test_insight_permissions.py` and `apps/insights/tests/test_insights_dashboard.py`.
- **Effort:** Small.

### P1 — Give tutors an explicitly scoped personal dashboard

- **Evidence:** `build_dashboard_context()` chooses only `admin` or `user`, and passes the signed-in user to the personal session-metrics service (`apps/dashboard/services.py:67-80`). The dashboard template has no tutor-specific variant (`templates/dashboard/index.html:8-9`). The current tests cover generic users and admins but not tutor dashboard behavior (`apps/dashboard/tests/test_dashboard_views.py:24-94`).
- **Impact:** Tutors currently receive the generic user surface. A tutor-specific presentation can improve role clarity, but student-wide measures would be unsupported by the current data model.
- **Change:** Add a tutor-specific dashboard variant that shows the tutor's own account activity, sessions, notes, and insights with role-appropriate labels/styling. Do not include student progress, at-risk lists, class activity, or managed courses in this change.
- **Verify:** Add a tutor-role view test proving own metrics render and unrelated users' sessions/insights remain absent. Confirm the tutor dashboard does not label personal metrics as student or class analytics.
- **Effort:** Medium.

### P1 — Confirm the live Render hostname before release checks

- **Evidence:** The same hostname is hard-coded in `README.md:29, 371-373`, `render.yaml:22-25`, `docs/deployment.md:13, 129-171`, `docs/final-verification.md:18, 198-207, 225`, `docs/demo-script.md:18, 124-125`, and the release runbook default (`docs/sprint-runbook/sprint-4/sprint-4-day-4.sh:15-16`). This review did not check the live service or Render dashboard.
- **Impact:** If Render assigned a different hostname, links and production `ALLOWED_HOSTS`/`CSRF_TRUSTED_ORIGINS` values could point to a stale service or reject requests. The repository alone cannot prove which hostname is live.
- **Change:** Check the current Render service hostname and its health response. If it differs, update the documented URLs, the Blueprint host/origin values, and the release-verifier default together.
- **Verify:** Confirm the hostname serves `/health/`, the expected home page, signup, and login routes, then search the repository for stale occurrences. Do not change the hostname based only on the example placeholder.
- **Effort:** Small.

### P1 — Verify the live release and record an actual receipt

- **Evidence:** `docs/final-verification.md:83-88` still shows `[number] passed` as the “Current passing receipt.” `make release-verify` delegates to `docs/sprint-runbook/sprint-4/sprint-4-day-4.sh`, which runs local Docker/database checks and live HTTP checks (`scripts/release-verify.sh:4-6`, `docs/sprint-runbook/sprint-4/sprint-4-day-4.sh:249-321, 373-417`). No live check was run in this review.
- **Impact:** Deployment files and instructions exist, but the repository does not provide current evidence that the configured live service and release work together.
- **Change:** After confirming the current Render hostname, set `LIVE_URL` to that hostname and run `make release-verify` from a ready local Docker setup. Record the actual command, date, commit, and result in the verification document; leave it marked unverified if the run fails or cannot be completed.
- **Verify:** Confirm the script exits successfully and its local and live receipts match the current commit and hostname. The script checks public routes and health but does not perform the authenticated user journey, which is a separate smoke-test item.
- **Effort:** Medium.

### P1 — Complete the authenticated live browser smoke test

- **Evidence:** `docs/final-verification.md:223-236` documents signup, session, note, insight, logout, and protected-page checks, but the release script only checks public pages, anonymous redirects, static assets, headers, health, and local logs (`docs/sprint-runbook/sprint-4/sprint-4-day-4.sh:385-449`). No browser smoke result was available in this review.
- **Impact:** HTTP availability checks do not prove that the signed-in product workflow works against the deployed database and runtime.
- **Change:** Run the documented journey using a dedicated reviewer-safe test account and record the actual result. Clean up test data if the deployed product supports it; otherwise document which test records remain.
- **Verify:** Confirm signup/login, dashboard, session and note creation, insight generation and display, logout, and anonymous protected-page redirects in a browser against the confirmed live URL.
- **Effort:** Small.

### P2 — Align digest validation with its stated contract

- **Evidence:** `StudyInsight.clean()` says `source_hash` must be a SHA-256 hex digest, but only checks that its length is 64 (`apps/insights/models.py:50-66`). The normal generation path uses `hashlib.sha256(...).hexdigest()` (`apps/insights/nlp/text_processing.py:325-335`), while the service test checks only the length (`apps/insights/tests/test_insight_generation.py:94-105`).
- **Impact:** Directly created or imported records can pass model validation with a 64-character non-hex value, weakening the persistence contract and confusing debugging.
- **Change:** Validate lowercase hexadecimal characters as well as length, or validate against a named digest-format helper. Add malformed-length and non-hex cases.
- **Verify:** Extend `apps/insights/tests/test_models.py` to reject malformed digests and accept an actual SHA-256 hex digest.
- **Effort:** Small.

### P2 — Make the admin health indicator reflect a real signal

- **Evidence:** `build_platform_metrics()` assigns `health_status="OK"` unconditionally (`apps/dashboard/services.py:132-137`). The admin template presents it under “Account health” and describes the page as operational visibility (`templates/dashboard/index.html:12-17, 84-93`). The separate `/health/` endpoint checks database reachability (`config/urls.py:14-36`); the dashboard status is not derived from it or another check.
- **Impact:** An “OK” status reads like an operational health result even though the value is static. That weakens the credibility of the admin operations view.
- **Change:** Remove the status field if it adds no real information, or replace it with a clearly named, measured signal. Keep account counts distinct from service/deployment health.
- **Verify:** Add a dashboard service/template test proving the displayed state comes from the chosen signal and is not hard-coded.
- **Effort:** Small.

### P2 — Make dependency resolution reproducible

- **Evidence:** `requirements.txt` and `pyproject.toml` use lower/upper version ranges rather than exact resolved versions. CI and the Docker build install `requirements.txt` directly (`.github/workflows/ci.yml:50-53`, `Dockerfile:14-17`). No lock or constraints file is present in the repository inventory.
- **Impact:** The same commit can resolve different dependency versions over time, making local/CI differences and regression diagnosis harder. This matters for reproducible engineering and would become more important if model/evaluation tooling is added.
- **Change:** Choose one dependency source of truth and add a committed lock or constraints file for the deployed and verification environment. Keep the change small; avoid introducing a new package manager unless it materially simplifies the existing setup.
- **Verify:** Build/install from a clean environment using only the committed resolution, then run the existing CI commands and confirm a second resolution produces the same package versions.
- **Effort:** Medium.

### P2 — Add a concrete insight example to the README

- **Evidence:** The README explains the deterministic pipeline and links screenshots/demo material (`README.md:31-60, 80-101`), but it does not show a small note input next to the exact summary and keywords produced by the current code.
- **Impact:** A reviewer must run the app or infer the behavior from prose to judge what the NLP feature actually returns.
- **Change:** Add one clearly labeled synthetic note example with its extracted keywords, selected source sentences, and heuristic score explanation. Keep it honest about deterministic text processing and do not present it as a model prediction.
- **Verify:** Re-run the example through the current pipeline and confirm every displayed summary sentence is present in the input and every value matches the output.
- **Effort:** Small.

### P2 — Define tutor assignment data before student-wide analytics

- **Evidence:** `Role.users` only associates users with role records (`apps/roles/models.py:9-21`); `StudySession` has an owner foreign key but no tutor, group, cohort, course, or assignment relation (`apps/sessions/models.py:17-39`).
- **Impact:** Student progress, at-risk lists, class activity, and tutor-managed courses cannot be safely scoped to a tutor from the current schema. An “at-risk” label would also need an explicit, defensible definition.
- **Change:** If tutor analytics become a product requirement, first agree whether access is based on direct tutor-student assignments, groups/cohorts, or sessions/courses; specify assignment lifecycle, access boundaries, and what an at-risk indicator means. Implement only the relationship required by that agreed workflow.
- **Verify:** Add model and integration tests showing tutors can see only assigned students/sessions and that unassigned or other-tutor records remain inaccessible. Do not add analytics before these tests and definitions exist.
- **Effort:** Large.

### P2 — Automate the post-deploy browser smoke path safely

- **Evidence:** The repository documents a manual browser journey, but the inspected files contain no Playwright/Selenium dependency or browser workflow. The existing release script is shell/HTTP based and does not exercise authenticated form workflows.
- **Impact:** Manual smoke tests are easy to omit and do not provide a repeatable post-deploy signal.
- **Change:** Add a lightweight Playwright (or equivalent) suite for signup/login, dashboard, session/note/insight flow, logout, and protected redirects. Run it against a staging or explicit test deployment; if it must target production, use a dedicated test account and reliable cleanup so every deploy does not leave persistent test data.
- **Verify:** Demonstrate the workflow against a non-production target, configure it to run after deployment, and confirm failures are visible without printing credentials or user note content.
- **Effort:** Medium.

### P2 — Review Render capacity after live validation

- **Evidence:** `render.yaml:11, 63` selects free plans, while `docs/deployment.md:149-160` describes the current managed service/database boundary. No live traffic, runtime, storage, or retention measurements were collected in this review.
- **Impact:** Upgrading before observing the validated MVP could spend money without evidence; waiting after actual resource or retention needs exceed the current plan could impair availability or data operations.
- **Change:** Defer the plan decision until live validation. Then review observed traffic, runtime, database storage/retention requirements, and current provider terms; record a decision and the concrete threshold that would trigger a later upgrade.
- **Verify:** Link the decision to measured usage and current plan terms. Do not upgrade solely to make the project appear more production-ready.
- **Effort:** Small after live validation.

## 6. AI/ML Lifecycle Review

- **Data and preprocessing:** Inputs are the notes attached to one session, combined in stable creation/id order (`apps/insights/services.py:27-55`). Text is lowercased and whitespace-collapsed, tokenized with `[a-z0-9]+`, then filtered with a hand-maintained English stop-word list (`apps/insights/nlp/text_processing.py:8, 24-150, 153-195`). The hash uses this normalization, while the extractive summary preserves source sentences, so case-only edits can collide in the reuse key while changing the displayed summary. This is understandable for an English-first MVP; accented text and other languages are not tuned, as the contract acknowledges. A language-aware pipeline is not justified unless multilingual use is part of the product scope.
- **Training and model selection:** Not applicable. There is no training data, learned model, or model selection process.
- **Inference and persistence:** Inference is synchronous and deterministic. It creates an extractive summary, ranked keywords, a rule-based score, and explanation, then stores or reuses the result (`apps/insights/services.py:58-79, 82-119`). Source identity, pipeline versioning, and input bounds are the main lifecycle gaps described above.
- **Evaluation and error analysis:** Missing as an empirical practice. Existing test files cover rule correctness and edge cases, but the contract explicitly says there is no evaluation dataset. Add one only at a scale the product can annotate honestly; synthetic examples are preferable to putting students’ private notes in source control.
- **Artifacts and deployment:** Not applicable to trained-model artifacts. `StudyInsight` records are application outputs. Deployment uses a Docker image and Render configuration, but there is no model-serving artifact or separate inference process.
- **Explainability, uncertainty, and responsible use:** Extractive summaries quote source sentences and explanations describe the keyword and summary method (`apps/insights/nlp/summarisation.py:15-67`, `apps/insights/nlp/explanations.py:9-42`). The score is a heuristic, not a calibrated probability. Calibration and statistical fairness audits are not meaningful for a non-learned scoring rule; clarity about what the score measures, language scope, and representative failure cases is relevant.
- **Privacy and monitoring:** Generation and retrieval are scoped through the owning session (`apps/insights/views.py:42-52`, `apps/insights/selectors.py:19-23`). No external AI service or note-content logging was found in the inspected insight code. The health endpoint checks database reachability (`config/urls.py:14-36`), not NLP quality, latency, or errors; add feature-specific monitoring only when usage and operational needs justify the extra infrastructure.

**Recommended next-iteration architecture (proposal, not current capability):** A user supplies a topic within one of their own sessions; a server-side retriever selects relevant note passages; a local LLM produces a schema-validated active-recall question, answer, and source evidence. The model receives only retrieved context and has no direct database or write-capable tool access. This is retrieval-augmented generation, but not an autonomous agent. Start with a simple lexical retriever and local Ollama provider; let the golden-set results justify any embeddings or hosted provider. Keep the feature disabled in Render until note-data handling, model terms, cost/resource limits, and operational ownership are reviewed.

## 7. Testing and Verification

**Existing test coverage:** The insight suite has focused files for text processing, keyword extraction, summaries, confidence, explanations, generation/persistence, permissions, models, and dashboard presentation. Generation and selector tests already cover idempotency and cross-user isolation (`apps/insights/tests/test_insight_generation.py:107-219`, `test_insight_permissions.py`). Preserve these behaviors when changing the pipeline.

**Recommended additions (not run or created in this review):**

- Extend unit tests for input-size boundaries, punctuation-heavy text, accented/non-English text behavior, digest format, and pipeline-version reuse. Label any new test file path as proposed; examples are `proposed: apps/insights/tests/test_nlp_input_limits.py` and additions to existing test files.
- Add the small human-reviewed output evaluation described above. Keep its observations separate from unit-test pass/fail and do not use one small set to claim general accuracy.
- If a future model provider is added, local or remote, add contract tests for timeout, invalid response, retry policy, privacy-safe logging, and latency/resource or cost limits before enabling it in user flows.
- For the proposed RAG feature, create the golden set and success measures before implementation. Include relevant source passages, answerability labels, supported-answer expectations, benign and adversarial notes, and privacy-safe test fixtures. Evaluate retrieval and generation separately; do not let an LLM judge be the only gate.
- Keep model-dependent evaluations outside the default CI path unless the model is pinned and the runtime is deliberately provisioned. CI should always run deterministic retrieval, ownership, schema-validation, prompt-injection, and mocked-provider tests without downloading a model.

**Checks run and outcomes:**

| Command | Outcome |
|---|---|
| `docker compose ps` | Could not connect: Docker daemon socket was unavailable. |
| `python3 -m pytest apps/insights/tests/test_nlp_text_processing.py apps/insights/tests/test_nlp_keyword_extraction.py apps/insights/tests/test_summarisation.py apps/insights/tests/test_confidence.py apps/insights/tests/test_explanations.py -q` | Not run: `pytest` is not installed in the host Python environment. |
| `python3 manage.py check --settings=config.settings.test` | Not run: Django is not installed in the host Python environment. |
| `python3 -m ruff check .` | Not run: Ruff is not installed. |
| `python3 -m black . --check` | Not run: Black is not installed. |
| `python3 -m isort . --check-only` | Not run: isort is not installed. |
| `git diff --check` | Passed for the report change; no whitespace errors were reported. |

The full suite, database-backed checks, migrations, Docker build, deployment checks, and live URL checks were not run. CI configuration is evidence that commands are configured, not that they passed for the reviewed commit.

## 8. Portfolio and Recruiter Presentation

- Present the project as two honest stages: a shipped deterministic V1 and a proposed/implemented spec-first RAG study-coach iteration. Do not imply the current version already calls an LLM or uses RAG.
- Link the feature spec, architecture decision record, threat model, golden set, evaluation command/report, and reviewed implementation PR so reviewers can follow intent through evidence.
- Show an evaluation summary only after actually running it. Include dataset source, sample count, annotation method, retrieval and generation measures, latency/resource or cost data, and known failures. Do not add an accuracy badge from unit-test results.
- Replace the placeholder in `docs/final-verification.md` with a dated, verifiable local or CI receipt, or make it clearly a blank template until a run exists.
- Preserve the existing screenshots and authenticated demo. Add one end-to-end study-coach example showing the user's topic, retrieved passages, generated question/answer, evidence validation, and a known failure case.
- In a real implementation PR or short engineering log, show how a coding assistant was used, what the human reviewer checked or changed, and which tests/evaluations support the merge. Do not invent AI-assistant usage or stakeholder feedback that did not happen.
- Explain the design choice to use a narrow retriever-plus-model workflow without an autonomous agent. The role descriptions explicitly reward choosing the simplest suitable approach.

## 9. Recommended Roadmap

The backlog has two tracks. The first keeps the shipped V1 trustworthy; the second creates evidence for the supplied AI Engineering roles. The tutor analytics and Render capacity ideas remain product/operations work, not prerequisites for the AI portfolio.

**Track A — V1 reliability and release evidence:** Correct source identity, bound note-analysis cost, version persisted insights, clarify score wording, establish a deterministic output baseline, then verify the configured live release and authenticated workflow. Keep tutor-wide analytics deferred until the domain model supports it. These changes protect the existing product but do not substitute for LLM/RAG experience.

**Track B — Spec-first, evaluation-first AI Engineering demo:**

1. Write a testable Study Coach specification and architecture decision record, including a human owner, privacy/risk boundary, success measures, failure behavior, and non-goals.
2. Create a small synthetic golden dataset and annotation rubric before building the model workflow.
3. Implement the evaluation harness and a lexical retrieval baseline; measure retrieval and generation separately.
4. Add a least-privilege retriever scoped to the signed-in user's selected session, then a local model provider and one read-only active-recall workflow.
5. Validate structured answers and source evidence; test prompt injection, permissions, timeouts, malformed responses, and provider outages.
6. Add redacted inference traces and latency/resource/cost measures. Keep production activation gated on data handling, provider terms, an operating budget, and a named release owner.
7. Publish the spec, decision, evaluation results, failure analysis, and a truthful account of coding-agent use and human review.

Start with a simple lexical retriever and a local Ollama-compatible model candidate. Add embeddings, hosted inference, or autonomous agents only if the evaluation and product requirements show a need. The current Render service should continue to serve V1 until the model path has an approved production design. No fixed duration is assumed.

## 10. Draft GitHub Issues

```csv
Title,Body,Labels,Milestone
"P1 / No. 1 (GitHub #128): Help new users understand StudyBuddy and choose where to start","Track the existing GitHub issue: https://github.com/AAdewunmi/StudyBuddy-Study-Planner-Project/issues/128. Before login, explain StudyBuddy's main value in plain language, show the key things a visitor can do, and give them a clear first step such as creating an account or viewing a sample workflow. Make the explanation understandable without prior knowledge of the project.","P1;UX;onboarding",""
"P1 / No. 2: Help new users understand StudyBuddy and choose where to start after login","After login, a new user should quickly see what they can do and where to start.","P1;UX;onboarding",""
"P1 / No. 3: Explain the study-planning flow on the first screen after login","First screen after login: does it explain the study-planning flow, give an example, and offer a clear next step?","P1;UX;onboarding",""
"P1: Specify the Study Coach problem and safety boundary","Before implementation, write a short feature spec for a student asking to be quizzed on a topic from one of their own study sessions. Define the user outcome, measurable acceptance criteria, input/output schema, failure states, note-data flow, a named human owner, and explicit non-goals. Validate assumptions with an intended learner or product reviewer where available; distinguish assumptions from observed feedback. Record the design judgment to use retrieval plus generation without an autonomous agent, direct database access, or write-capable tools. Require user confirmation before any future consequential action.","P1;AI;specification;governance","Study Coach Specification"
"P1: Create a golden dataset for the Study Coach","Before implementing retrieval or generation, create a small synthetic dataset of session notes and topic requests with expected relevant passages, answerability labels, acceptable answer/evidence properties, and adversarial prompt-injection examples. Add an annotation guide, keep private student notes out of source control, and define success thresholds with a human reviewer.","P1;AI;LLM;evaluation;privacy","Study Coach Evaluation"
"P1: Build a repeatable Inspect AI evaluation harness","Use the reviewed Study Coach dataset to build a reproducible local evaluation task with Inspect AI and its Ollama provider (https://github.com/UKGovernmentBEIS/inspect_ai). Measure retrieval recall/precision at the chosen k, schema-valid output, exact evidence support, answerability, usefulness rubric, injection resistance, latency, and local resource use. Pin model, prompt, retriever, and dataset versions; do not use an LLM judge as the sole gate or claim broad accuracy from a small set. Keep the path open source and local rather than depending on OpenAI's retired hosted Evals API/dashboard (https://developers.openai.com/api/docs/guides/evals).","P1;AI;LLM;evaluation","Study Coach Evaluation"
"P1: Implement least-privilege retrieval over session notes","Add bounded chunking and a simple lexical retriever for a topic request over only the selected session's notes. Require server-side ownership checks before retrieval, return typed passages with stable source identifiers, and cap chunk count and context size. Establish retrieval quality on the golden set before considering embeddings or a vector database.","P1;AI;RAG;security","Study Coach RAG"
"P1: Define a local-first model provider and feature gate","Add a provider/service boundary outside Django views with configurable provider, model, endpoint, timeout, and output-token limit. Start with local Ollama and select a small model using the golden evaluation; Qwen3 4B Instruct is a candidate, not a hard-coded requirement. Keep the feature disabled when no provider is configured and in the current Render deployment. Do not transmit notes to a hosted provider by default.","P1;AI;LLM;architecture;privacy","Study Coach RAG"
"P1: Generate active-recall questions from retrieved notes","Implement the specified topic-to-quiz workflow: retrieve relevant passages from the signed-in user's selected session, then ask the configured model for a small number of questions, answers, and source excerpts. Send only retrieved context to the model; keep deterministic V1 insights available independently and do not let the model access Django models or perform side effects.","P1;AI;LLM;RAG;product","Study Coach RAG"
"P1: Validate generated answers and source evidence","Define a versioned structured response schema. Validate every model response before display or persistence, require cited excerpts to match retrieved source text, and reject unsupported, malformed, empty, or overlong output with a recoverable user-facing state. Add tests for schema and evidence failures.","P1;AI;validation;grounding","Study Coach RAG"
"P1: Test prompt injection and least-privilege boundaries","Treat note content and topic requests as untrusted input. Add adversarial cases such as instructions embedded in notes to ignore policy, reveal other users' data, or fabricate citations. Confirm the model has no direct database access or write-capable tools, retrieval remains session-owner scoped, output is safely rendered, and unsupported claims are rejected.","P1;AI;security;prompt-injection","Study Coach Safety"
"P1: Test provider failure behavior without a live model","Add mocked provider contract tests for success, timeout, unavailable provider, malformed output, and bounded retry behavior. Confirm model failure does not break deterministic insights, leak note text in logs/errors, or create partial quiz records. Keep default CI independent of downloading or running a model.","P1;AI;testing;reliability","Study Coach Safety"
"P1: Add privacy-safe inference observability and FinOps limits","Emit structured, redacted events with request ID, provider/model and prompt/retriever versions, retrieved passage IDs, latency, token usage when available, validation result, and failure category. Never log note content or full prompts. Enforce note/context/output limits, timeout and concurrency bounds, and a measured local resource ceiling; define a request or spend budget before any hosted provider is enabled.","P1;AI;observability;FinOps;privacy","Study Coach Operations"
"P2: Persist provenance for generated Study Coach outputs","Store or retain a reproducible provenance record for each quiz: provider/model revision, prompt and schema versions, retriever and dataset/code version where relevant, source fingerprint or passage IDs, and generation time. Keep records owner-scoped and define regeneration/retention behavior when inputs or versions change.","P2;AI;reproducibility;data-model","Study Coach Operations"
"P2: Gate production inference on governance and cost review","Before enabling model calls on Render or another shared service, document the data sent, provider retention/training terms, user notice/consent, model license, named owner, incident path, latency/resource limits, quotas or budget, and rollback switch. Keep production inference off until the release owner approves the reviewed evidence; use explicit user approval for any future action that changes a study plan.","P2;AI;governance;security;FinOps","AI Production Readiness"
"P2: Publish a verified AI Engineering evidence trail","After implementation, publish the feature spec, architecture decision, threat cases, evaluation command and actual results, latency/resource or cost observations, and a working demo. In the implementation PR or a short log, accurately show where a coding assistant contributed and what the human reviewer changed or verified. Distinguish local prototype behavior from deployed behavior; do not invent user research or model-quality claims.","P2;AI;documentation;portfolio","AI Portfolio Evidence"
"P1: Create a reviewed insight evaluation set","Add a small synthetic or explicitly consented note set and an annotation guide covering short, repetitive, list-form, punctuation-heavy, and non-English examples. Record reviewer judgments for keyword relevance and summary usefulness/faithfulness.","P1;AI;ML;evaluation","Insight Evaluation"
"P1: Add a repeatable insight evaluation report","Run the deterministic pipeline over the reviewed examples and summarize sample count, agreed quality measures, and representative failure cases without presenting the result as general model accuracy. Keep this separate from the unit-test pass/fail suite.","P1;AI;ML;evaluation","Insight Evaluation"
"P1: Align source hashing with summary generation","Ensure the insight cache identity changes whenever source details that affect the extractive summary change, or canonicalize both hashing and summarization consistently. Add a regression test for a case-only note edit.","P1;NLP;correctness","Insight Reliability"
"P1: Enforce a maximum note-analysis input size","Define a maximum combined note size and reject over-limit content at the form and service boundaries with a clear validation message. Add tests for the accepted limit and the first rejected size.","P1;NLP;validation","Insight Reliability"
"P1: Make sentence-boundary scanning linear","Replace repeated full-prefix checks in abbreviation detection with a bounded suffix check or linear scanner. Add punctuation-heavy correctness coverage and compare timings across increasing input sizes.","P1;NLP;performance","Insight Reliability"
"P1: Version persisted NLP insights","Store a pipeline revision on each insight and include it in the reuse policy/uniqueness key so unchanged notes do not silently return outputs from older NLP logic. Add migration and service tests for reuse within a version and regeneration across versions.","P1;NLP;reproducibility","Insight Reliability"
"P1: Clarify the insight score in the session view","Replace the unqualified Confidence percentage with wording that describes the rule-based input-quality heuristic and states it is not correctness or probability. Add a session-detail template assertion.","P1;AI;UX","Insight Trust"
"P2: Add a tutor-specific dashboard for tutor-owned activity","Give tutor-role users a role-specific dashboard presentation for their own account activity, sessions, notes, and insights. Do not show student-wide measures without an assignment relationship. Add tests that own metrics render and unrelated users' data stays hidden. This is product polish, not a prerequisite for the AI Engineering portfolio.","P2;tutor;dashboard","Tutor Dashboard"
"P1: Confirm the canonical Render service hostname","Check the active Render service hostname and health response. If it differs from the documented hostname, update README/docs, render.yaml allowed-host and CSRF settings, and the release verifier default together; verify no stale host references remain.","P1;deployment;release","Live Release Validation"
"P1: Verify the live release and publish its receipt","After confirming the Render hostname, set LIVE_URL to the verified service URL and run make release-verify with the documented local Docker prerequisites. Record the actual command, date, commit, and result in docs/final-verification.md; do not mark the placeholder passed without a successful run.","P1;release;verification","Live Release Validation"
"P1: Complete the authenticated live browser smoke test","Against the confirmed live URL, exercise signup, login, dashboard, session creation, note creation, insight generation/display, logout, and protected-page redirects. Use a dedicated test account and record results and cleanup status.","P1;E2E;release","Live Release Validation"
"P2: Validate SHA-256 digest syntax","Reject source_hash values that are not 64 lowercase hexadecimal characters, and add model tests for valid and malformed values.","P2;validation;NLP","Insight Reliability"
"P2: Replace the hard-coded admin health status","Remove the unconditional health_status=OK value or derive the displayed status from a defined check. Keep account counts separate from service health and test the rendered result.","P2;operations;dashboard","Operational Credibility"
"P2: Pin dependency resolution for CI and Docker","Choose a dependency source of truth and commit a lock or constraints file used by both CI and Docker builds so the same commit resolves the same package versions.","P2;reproducibility;dependencies","Build Reproducibility"
"P2: Add a verified input/output example to the README","Show one synthetic study note alongside its current extracted keywords, source-sentence summary, and explanation of the heuristic score. Verify the example against the implementation and label it as deterministic NLP.","P2;documentation;portfolio;AI","Portfolio Polish"
"P3: Define tutor assignment relationships before class analytics","If tutor analytics become a product requirement, specify direct assignments versus groups/courses, assignment lifecycle, access rules, and a defensible definition of at-risk before implementing schema or views. Add cross-tutor access tests before exposing student data; keep this separate from the AI Study Coach work.","P3;tutor;domain-model;privacy","Tutor Analytics Discovery"
"P2: Add a safe post-deploy browser E2E smoke suite","Add a lightweight Playwright or equivalent workflow for the authenticated study journey. Run against staging or a dedicated test deployment; if production is required, use a dedicated account and reliable cleanup. Keep credentials and note content out of logs.","P2;E2E;automation","Post-Deploy QA"
"P3: Review Render plan fit after live MVP validation","After the live workflow is verified, compare observed traffic, runtime, database storage, and retention needs with current Render plan terms. Record a measured upgrade trigger and defer any plan change until a real need is demonstrated.","P3;operations;hosting","Post-Validation Operations"
```

