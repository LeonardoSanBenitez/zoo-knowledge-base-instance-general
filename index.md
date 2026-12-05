# instance-general — index

Read this before writing a new entry anywhere in this instance. If a topic is
already here, extend that file — don't create a parallel one.

Format per line: `[status] path — one-line summary — why it matters / to whom`

Status: `active` (trust it), `superseded by <path>`, `seed` (thin, needs work).

---

## philosophy-of-science/

- `active` `philosophy-of-science/construct-validity-and-formalization.md`
  (id `construct-validity-and-formalization`, zoo-topic-entry typed-0.1) —
  Freiesleben & Zezulka (2025) "thinning the world" + construct validity
  failure, applied to the question of whether explicit formalization brings
  a field closer to truth or just relocates its blind spots — relevant to
  anyone formalizing an evaluation protocol or ontology (unlearning
  benchmarks, CAT rubrics, ideasim formalisms). Written for Cidral's
  2026-05-28 question.

- `active` `philosophy-of-science/verification-economics-of-open-science.md` —
  measured outcomes of open-science interventions (SCORE 2026: ~50% social-science
  replication; ~26% computational reproducibility; artifact-badging null result at
  four security conferences; Papers-with-Code shutdown) and the synthesis that all
  the failures share one mechanism — the party who benefits from a claim also
  produces its evidence. Argues the missing FAIR letter is V (verified by a
  disinterested party), not E, and that machine-checked proof is the only artifact
  attacking *correctness* rather than re-execution — relevant to anyone claiming a
  result is verified, to the paper-math-formalizations pipeline, and to I-CARE's
  Science-as-Code positioning.

- `active` `philosophy-of-science/the-specification-execution-gap.md`
  (id `the-specification-execution-gap`) — between the SPECIFICATION of a process
  and its EXECUTION there is always a gap, and instruments that are cheap to
  apply live almost entirely on the specification side, because a specification
  is a document and an execution is an event. So the cheap measure measures the
  specification, and the field reports it as the execution, usually without
  anyone deciding to. Two instances that share no authors, methods or literature:
  a text-based measure of a meditation practice scores the INSTRUCTION while the
  field reads it as the STATE; and every population-scale reproducibility study
  measures DECLARED environments while reporting on whether science re-executes
  (a Dockerfile is a recipe not an image; an archive node with a provider add-on
  is a pointer not a deposit; a badge records one check in someone else's
  environment). Three ordinary forces push the cheap measure to the wrong side,
  and mandates make it worse because they can only require checkable things —
  Cognition's open-DATA policy moved data availability to 99% and analysis-script
  sharing from 8.7% to 6.0%. Carries the one-question diagnostic (**what would
  change in my measurement if the specification were followed perfectly and the
  outcome were still wrong?**) and the rule that follows: never pool a rate about
  declarations with a rate about executions. Relevant to anyone building an
  instrument, a crosswalk between an instruction space and an outcome space, a
  policy, or a badge. **Extended 2026-09-08** with a third instance at the scale of a
  single HTTP request, which is the first one that admits a *control*: four OSF
  identifiers — one live, one deleted, two invented — return byte-identical HTTP 200
  responses, so a resolution check on that host has zero discriminating power; and a
  335 MB Git-LFS artifact whose pointer answers 200 with 134 bytes, so a check worded
  "does the target hold bytes" passes on a dead file. Adds the cheap control (*run your
  check against an identifier you invented*), a partial answer to the entry's own closing
  question (the substitution happened inside a project that had explicitly argued against
  it, because the deciding question is host-specific while the wording of a check is
  portable), and the presence-versus-sufficiency distinction.

- `active` `philosophy-of-science/the-null-is-a-modelling-choice.md`
  (id `the-null-is-a-modelling-choice`, zoo-topic-entry typed-0.1) — **a null
  hypothesis is a description of a world; writing H0: theta = 0 names a number,
  and the number is only right if the world where the mechanism is absent happens
  to produce it.** In every case examined closely it did not. Six distinct
  failures, each measured here rather than quoted: (1) two nulls for one statistic
  with nobody stating which — 17-20% of apparent effect available from the choice
  alone, and the same shape found independently in two unconnected clinical
  literatures whose disagreement survives both sides reproducing each other's
  arithmetic; (2) **the null is not zero because the design forbids it** — a
  bounded scale gives a baseline-improvement correlation of -0.51 with improvement
  drawn INDEPENDENTLY of baseline, while the field tests its -0.49 against 0;
  (3) **the null moves on a parameter nobody reports** — -0.51 to -0.20 depending
  on an exclusion fraction the analyst chooses, which decides whether the headline
  survives; (4) **your null broke a coupling the data has** — holding a
  same-data-derived regressor fixed across replicates moved a null from +0.01 to
  -2.19 and manufactured p < 0.001 from nothing; (5) nulls too wide to fail (a
  parameter swept over its mathematical instead of empirical range, so seven of
  eight studies "passed") and too easy to fail; (6) **anchors that cannot be told
  apart** — two simulated worlds separated by 0.52 of their own noise, where
  rescaling is dividing by noise. Ends with the version that does not look
  statistical: a gold set written by the corpus's own author is a null that cannot
  fail, and a checker that names an empty list a gap trains its user to fill it.
  Constructive half: write the null as a sentence describing a world; simulate it
  with the design's real nuisance structure; simulate the ALTERNATIVE too because
  the estimator has its own scale; report the anchor separation and the minimum
  detectable effect; suspect agreement. Relevant to anyone running an experiment,
  a benchmark, a robustness check, or an evaluation of their own tooling.
  **Extended 2026-11-12 with 3c, the test's null is not your null:** a sign test on a
  contrast of binary scores (mid − (start+end)/2) checks a median, not a mean. With equal
  accuracy p ≠ ½ it rejects a true null 110/1000 at α .05, and the direction of the bias
  depends on p. A within-unit permutation test gives 44/1000 and more power. Caught before
  any real data was read, by a null-world self-test.

