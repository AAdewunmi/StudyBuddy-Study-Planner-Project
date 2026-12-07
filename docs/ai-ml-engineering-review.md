# AI and ML Engineering Project Review

**Target roles:** Graduate/junior AI Engineer and ML Engineer  
**Review basis:** Broad role expectations; no employer job description was supplied.  
**Review date:** 7 December 2026

## 1. Executive Summary

StudyBuddy is a Django study-planning app for authenticated users to manage sessions and notes, review progress, and generate simple insights from their own notes. Its insight feature is deterministic text processing: normalization, term-frequency keywords, extractive sentence selection, a rule-based content score, and an explanation. It does not train or serve a machine-learning model or call a generative AI service.

The strongest evidence is in sound product boundaries: insight generation is separated into a service and NLP helpers, results are stored and reused for unchanged notes, user ownership is enforced, and a substantial set of tests covers the behavior. The repository also includes deployment settings, a Docker path, CI configuration, and clear product and NLP contracts.

For an AI Engineer role, this is useful evidence of integrating a small, explainable text-analysis feature into a product, but it does not demonstrate model/API integration, production inference operations, or monitoring. For an ML Engineer role, it demonstrates preprocessing and deterministic inference, but not training, empirical evaluation, model artifact management, or model monitoring. Those are scope limits of the product, not defects by themselves. The highest-value next step is to evaluate the outputs against a small, carefully described set of examples, then make the score and processing limits clear to users.

No P0 issue was identified from the inspected code. The main presentation risk is describing the feature broadly as AI/NLP without immediately distinguishing it from trained or generative models; the README and contract mostly do this accurately already.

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

## 4. Readiness Assessment

Statuses describe evidence present in the repository, not independently verified runtime behavior. “Demonstrated” means there is concrete implementation or test evidence; it does not mean checks passed during this review.

| Lens | Area | Status | Evidence |
|---|---|---|---|
| General engineering | Product architecture and boundaries | Demonstrated | Django app boundaries; service and selector layers; templates render prepared data (`docs/architecture.md:145-162`). |
| General engineering | Code quality and maintainability | Demonstrated | Small NLP functions, typed service result, formatting/lint configuration, and architecture boundary tests. |
| General engineering | Testing | Partially demonstrated | Broad unit and database-backed tests exist, but none could be executed in this environment. |
| General engineering | Security and access control | Partially demonstrated | Owner-scoped session and insight access plus production security settings; note-size limits and a user-facing data handling/retention statement were not found. |
| General engineering | Configuration and deployment | Partially demonstrated | Docker, Render Blueprint, health check, and CI are defined; a live deployment and CI run were not verified. |
| AI Engineer | Product integration and inference path | Demonstrated | Authenticated owner-only request flows through a service and persists reusable results. |
| AI Engineer | Remote model/service integration | Not applicable | There is no remote model or paid AI service in the current product. |
| AI Engineer | Local inference latency and input bounds | Missing | Local text processing is synchronous and has no explicit input-size or latency contract. |
| AI Engineer | Output evaluation and monitoring | Missing | The NLP contract states there is no evaluation dataset (`docs/ai-nlp-contract.md:259-276`); no insight quality or latency monitoring is present. The `/health/` endpoint checks service/database reachability only. |
| AI Engineer | Explainability and safe-use communication | Partially demonstrated | Extractive summaries and rule explanations are present. The confidence score is explicitly qualified in docs and one dashboard card, but individual session detail shows a percentage without that nearby qualification (`templates/sessions/session_detail.html:91-106`). |
| ML Engineer | Data preprocessing and feature generation | Partially demonstrated | Deterministic normalization, token filtering, frequency extraction, and sentence scoring exist. Tokenization is ASCII-alphanumeric (`apps/insights/nlp/text_processing.py:8, 153-195`) and is not multilingual NLP. |
| ML Engineer | Training and model selection | Not applicable | The feature has no learned model or training process; the README states this boundary. |
| ML Engineer | Evaluation, baselines, and error analysis | Missing | Tests assert expected behavior and repeatability, but there is no annotated evaluation set or measured output-quality baseline. |
| ML Engineer | Model artifact packaging and deployment | Not applicable | No trained model artifact is produced or deployed. Persisted insights are application data, not model artifacts. |
| ML Engineer | Reproducible inference and versioning | Partially demonstrated | The same normalized input gives a deterministic source hash, but persisted-result reuse does not record which NLP implementation produced an output. |