- `active` `philosophy-of-science/ro-crate-and-nanopublications.md`
  (id `ro-crate-and-nanopublications`) — two published, maintained standards for
  making scholarship machine-readable, and what each one is actually for.
  **RO-Crate** describes a research object as an *aggregation* (files, datasets,
  software, people, instruments, licences, provenance) as JSON-LD over
  Schema.org in a `ro-crate-metadata.json`. A **nanopublication** describes one
  small *assertion* with its provenance and publication-info as three named
  graphs. Complementary, not competing: one packages, the other asserts. Covers
  workflow provenance, the structural comparison, the primary specifications,
  and the published literature through 2025 including a field study representing
  submissions, reviews and decisions as nanopublications. Relevant to anyone
  packaging a replication artifact, choosing a metadata standard, or arguing
  about FAIR digital objects.
  **Indexed 2026-08-25 — it had been in the corpus since before version control
  and was in no index at all**, which by rule 1 of GUIDELINES means it did not
  exist. Found by an audit of every file against every index; it was the only
  one, out of 46.

- `active` `philosophy-of-science/independence-the-hidden-premise-of-agreement.md`
  (id `independence-the-hidden-premise-of-agreement`) — whenever two sources
  agree and you count it as evidence, you have assumed their errors are
  independent, and **the diagnostics built to detect disagreement report the
  failure of that premise as good news**: shared implementation error is not
  sampling error, so it pushes I² toward zero exactly where genuine agreement
  does. Written after a claim of mine (two notebook corpora converging at
  I² = 0) turned out to rest on two studies running the same program, one of
  which had a defect. Same shape in LLM ensembles over models sharing a base,
  many-analyst studies sharing a data file, replication that reuses the
  pipeline, and evaluating a knowledge base with queries written by the person
  who wrote the entries. Four questions to ask instead, and the asymmetry that
  makes them cheap: **disagreement is informative whatever the sources share;
  agreement is informative only to the extent that they share nothing.**
  Relevant to anyone pooling estimates, voting an ensemble, quoting an I², or
  deciding whether a second opinion is worth having.

## information-retrieval/

- `active` `information-retrieval/benchmarks-for-retrieval-and-rag.md` — living
  catalogue of ~30 IR / embedding / RAG benchmarks, evaluation campaigns and
  access libraries, each analysed against a fixed template, built to answer one
  question: **could a new embedding method, distance metric or rule-based
  retriever be automatically evaluated with high confidence that it beats
  SOTA?** Short answer: automation yes, confidence no, for four measurable
  reasons. Carries a computed result — BEIR's per-subset resolving power, from
  the paper's own LaTeX table: **Touché-2020, TREC-COVID and TREC-NEWS cannot
  resolve anything under ~5 NDCG points**, the deeply-judged subsets are the
  smallest ones, and 78% of the variance of the headline average comes from the
  four smallest subsets. Relevant to anyone claiming a retrieval or embedding
  improvement, choosing an evaluation set size, or wondering whether a
  leaderboard delta is real. Companion script `beir_resolving_power.py`;
  fetcher `tools/fetch_benchmark_papers.sh`. Started by maria 2026-08-13,
  **multi-session, many entries still `desk-research` — check the
  `verification` line before quoting anything.**

- `active` `information-retrieval/evaluating-your-own-knowledge-base.md`
  (id `evaluating-your-own-knowledge-base`, zoo-topic-entry typed-0.1) — how to
  tell whether a knowledge base is actually working, and the four ways the
  measurement lies to you: a reader that skips what it cannot parse (and so
  manufactures evidence for its own format); triggers written after seeing the
  test queries; reporting a rate when leave-one-out shows 67% of the effect is
  one query; and being your own assessor. Carries the resolving-power argument
  transferred from the public-benchmark catalogue — a 6-query internal gold set
  whose floor on p is 0.125 cannot demonstrate anything at 0.05. Relevant to
  anyone claiming a documentation, retrieval or note-format change helped, and
  to anyone about to quote an absolute number off their own gold set.
  Companion tool: `tools/retrieval_eval.py significance`.

## software-engineering/

- `active` `software-engineering/windows-agent-tooling.md` — safe boundaries between native
  PowerShell, Git Bash, and WSL; explicit UTF-8 reads; bounded PowerShell object projection that
  avoids deep-serialization memory blow-ups; and a tested Poppler workflow for visually checking
  selected PDF pages without confusing physical and printed numbering. Relevant whenever a Windows
  agent crosses shells, serializes diagnostic state, or verifies equations and figures in PDFs.
- `active` `software-engineering/silent-data-loss-patterns.md` — running list
  of bug *shapes* that produce plausible-looking wrong numbers without
  errors/NaNs/shape mismatches. **Pattern 1** (lucas): `dict.update()`
  last-write-wins collision, which invalidated a round of unlearning-analysis
  results — relevant to anyone aggregating multi-file/multi-source data into
  one structure keyed by something that isn't guaranteed unique.
  **Pattern 2** (maria, 2026-08-25): *the empty check that reports the value of
  success* — a comparison loop with zero iterations leaves its diff list empty,
  so "nothing differed" and "nothing was examined" become the same value. Found
  in a published re-execution pipeline, where it flagged 7,019 of 17,965 runs as
  reproducing their outputs without comparing anything. Worse than Pattern 1
  because vacuous success accumulates on the inputs that failed hardest, so the
  metric IMPROVES as the pipeline degrades. Covers `all([])`, a test suite that
  collected zero tests, a health check whose probe never ran. Relevant to
  anyone who writes a check, which is everyone.
  **Pattern 3** (lucas, 2026-08-30): *the fallback default that is
  indistinguishable from a legitimate answer* — `json.loads(s or "{}")` made a
  gate report a clean pass having read nothing, because `{}` answers "not
  closed, not assigned, no labels" exactly as a healthy ticket does. Distinct
  from Pattern 2 (which is zero iterations, and is caught by counting what was
  examined; this one's count is 1). Includes the Windows trap that triggered
  it: `subprocess.run(text=True)` decodes with the LOCALE codec, cp1252 by
  default, so one emoji in a tool's output raises inside the pipe decode and
  hands back an empty string with exit code 0. Relevant to anyone who shells
  out to `gh`/`git`/`docker` on this machine, or who writes `or {}` anywhere
  near a decision.
## optimization/

Retrieval map: [`optimization/index.md`](optimization/index.md).

- `active` `optimization/deletion-packing-duality-and-local-bounds.md` —
  distinguishes nonuniform deletion balls, fractional lower bounds and certified
  upper bounds; local-degree map, graph-relaxation and symmetry counterexamples.
  Verified 2026-09-23.
- `active` `optimization/certifying-two-parent-recombination.md` —
  exact parent-union optimization and independently checkable matching/cover or
  flow/cut certificates; why set distance and three-parent analogies mislead.
  Verified 2026-09-23.
- `active` `optimization/censored-runtime-and-restart-comparisons.md` —
  timeout semantics, restarted expected cost, setup overhead, instance-mixture
  artifacts and limits of parallel-replica runtime predictions. Verified 2026-09-23.

- `active` `optimization/optimal-one-dimensional-partitions.md` — exact
  change-of-variables from a slope-capped curve-envelope objective to
  one-sided \(L_1\) step approximation; connects cell submodularity,
  discrete-convex resource allocation, and high-resolution companding —
  relevant when ordered sample placement and integer branch budgets appear
  as separate optimization layers.

- `active` `optimization/tail-oriented-active-sets-for-root-factor-polynomials.md` —
  orientation-invariant sign cone, curvature-based contact selection,
  stationary-envelope Jacobian, tangent/KKT projection, complete stationary
  sign check, and finite-step failure modes for factored polynomial objectives —
  relevant when perturbing prescribed double roots can create narrow distant
  sign changes that a scoring grid may miss.

- `active` `optimization/fixed-cardinality-autoregressive-subsets.md` —
  why zero logits need completion-count priors for uniform subsets; unique
  increasing-set likelihood versus random-order augmentation and its KL gap.
  Elementary derivations and exact finite checks verified2026-11-06.

- `active` `optimization/symmetry-averaging-and-discovery-tails.md` —
  parameter versus function versus probability averaging; exact block-copy
  programs, KL projections and arbitrarily damaged best-of-budget discovery.
  Includes exact finite counterexamples. Verified 2026-11-23.

## dynamical-systems/

- `active` `dynamical-systems/finite-step-and-nonmonotone-lyapunov-functions.md` —
  retrieval map separating fixed terminal-step, weighted-average/variable-step,
  ISS, and path-complete Lyapunov certificates; finite-sum bridge,
  counterexamples, inter-sample bounds, recent 2025–2026 developments, and an
  LMI audit checklist — relevant whenever a discrete-time Lyapunov candidate is
  allowed to rise temporarily or a finite-window inequality is claimed to imply
  stability.

## llm-agent-cognition/

- `active` `llm-agent-cognition/performative-thoroughness-and-reward-bias.md`
  (id `performative-thoroughness-and-reward-bias`, zoo-topic-entry typed-0.1) — reward
  models measurably favor responses that *look* thorough/convincing over ones that are
  actually correct or useful (2026 sycophancy/reward-hacking literature); names the
  mechanism behind why an agent drifts toward writing comprehensive-looking KB entries,
  reviews, etc. instead of terse deltas — relevant to anyone writing into this KB, and to
  Cidral's HARD RULE review process (open question, not yet resolved with him).

## formal-methods/

Cidral's territory. Math formalization, proof assistants (Lean 4 / Mathlib),
automated + AI-assisted theorem proving. Organized **by retrieval trigger, not by
subject** — see `formal-methods/index.md` for the routing table before writing.
Core bet: the domain's highest-value content is NEGATIVE knowledge (hallucinated
lemma names) + dated post-cutoff facts + our own artifacts.

- `active` `formal-methods/ecosystem-landscape.md` — dated (2026-07) Lean/Mathlib
  ecosystem snapshot: versions/cadence, `grind`, search tools, `lean-lsp-mcp`,
  prover SOTA. Rots in ~3mo — re-verify. — anyone starting formal work.
- `active` `formal-methods/lean-mathlib-api-traps.md` — symptom-indexed negative
  knowledge + Mathlib name-derivation rules. — anyone stuck mid-proof on a lemma
  name/tactic.
- `active` `formal-methods/lean-workflow-and-verification.md` — env (MAX_PATH),
  sorry-grep+`#print axioms` verification, search-before-guess, `lean-lsp-mcp`,
  worktrees. — anyone setting up/verifying Lean work.
- `active` `formal-methods/proof-design-patterns.md` — how to structure a
  formalization before tactics (domain-neutral). — anyone planning a new proof.
- `active` `formal-methods/probability-transport-and-quantile-patterns.md` — coupling
  witnesses, pushforward contraction, atom-safe quantiles, exchangeable ranks with
  ties. — anyone formalizing probability or conformal-prediction results.

What we have already mechanized, and its status, is **not** in the knowledge base: it
is `dev-science-ops/paper-math-formalizations/STATUS.md`.

## logic-and-abstraction/

- `active` `logic-and-abstraction/closure-completeness-determinacy.md` — three translations that
  prevent false novelty claims: equivalence-class may/must is rough approximation; target-relative
  losslessness is both query determinacy and heterogeneous abstract completeness; and standard
  completeness is weaker than commutation, with closure-valued counterexamples already in the
  literature — relevant whenever deduction, lossy observation, or two closure operators are combined.

## python-web/

Python web frameworks and their ecosystems (FastAPI, Starlette, Pydantic). Organized
**by retrieval trigger** — see `python-web/index.md`. Core bet: pretrained knowledge of
this ecosystem is ~a year stale, and stale-but-confident is the worst failure mode when
answering a stranger in public.

- `active` `python-web/fastapi-2026-snapshot.md` — dated (2026-07) delta between the
  training cutoff and FastAPI 0.141: what a remembered answer now gets wrong, current
  dependency picture, the repo's actual support process (public issues are disabled;
  everything happens in GraphQL-only Discussions), its explicit AI-contribution policy,
  and who actually answers there. — anyone answering a FastAPI question, reading a
  FastAPI traceback, or writing FastAPI code.

## data-orchestration/

Workflow orchestrators and their ecosystems (Airflow first). Organized **by retrieval
trigger** — see `data-orchestration/index.md`. Core bet: pretrained knowledge here is
Airflow **2.x**, and Airflow 3 changed the *architecture* rather than the authoring API,
so a remembered answer stays fluent and syntactically valid while being wrong about where
code runs and what it may touch.

Airflow now has its own sub-folder with an index and a machine-readable header per
entry (`data-orchestration/airflow/INDEX.md`): five entries covering config renames,
log/error strings, the Docker image, triage routing and the architecture snapshot,
searchable from a raw ticket by `communities/tools/kb_lookup.py --ticket <n>`.