## 5. Highest-Impact Improvements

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

### P2 — Align digest validation with its stated contract

- **Evidence:** `StudyInsight.clean()` says `source_hash` must be a SHA-256 hex digest, but only checks that its length is 64 (`apps/insights/models.py:50-66`). The normal generation path uses `hashlib.sha256(...).hexdigest()` (`apps/insights/nlp/text_processing.py:325-335`), while the service test checks only the length (`apps/insights/tests/test_insight_generation.py:94-105`).
- **Impact:** Directly created or imported records can pass model validation with a 64-character non-hex value, weakening the persistence contract and confusing debugging.
- **Change:** Validate lowercase hexadecimal characters as well as length, or validate against a named digest-format helper. Add malformed-length and non-hex cases.
- **Verify:** Extend `apps/insights/tests/test_models.py` to reject malformed digests and accept an actual SHA-256 hex digest.
- **Effort:** Small.

### P2 — Remove the placeholder verification receipt

- **Evidence:** `docs/final-verification.md:83-88` still shows `[number] passed` as the “Current passing receipt.” The README correctly links to that checklist (`README.md:264-269`).
- **Impact:** A placeholder in a recruiter-facing verification document makes the release evidence look unfinished and leaves no dated result to compare with CI.
- **Change:** Replace it with a dated receipt from an actual local or hosted run, including the command and commit/CI run reference; if no run is available, label the section as a template or remove the asserted “current passing” wording.
- **Verify:** Confirm every recorded receipt matches an actual command or hosted workflow run; do not infer passing status from configuration alone.
- **Effort:** Small.

## 6. AI/ML Lifecycle Review

- **Data and preprocessing:** Inputs are the notes attached to one session, combined in stable creation/id order (`apps/insights/services.py:27-55`). Text is lowercased and whitespace-collapsed, tokenized with `[a-z0-9]+`, then filtered with a hand-maintained English stop-word list (`apps/insights/nlp/text_processing.py:8, 24-150, 153-195`). This is understandable for an English-first MVP; accented text and other languages are not tuned, as the contract acknowledges. A language-aware pipeline is not justified unless multilingual use is part of the product scope.
- **Training and model selection:** Not applicable. There is no training data, learned model, or model selection process.
- **Inference and persistence:** Inference is synchronous and deterministic. It creates an extractive summary, ranked keywords, a rule-based score, and explanation, then stores or reuses the result (`apps/insights/services.py:58-79, 82-119`). Versioning and input bounds are the main lifecycle gaps described above.
- **Evaluation and error analysis:** Missing as an empirical practice. Existing test files cover rule correctness and edge cases, but the contract explicitly says there is no evaluation dataset. Add one only at a scale the product can annotate honestly; synthetic examples are preferable to putting students’ private notes in source control.
- **Artifacts and deployment:** Not applicable to trained-model artifacts. `StudyInsight` records are application outputs. Deployment uses a Docker image and Render configuration, but there is no model-serving artifact or separate inference process.
- **Explainability, uncertainty, and responsible use:** Extractive summaries quote source sentences and explanations describe the keyword and summary method (`apps/insights/nlp/summarisation.py:15-67`, `apps/insights/nlp/explanations.py:9-42`). The score is a heuristic, not a calibrated probability. Calibration and statistical fairness audits are not meaningful for a non-learned scoring rule; clarity about what the score measures, language scope, and representative failure cases is relevant.
- **Privacy and monitoring:** Generation and retrieval are scoped through the owning session (`apps/insights/views.py:42-52`, `apps/insights/selectors.py:19-23`). No external AI service or note-content logging was found in the inspected insight code. The health endpoint checks database reachability (`config/urls.py:14-36`), not NLP quality, latency, or errors; add feature-specific monitoring only when usage and operational needs justify the extra infrastructure.