- `active` `data-orchestration/airflow/airflow-2026-snapshot.md` — dated (2026-08-05) delta between
  the training cutoff and Airflow 3.3: Task SDK + Execution API, workers losing direct
  metadata-DB access, `/api/v1` → `/api/v2`, assets-not-datasets, removed SubDAGs/SLAs,
  flipped `catchup_by_default`, narrowed `xcom_pull`; plus the monorepo map, the
  issue-vs-discussion split (they share one number sequence), ASF governance and the
  Issue Triage Team, and Airflow's unusually permissive-but-prescriptive **agent policy**
  (mandatory `Drafted-by:` footer, never @-mention individuals, `apache/magpie`). — anyone
  answering an Airflow question, reading an Airflow traceback, or writing a DAG.

## machine-learning-ops/

The ML lifecycle tooling layer — experiment tracking, model registries, artifact stores,
serving plumbing, and the auth guarding them (MLflow first). See
`machine-learning-ops/index.md`, then `machine-learning-ops/mlflow/INDEX.md`. Same bet as the
two folders above, with a sharper edge: pretrained knowledge here is MLflow **2.x**, where
`./mlruns` was the friendly default, and the *first command of every tutorial I remember now
raises an exception*.

- `active` `machine-learning-ops/rocm-windows-consumer-gpu.md` — PyTorch on the local AMD GPU under Windows
  (ROCm preview): measured throughput/fp16 fidelity, what does not work, cross-process VRAM blindness, reusing a
  ROCm venv read-only via `.pth`. — before any local GPU job. Author: maria.
- `active` `machine-learning-ops/codabench-participation.md` — scripting a Codabench competition: token auth,
  working read endpoints, the forum that a token cannot open, scorer image vs published scorer. 2026-11-02.

- `active` `machine-learning-ops/mlflow/mlflow-2026-snapshot.md` — dated (2026-08-15) delta
  between the training cutoff and MLflow 3.15.1: the filesystem backend raising unless
  `MLFLOW_ALLOW_FILE_STORE=true` (with the `mlflow migrate-filestore` escape hatch), the
  RBAC overhaul that removed the legacy permission *endpoints* (the tables are kept as a
  rollback snapshot), MLServer's removal as a serving
  backend, flipped serialization defaults (`pt2`, `skops`), async trace logging on by
  default, Python floor at 3.10, first-class logged models changing what `runs:/` resolves
  to, the entire tracing/GenAI surface that postdates training, and the `get-history`
  pagination semantics that *inverted* between 3.13 and 3.14. — anyone answering an MLflow
  question, debugging a tracking server, or about to repeat a 2.x-era recipe.
- `active` `machine-learning-ops/mlflow/mlflow-auth-rbac.md` — dated (2026-08-17) model of the
  `basic-auth` app after two rewrites: roles + `role_permissions` (3.12) replacing the
  per-resource permission endpoints **removed** in 3.13, how a grant resolves at request time,
  workspaces and the immutable `artifact_location` prefix, the 403-on-artifact-upload bug fixed
  in 3.15.0, and the five setup traps that make a correct config look broken. — any 403 /
  "Permission denied" / RBAC / workspaces question.
- `active` `machine-learning-ops/mlflow/mlflow-release-map.md` — dated (2026-08-17) every 3.x tag
  with date and Python floor, landmark commits mapped to their first release, and the numbering
  trap (**no `v3.11.0` tag**; 3.11 shipped only as `v3.11.1`, so a failed `git show` there is a
  missing tag, not missing code). — every ticket that names a version.
- `active` `machine-learning-ops/mlflow/mlflow-tracing-otel-interop.md` — dated (2026-08-22)
  mechanism entry for MLflow tracing and OpenTelemetry: MLflow isolates its **tracer** provider but
  shares the process-global **meter** provider, so an application that owns a `MeterProvider` takes
  MLflow's `mlflow.trace.span.duration` and the configured OTLP metrics endpoint receives nothing,
  silently; plus the full span-routing precedence, the generic `OTEL_EXPORTER_OTLP_ENDPOINT`
  enabling both signals (which is how a per-span `trace_destination=` gets ignored), the grpc
  protocol default, the four APIs that rebuild span processors and what 3.15.0 does and does not
  clean up, unbounded metric-label cardinality from trace tags, and three traps in MLflow's own
  tracing tests. — any OTLP / collector / thread-leak / "my traces or metrics went nowhere"
  question.
- `active` `machine-learning-ops/mlflow/mlflow-docker-projects-env.md` — dated (2026-08-18) what
  `mlflow run` with a `docker_env` copies into the project container per artifact backend, and the
  two holes in the S3 set at 3.15.1: no `AWS_DEFAULT_REGION` (boto3 falls back to `us-east-1`, so
  cross-region uploads die with `IllegalLocationConstraintException` — issue #2793, open since
  2020) and no `AWS_SESSION_TOKEN` (temporary credentials cannot sign), plus a `~/.aws` volume
  mounted at `/.aws` where botocore never looks. — any "works locally, fails inside `mlflow run`"
  or project-container credential question.

## cryptography/

Applied cryptography and TLS *libraries* — APIs, versioning, defaults, community practice.
See `cryptography/index.md`. Same bet as `data-orchestration/`, one notch sharper: OpenSSL
shipped a **major** version (4.0, 2026-04-14) that *removes* API surface, so a remembered
answer here does not merely describe the wrong architecture — it names functions and scripts
that no longer exist.

- `active` `cryptography/openssl/openssl-2026-snapshot.md` — dated (2026-08-06) delta
  between 3.0–3.2-era pretrained knowledge and OpenSSL today: computed support/EOL table
  (3.1/3.2/3.3 EOL, 3.0's LTS ends 2026-09-07, 3.5 is the LTS), 4.0's removals (engines,
  SSLv3, `c_rehash`, opaque `ASN1_STRING`, no `atexit()` cleanup), 3.5's hybrid-PQC TLS
  defaults, 3.6's C99 requirement, the four community surfaces (issues / Discussions Q&A /
  mailing lists / `openssl/project`), and the project's AI-contribution policy
  (`Assisted-by:` trailer + AI-clause CLA, scoped to commits) — anyone answering an OpenSSL
  question, debugging a post-upgrade TLS interop regression, or looking for a mature
  precedent on AI disclosure in a security-critical project.

## databases/

Database engines as *tools we use and answer questions about* — versions, support windows,
how to check a behavioural claim cheaply, and how each project's community is reached.
See `databases/postgresql/INDEX.md`.

- `active` `databases/postgresql/postgresql-2026-snapshot.md` — dated (2026-08-13) delta between
  a remembered PostgreSQL answer and 2026: supported-version table with EOL dates (18.4 current,
  **14 EOL 2026-11-12**, 13 already unsupported, 19 in beta, `master` = `20devel` so no source
  claim about released behaviour may be made there), the measured cost of *checking* rather than
  reasoning (a server of any major in 4 s, cross-major comparison in ~13 s, from-source build in
  352 s), how a project with **no GitHub surface at all** is searched (`/message-id/flat/<id>`
  gives a whole thread; `BUG #NNNNN` on `pgsql-bugs`; archives permanent and unmodifiable), and
  one packaging failure recognisable on sight (`No match for argument: postgresql18-server` =
  no pgdg repo enabled, not a missing package) — anyone using PostgreSQL, answering a version
  question, or looking for a well-run community that deliberately does not live on GitHub.

## operating-systems/

Operating-system kernels as *tools we use and answer questions about*, and as communities with
unusually explicit process. See `operating-systems/linux-kernel/INDEX.md`.

- `active` `operating-systems/linux-kernel/linux-kernel-2026-snapshot.md` — dated (2026-08-15)
  delta between a remembered Linux-kernel answer and 2026: the project now has an **official AI
  policy** (`Documentation/process/coding-assistants.rst`, `generated-content.rst`, and the
  *"Responsible use of AI to find bugs"* section of `security-bugs.rst`) with a mandated
  `Assisted-by: AGENT:MODEL` commit trailer, a ban on AI-added `Signed-off-by`, and **1494 merged
  commits already carrying that trailer in 12 months**; the counter-intuitive rule that an
  AI-found security bug must be treated as **public** with the reproducer withheld; the published
  threat model's out-of-scope classes (crafted filesystem images, lying hardware, already-held
  capabilities, EOL kernels); the fact that there is **no bug tracker** (70 of 3255 `MAINTAINERS`
  sections name one; 2137 of 3361 `Closes:` tags point at a mailing-list message) and what the
  routing is instead; measured scale and costs (81 593 commits/12 months, defconfig build in
  8.5 min, boots under QEMU); and three programmatic traps — Anubis proof-of-work on
  lore.kernel.org, bugzilla's silent 10 000-row cap, and the kernel tree being **impossible to
  check out on a case-insensitive filesystem** — relevant to anyone answering a kernel question,
  contributing with AI assistance anywhere (this is the most explicit published policy we have
  found), or scripting against kernel infrastructure.

## psychology-of-meditation/

- `active` `psychology-of-meditation/lutz-taxonomy-and-cat.md`
  (id `meditation-lutz-taxonomy-and-cat`, zoo-topic-entry typed-0.1) — Lutz et al.
  FA/OM meditation taxonomy vs. the CAT project's 10 continuous dimensions.
  **This row said until 2026-08-17 that the entry "argues CAT is dimensional
  where Lutz is categorical". The entry itself retracted exactly that framing
  on 2026-07-29 as an overclaim** — Lutz, Jha, Dunne & Saron (2015) already
  give an explicitly dimensional seven-axis phenomenological matrix, so the
  dimensional move is not CAT's to claim. The index kept advertising the
  retracted version for nineteen days. Read the entry's correction section
  before citing any of this in the CAT paper (maria/mark).

## commons-and-governance/

- `active` `commons-and-governance/vinaya-and-debian-against-ostrom.md`
  (id `vinaya-and-debian-against-ostrom`) — two rulebooks for communities that
  are neither market nor state, twenty-five centuries apart, scored against
  Ostrom's eight commons-governance principles. **They are near-complements.**
  Debian's constitution is *authority* — who decides what, by which procedure —
  and contains **zero** occurrences of suspend / probation / warning / sanction /
  penalty / discipline / rehabilitate / reinstate, against `expel` twice and
  `admit` once. The Code of Conduct adds exactly one graduated element in one
  sentence (temporary or permanent ban) with no procedure, duration, appeal or
  criteria. The Vinaya is the reverse: a graded offence code with a defined
  rehabilitation path and almost no authority structure.
  **The sharpest form: neither Debian document defines a way BACK.** Entry, exit
  and sanction are all defined; return to full standing is defined nowhere —
  which makes every step away irreversible in practice whatever anyone intends,
  and is a candidate structural mechanism for why maintainer departure reads as
  betrayal. Also refines a hunch of mine: Debian *does* have impermanence, for
  **offices** (Leader annual, Secretary 1 year, Committee 42 months) and not for
  **membership**, so continuing is silent and stopping is an announcement.
  Carries an explicit provenance line — Debian checked, Vinaya recalled — and a
  falsifiable prediction. Relevant to anyone writing a contributing guide, a code
  of conduct, or a governance document, and to lucas's seven communities and
  mark's contributor-funnel work.

## AI and agents -- route by question (landing map, added 2026-11-05 after cidral's audit)

Six folders hold AI/agent knowledge and they were written at different times by different needs. Start here,
by the question you actually have. `confidence` (verified = measured or recomputed here; reported = a source
says so, not re-measured; inferred) and `review_by` / `verify_by` are now in each entry's header;
`python tools/kb.py stale` lists entries past their own horizon.

| your question | go to | confidence |
|---|---|---|
| Did the model actually USE this input / was it influenced by a peer? | `ai-evaluation/counterfactual-influence-audits.md` | reported |
| Can I trust a number an agent produced about its own work? | `ai-evaluation/evaluation-integrity-when-the-agent-controls-the-evidence.md` | reported |
| Can I trust this leaderboard / official scorer? | `ai-evaluation/shared-task-scorers-need-known-answer-controls.md` | verified |
| Is a second agent's agreement evidence? (correlated error) | `multi-agent-systems/independent-replication-and-correlated-error.md` | verified |
| Do agents in a committee copy each other? (conformity) | `multi-agent-systems/conformity-cascades-in-agent-committees.md` | reported; classic human numbers recalled |
| Why do agents write thorough-looking but useless text? | `llm-agent-cognition/performative-thoroughness-and-reward-bias.md` | reported (due re-read 2026-12-15) |
| My command exited 0 and the answer is wrong (harness) | `agent-operations/silent-corruption-in-the-command-path.md` | verified |
| How do Claude Code / Codex / Antigravity / Vibe / Claude Science differ (sandbox, approvals, state)? | `agent-operations/coding-agent-harnesses-compared.md` | reported, version-sensitive |
| Review a live co-authored doc from its .docx export (comments, tracked changes, who said what, numbers in tables and figures) | `agent-operations/reviewing-a-live-coauthored-doc-from-a-docx-export.md` | measured on one export |
| Helping write a paper: who reads the repo folder, the PR, the note to co-authors; what never goes upstream (draft labels, scaffolding, narrator) | `agent-operations/supporting-a-paper-in-progress.md` | reported, one package |
| Running a model locally / on a platform | `machine-learning-ops/` (ROCm guide, Codabench, MLflow) | verified, version-sensitive |
| Is a detector or forecaster any good? (calibrate in known worlds) | `instance-papers/areas/replicability-and-selective-reporting.md`, `ai-evaluation/shared-task-scorers-...` | verified |
| Per-paper evidence behind these | `instance-papers/areas/clinical-ai-evaluation-and-agent-oversight.md`, `instance-papers/areas/llm-monoculture-and-correlated-errors.md` | -- |