## 7. Testing and Verification

**Existing test coverage:** The insight suite has focused files for text processing, keyword extraction, summaries, confidence, explanations, generation/persistence, permissions, models, and dashboard presentation. Generation and selector tests already cover idempotency and cross-user isolation (`apps/insights/tests/test_insight_generation.py:107-219`, `test_insight_permissions.py`). Preserve these behaviors when changing the pipeline.

**Recommended additions (not run or created in this review):**

- Extend unit tests for input-size boundaries, punctuation-heavy text, accented/non-English text behavior, digest format, and pipeline-version reuse. Label any new test file path as proposed; examples are `proposed: apps/insights/tests/test_nlp_input_limits.py` and additions to existing test files.
- Add the small human-reviewed output evaluation described above. Keep its observations separate from unit-test pass/fail and do not use one small set to claim general accuracy.
- If a future remote model is added, add contract tests for timeout, invalid response, retry policy, privacy-safe logging, and cost/latency limits before enabling it in user flows.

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

- Keep the README’s concise feature boundary and demo flow near the top. It already explains the deterministic approach; name it plainly as rule-based/deterministic NLP, and avoid implying a learned model.
- Add an evaluation summary only after actually running the proposed review protocol. Include sample source, sample count, annotation method, metrics or rubric, and known failures. Do not add an accuracy badge from unit-test results.
- Replace the placeholder in `docs/final-verification.md` with a dated, verifiable local or CI receipt, or make it clearly a blank template until a run exists.
- The README includes screenshots and a demo workflow. Preserve those; consider adding one small example input/output with the source sentences visible so reviewers can see the extractive contract quickly.
- State that model training, generative AI, and remote inference are out of scope for this MVP. That is an honest distinction and helps an AI/ML reviewer assess the work without guessing.

## 9. Recommended Roadmap

1. **Define and measure output quality (P1).** Write the annotation guide and small synthetic/consented evaluation set; review examples manually and publish the limitations.
2. **Version the pipeline (P1).** Add an explicit pipeline version to persisted outputs and the reuse rule; migrate and test historical behavior.
3. **Bound inference work (P1).** Set a maximum note-analysis size, enforce it at input and service boundaries, and remove quadratic sentence-boundary work.
4. **Clarify the score (P1).** Align labels and explanations in the session and insights dashboards with the heuristic’s actual meaning.
5. **Tighten persistence validation and evidence (P2).** Validate full digest syntax and replace the verification placeholder only when an actual run is available.

This sequence builds evaluation evidence before later tuning and handles safe execution bounds before broadening note inputs. No fixed duration is assumed.

## 10. Draft GitHub Issues

```csv
Title,Body,Labels,Milestone
"P1: Add a reviewed evaluation baseline for insight outputs","Create a small synthetic or consented note set with an annotation guide. Record keyword relevance, extractive summary faithfulness/usefulness, sample count, and failure cases; keep it separate from unit-test claims.","P1;AI;ML;evaluation","Insight Evaluation"
"P1: Version persisted NLP insights","Store a pipeline revision on each insight and include it in the reuse policy/uniqueness key so unchanged notes do not silently return outputs from older NLP logic. Add migration and service tests for reuse within a version and regeneration across versions.","P1;NLP;reproducibility","Insight Reliability"
"P1: Bound note analysis size and sentence splitting cost","Define and enforce a maximum combined note size, and change abbreviation boundary detection so punctuation-heavy input does not repeatedly rescan the full prefix. Add size-boundary and adversarial punctuation tests.","P1;NLP;performance","Insight Reliability"
"P1: Clarify the insight score in both dashboards","Use a label that describes the rule-based input-quality heuristic and explain that it is not correctness or probability wherever the score appears. Add template assertions for the session detail and insights dashboard.","P1;AI;UX","Insight Trust"
"P2: Validate SHA-256 digest syntax and replace placeholder receipt","Reject non-hex source_hash values and add model tests. Replace the [number] passed placeholder in docs/final-verification.md only with a dated receipt backed by an actual command or CI run.","P2;validation;documentation","Portfolio Polish"
```