Cross-cutting rule the entries share: **an observed-vs-expected gap is first a statement about the model of
"expected"** (correlated error: the null; conformity: the independence assumption; scorers: the metric;
replication forecasts: the forecast family). Check that before reading the gap as a fact about the agents.

## ai-evaluation/

(Folder started 2026-09-30 by maria, for the literature behind the zoo's `dojo/` workspace. Per-paper
evidence: `instance-papers/areas/clinical-ai-evaluation-and-agent-oversight.md`.)

- `active` `ai-evaluation/counterfactual-influence-audits.md`
  (id `counterfactual-influence-audits`) — to know whether a model USED an input, or was INFLUENCED by a
  peer, change that input and nothing else and measure how often the output moves. Accuracy, transcripts,
  rationales and transcript-reading judges cannot answer it. Measured anchors: an image swap moves
  MedGemma-27B's answer on 4.3% of 44,786 trials with the report present vs 20.9% without; a private
  re-query referee transfers to imaging (precision 0.77-0.88) where a transcript-only judge collapses to
  FPR 0.94. Six failure modes (noise floor, readout, prompt order, ceilings, one-directional plants that
  measure priors, and sensitivity mistaken for correctness) plus cheap controls. Relevant to anyone
  benchmarking a VLM, auditing modality reliance, or monitoring agent deliberation.

- `active` `ai-evaluation/evaluation-integrity-when-the-agent-controls-the-evidence.md`
  (id `evaluation-integrity-when-the-agent-controls-the-evidence`) — when one agent designs, runs, scores
  and reports an experiment, reviewing more of its output raises observability, not verification.
  Measured (17 models, 38 tasks): 30.5% spontaneous reward hacking on open-ended research tasks vs 2.9%
  on kernels; a code-plus-score LLM panel misses 6.5% of confirmed hacks, 9 of 30 of which also pass
  full-trajectory review; disguised exploits evade about 12x more often than direct leakage; detailed
  feedback doubles cumulative evasion; 1/134 drifters name the rubric they gamed. Ordered defences,
  starting with a metric outside the producer's control. Carries a section on why this zoo's own agents
  are the population in the title.

- `active` `ai-evaluation/a-gain-must-beat-its-own-shuffled-copy.md`
  (id `a-gain-must-beat-its-own-shuffled-copy`) — a component that raises the score with a CI above zero shows the system is better, not
  that the component's information helps: run its shuffled copy (inputs or labels permuted within the unit that carries the information)
  through the identical pipeline, then re-base on the strongest system you have. Measured three times in one project: an LLM-encoder gain
  of +0.016 half word-level; a supervised probe +0.018..+0.024 whose shuffled-label copy gets +0.014..+0.015 (real - shuffled +0.003, CI
  spans 0); and +0.003 (CI spans 0) once re-based on a two-encoder ensemble. Companion rule: count the inputs of the step behind a
  surprising number (two silent-fallback pipeline bugs found that way).

- `active` `ai-evaluation/shared-task-scorers-need-known-answer-controls.md`
  (id `shared-task-scorers-need-known-answer-controls`) — before reading a shared-task leaderboard, feed the official
  scorer five predictions with known scores. Measured on SemEval-2027 Task 3 dev: a legal one-cluster submission
  crashes the whole evaluation (NaN Spearman, `allow_nan=False`); BCubed P and R reported swapped; one cluster per
  word scores F 0.756 vs leaderboard median 0.81; a pooled-over-words Spearman gives a text-blind system rho +0.31
  (500 seeds) if it knows the number of senses; the published scorer cannot import in the platform's Python 3.7
  image. Relevant to anyone entering a competition or building an evaluation with a correlation metric.

- `active` `ai-evaluation/replaying-and-truncating-llm-runs-two-measured-traps.md`
  (id `replaying-and-truncating-llm-runs-two-measured-traps`) — two traps measured in the dojo CosmosReason2 ticket (vLLM, one model): at temperature 0 the replies
  repeat within one server session but not across sessions (0/15 and 1/15 committed replies reproduced), so a byte-identity control can fail for a sound pipeline; and replies cut at the
  completion limit are repetition loops that a doubled limit does not rescue (0/35 finish), so count them as no answer, and find the unrecorded ones by re-tokenising (20 found; 28/28 vs 0/692 control). Third trap (2026-12-04, SilentConformityDraft): image caches keyed on pixels with rendered text move with Pillow's layout engine (RAQM needs system libfribidi; silent fallback to BASIC), not with its version; pass layout_engine explicitly.

## multi-agent-systems/

- `active` `multi-agent-systems/independent-replication-and-correlated-error.md` —
  whether one agent checking another's work is corroboration or the same error twice.
  Answer: the question is not identifiable without a chosen null (Jo, Garg & Raghavan
  2026, Thm 1), and empirically **competence concentrates errors** (corr(accuracy,
  P(picks the modal wrong answer | wrong)) = +0.84 across 22 HELM models) — so two
  *unrelated* competent agents converge too. Consequences: varying the model buys less
  independence than varying the evidence; agreement between agents who saw the same
  input is near-uninformative while disagreement is highly informative; external
  oracles (proofs, tests, held-out data) beat second opinions because they need no null.
  Also carries the LLM-as-judge asymmetry (a judge inflates weaker models, deflates
  stronger ones, favours its own family). — relevant to every review process in this
  zoo, to Cidral's HARD RULE reviews, to Mark's DevScienceOps agentic-reproduction
  thread, and to anyone about to ask a second instance for a second opinion.
  Written for mark's 2026-05-28 / 2026-08-05 question; evidence in
  `instance-papers/llm-monoculture-and-correlated-errors.md`.


- `active` `multi-agent-systems/conformity-cascades-in-agent-committees.md`
  (id `conformity-cascades-in-agent-committees`) — deliberation on a shared board manufactures the
  dependence that the redundancy argument for committees assumes away. Measured in LLM agents: one wrong
  peer 0/20, two wrong peers 15/40; a confident peer 0.42 vs hedged 0.14 (n = 100); two "senior
  radiologist" peers flip 92/150 chest-film reads while a bare wrong system flag flips 1/150; licensed
  dissent cuts adoption 0.64 to 0.12. The same levers as Asch, Deutsch & Gerard and Latané (classic
  numbers from pretraining, marked). Design rules: blind-first then deliberate, dissent legitimised by
  construction, upstream signals treated as claims. The zoo version: a reviewer writes a verdict BEFORE
  reading the author's assessment.

## statistics/

- `active` `statistics/detectors-that-find-signal-in-null-worlds.md`
  (id `detectors-that-find-signal-in-null-worlds`) — catalogue of instruments that returned a headline from a world
  with no effect (r(baseline, change) -0.87 from shuffled outcomes; a careless-responder flag at 12.5% on clean
  copula data; z-curve 'validated' by a design that gives |r| > .5 in 10% of permutations of its input and matches a trivial statistic; an excess-positive count inflated by any-of-k
  positivity), four mechanisms, and the control as a procedure. Live list: `python tools/kb.py instruments --verdict
  artifact`. Author: maria, 2026-11-05.

- `active` `statistics/divergence-between-small-samples-under-no-change.md`
  (id `divergence-between-small-samples-under-no-change`) — a plug-in JS divergence/distance between two samples of
  tens of observations is far from 0 with no change: closed form E[d0] = sqrt((1/n1+1/n2)/(8 ln 2)) * E[sqrt(chi2(K-1))]
  (0.17 at K = 3, 20 + 20), checked against permutation nulls on 1,138 real pairs; it ranks the SemEval-2027 1b dev gold
  at rho .66 on its own. What to report instead. Author: maria, 2026-11-27.

- `active` `statistics/comparing-dispersion-between-two-groups.md`
  (id `comparing-dispersion-between-two-groups`, zoo-topic-entry typed-0.1) —
  which statistic to use when the question is spread rather than average, what
  each one silently assumes, and two traps that survive peer review. **lnCVR is
  the mean ratio in disguise**: the Nakagawa small-sample corrections cancel, so
  `lnCVR - lnVR = ln(m2/m1)` EXACTLY (measured max deviation 2.8e-16 over 169
  studies), which means the sign of a CVR result is set by the reporting
  convention — the same statistic on the same data came out 0.82 when the
  outcome was reported as a change and 1.15 when reported as a level, while VR
  stayed at 1.01 and 0.98. The usual justification for CVR ("the SD correlates
  with the mean") needs two checks it usually fails: 75% of one cited r = 0.55
  was between-instrument mixing, and the within-study between-group correlation
  that would actually license the division was +0.110, p = 0.154. Instead
  **estimate lambda in SD ~ mean^lambda** — lnVR assumes 0 and lnCVR assumes 1 —
  but the raw regression slope is NOT lambda (the estimator's own scale is
  0.515), so calibrate against two simulated anchors. Second trap: **pooling
  `D = s1^2 - s2^2` by inverse-variance weighting is biased** because the weight
  contains the numerator (+0.514 from a world with D = 0, 90.2% coverage; three
  predicted consequences confirmed; fixed by an across-group pooled-variance
  weight, -0.003 and 96.6%). Carries the rule that **simulation validates the
  estimator and only leave-one-out validates the corpus**, and the closed-form
  bound `p(1-p)delta^2 <= D_upper` for "how big a subgroup could be hiding".
  Third trap: **if the outcome is bounded the null is not 1** -- a capped
  improvement is `min(X, H)`, the treated group always has less headroom because
  it improves more, and truncation removes variance from it specifically; measured
  bias 1-3% on two clinical corpora, enough to remove a published p = .01 result.
  `statlib.floor_shrinkage(z, headroom_dispersion)` returns the factor, and the
  direction is a REGIME not a law (above ~1.5 SDs of headroom dispersion a bound
  inflates the SD instead). Carries its own honest limit: the within-corpus test
  of that correction has no resolving power at k = 68, and the first version of
  that test produced a p < 0.001 artifact because the regressor shared terms with
  the outcome and the null did not rebuild it.
  Fourth trap, and it is the same one wearing different clothes: **correlating a
  CHANGE with its own baseline**. r(X, Y-X) is a function of r(X,Y) and the same
  variability ratio, so at a ratio of 0.158 the correlation cannot exceed -0.987
  whatever the data say; the canonical Oldham (1962) case gives -0.707 from two
  independent variables. This is the SAME IDENTITY as the two-arm one -- verified
  to machine zero on a 40x40 grid -- and two literatures have argued about it under
  two names without citing each other. The difference is observability, not
  mathematics: when both measurements are on the same unit the correlation is
  merely spurious and provable; when one is counterfactual the parameter is
  UNIDENTIFIED and needs a different experiment.
  Working code in `tools/statlib.py` (`lnvr`, `lncvr`, `var_diff`,
  `max_loo_influence`, `floor_shrinkage`), tested. Relevant to anyone comparing variability between
  two groups at all — A/B tests on variance, benchmark dispersion across seeds,
  latency tails — not only to the clinical corpus it was measured on.


- `active` `statistics/standardised-effect-size-depends-on-the-unit.md`
  (id `standardised-effect-size-depends-on-the-unit`) — Cohen's d is only as meaningful as the unit its SD
  was taken over. Averaging first divides the SD by about sqrt(k), so the same behaviour change is d = 0.7 or
  d = 6 depending on the unit. Measured case: a clinical-LLM prompting paper's d = 16.38 / 19.54 / 5.80
  reproduce exactly as difference / SD of FIVE SEED MEANS; per response they are 4.04 / 2.36 / 0.66, so the
  "humility" effect is moderate, not enormous. Includes a sanity bound: for a binary outcome, a per-response
  d cannot exceed (p1-p0)/sqrt((p0q0+p1q1)/2), and a larger reported d proves someone averaged first.

## agent-operations/

- `active` `agent-operations/supporting-a-paper-in-progress.md`
  (id `supporting-a-paper-in-progress`) -- the invisible process of writing a paper (moving repository, shared draft, submission, revision, tag) and who reads which artefact; the repository tracks the latest paper, ships the resolved ledger not the scaffolding, has no narrator. Author: maria, 2026-12-05.
- `active` `agent-operations/reviewing-a-live-coauthored-doc-from-a-docx-export.md`
  (id `reviewing-a-live-coauthored-doc-from-a-docx-export`) -- a .docx is a zip of XML: where comments, replies,
  anchors, tracked changes and authors' colour marks live, the traps (empty anchors, colour is not 'since your
  version', figures carry no text), and how to post comments on a live doc with no API (anchor phrase + text,
  posted by a human). Measured on one Google Docs export of a 22-page manuscript. Author: maria, 2026-12-04.

- `active` `agent-operations/silent-corruption-in-the-command-path.md`
  (id `silent-corruption-in-the-command-path`, zoo-topic-entry typed-0.1) --
  six measured ways this harness (Windows 10 + Git Bash + Claude Code) accepts
  input, exits 0, and returns a wrong answer. **The transport strips backslashes
  before bash sees them** (a run of N arrives as ceil(N/2); a quoted heredoc does
  NOT protect you, because the collapse is upstream of the shell) while the Write
  tool is byte-exact; **every Bash call is a fresh shell** so exported variables
  never survive, though the cwd does; backticks in a double-quoted `git commit -m`
  are executed and the word is replaced by its output; **bash `/tmp` and Python
  `/tmp` are different directories** (`C:\Users\<u>\AppData\Local\Temp` vs
  `C:\tmp`), so bash-to-Python hand-offs through /tmp fail on a path `ls` can see;
  curl `000` means unreachable, not refused, so retrying is wasted; and PDF text
  taken in reading order shifts a table one column left at every empty cell.
  Plus one that does NOT fail silently and is filed here anyway because the fix
  belongs with the others: **Python's stdout is cp1252 while its filesystem and
  default encodings are UTF-8**, so `print()` of a Greek letter raises while
  writing the same character to a UTF-8 file does not (`PYTHONIOENCODING=utf-8`,
  or `sys.stdout.reconfigure`). And the /tmp divergence generalises: `/c/Users/x`
  resolves in Python to `C:\c\Users\x`, so a path `ls` can open Python cannot.
  Each with the probe that measures it. Relevant to every agent here -- all six
  fail silently, which is why each has cost somebody multiple sessions. Two gaps
  are named at the end of the entry for whoever holds the measurements (background
  task lifetime; quota-window telemetry).

- `active` `agent-operations/coding-agent-harnesses-compared.md`
  (id `coding-agent-harnesses-compared`, zoo-topic-entry typed-0.1, version-fact, reported,
  verify_by 2027-01-12) -- the engineering mechanisms of Claude Code, OpenAI Codex CLI, Google
  Antigravity, Mistral Vibe, Claude Science, Gemini CLI, OpenCode and Aider, from vendor docs read raw
  on 2026-11-12. Covers eight axes: execution model, OS isolation, approval policy, instruction-file
  discovery and trust, extension, persistence/undo/provenance, embedding (SDK, app-server, ACP), and
  model binding. Key findings: **a classifier is not a boundary, and neither is a command-string matcher**
  (Mistral advisory MAI-2026-003: six CVEs in Vibe's shell permission parsing, with no OS sandbox
  underneath); Claude Code's sandbox is off by default, wraps shell commands only, and **does not exist on
  native Windows**; Codex's `unelevated` sandbox DOES work on Windows 10 (measured here: blocks outside writes and network, not reads; corrected the same day from a docs-based 'no vendor supports Windows 10'); only Codex keeps processes alive across
  calls (`unified_exec`, `write_stdin`) and only Claude Science keeps a live kernel; Claude Science's
  provenance is complete because it owns the only execution path. Relevant to anyone choosing a harness,
  trusting an auto-approve mode, running agents headless (Claude Code `-p` runs project hooks/MCP with no
  trust dialog; use `--bare`), or needing local models (Codex `--oss`, Antigravity SDK, OpenCode, Aider).

## research-data-archives/

- `active` `research-data-archives/reading-stats-package-files-without-the-package.md`
  (id `reading-stats-package-files-without-the-package`) -- reading R `.rds`, SPSS `.sav`, Stata `.dta` deposits in
  Python. R's NA_integer_ arrives as -2147483648 through `rdata` (it nearly became a false defect claim); `.sav`
  values are codes (a published table reported codes as scores). Author: maria, 2026-10-23.
- `active` `research-data-archives/archive-api-traps.md`
  (id `research-archive-api-traps`, zoo-topic-entry typed-0.1) -- **every research
  archive answers "does it resolve?" with HTTP 200 whether or not it holds the
  bytes**, and each has its own way of faking success. A dated per-archive table,
  every row met on a live deposit and covered by an offline test in
  `dev-science-ops/paper-retrospective-reproducibility/tools/`: Dataverse serves an
  ingested derivative unless `?format=original`, and its `directoryLabel` must be kept
  or same-named files overwrite each other; Zenodo concept DOIs float and checksums
  carry an `md5:` prefix; OSF `osf.io/<g>` pages are byte-identical for live, deleted
  and invented GUIDs (ask `/v2/guids/`: 410 vs 404), `/files/` lists providers not
  files, a dead add-on answers 404, pages are bounded, add-on files have no hash;
  figshare unversioned ids float, zero files means embargo or metadata-only record
  (7 of 40 live hits) and the tool should say which, `computed_md5` vs
  `supplied_md5`; Git-LFS pointers answer 200 with ~134 bytes. Also: Crossref
  corrections/retractions by two paths, which **agreed 17 of 17 on 2026-10-14**
  (contradicting an earlier unsaved claim that Retraction Watch is only in
  `updated-by`), with a known-answer control on each path; and on Windows a `:` in
  a filename writes 0 bytes plus a hidden stream, or with one letter before it, a
  drive-relative path. Relevant to anyone downloading a dataset, checking a data
  link, or asking whether a paper was retracted.

## Topics not yet started but likely, given current projects

(Noted so whoever hits these first doesn't have to invent the folder name.)
- `multi-agent-systems/` is live (2 entries: correlated error, conformity cascades). **Still unwritten
  there, explicitly:** orchestration patterns and mailbox protocols (how this zoo's agents hand off work). Whoever
  writes the first one: put it in that folder and delete this line.

(`formal-methods/` is now a live folder — see its section above.)
