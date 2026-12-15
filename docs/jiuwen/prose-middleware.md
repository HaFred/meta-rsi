# PROSE search middleware

PROSE preparation reads search selection from each input template. Set
`search.engine: shared` and optionally `search.policy: gepa` or `greedy` in
the short or longform template. An omitted shared policy resolves to `gepa`.
Install the pinned dependency with `requirements-middleware.txt` first.

```powershell
python -m pip install -r requirements-prose.txt -r requirements-middleware.txt
```

Add these fields to an existing search configuration (retain its budgets and
other settings):

```yaml
search:
  engine: shared
  policy: gepa   # or greedy
```

The dependency is the installed `omni-rsi` distribution at
`b088d9cb4b0146e0c5c163e3d4edb0b83d4590a4`. The adapter imports the real
`rsi.orchestrator.gepa` contract version 1: `Candidate`, `ScoreSchema`,
`SearchConfig`, `SearchSession`, `prepare_transition`, and `apply_transition`.
It verifies the normalized source digest of that core. There is no copied
policy implementation or sibling-repository import path.

The longform template's outer `search` controls longform optimization. Its
generated services YAML retains the legacy search defaults. The short
template's `search` controls short optimization, including when only short
uses the shared engine. `off`, `experience`, and `contrastive` remain
experience modes and are independent of search policy.

When either kind selects shared middleware, `experiment.json` freezes a
`search_engines` map for both `short` and `longform`. Shared entries include
the installed distribution version, contract version, reviewed source
revision, core digest, and resolved policy. Verification rejects dependency
drift before launching commands. Run manifests must match the frozen engine
and policy before their results can enter a paired summary.

Legacy templates retain schema version 2 and their existing experiment
identity shape without a `search_engines` field. They do not require the
optional middleware package. Shared execution still requires the pinned
GEPA version and the existing video and media dependencies. The four data
splits, isolated stores, budgets, and experience modes are preserved.

The harness retains proposal generation, evaluation, reflection and resource
budgets. Reflection sees train feedback only. A child must strictly improve
its complete, valid train comparison before full validation. GEPA admits
fully validated specialists; greedy additionally requires a strictly better
validation rank. Validation selects the incumbent; promotion gates changes
independently; Test reports held-out results. Longform keeps its frozen
calibration and configured search/report score selection. Invalid and partial
validation cannot become an incumbent. Exact ties keep the incumbent.
Merging is disabled, and component selection remains round robin.

Each shared run stores `search/state.json`, an fsynced
`search/events.jsonl`, and attempt records under `search/attempts/`. Core
transitions are prepared, journaled, applied, then checkpointed. Host state
records the component cursor, sampled cases, raw model replies, probes,
scores, cumulative active time, and logical metric reservations. Replay
reuses saved outputs before charging new work. An interrupted reserved case
can complete at the metric cap without another logical debit. Unfinished
experience stages retry without treating the failure fallback as a proposal.
Physical model and video calls retain their existing persistent budgets.
Completed resumes avoid service checks and budget changes. Shared sessions
cannot resume legacy GEPA checkpoints or change engine, policy, data, or
frozen evaluation identity.

The lifecycle remains: prepare and freeze experiment → calibrate/search →
validate/select → independent promotion → held-out Test → aligned README
and experiment summary. Search alone never promotes a champion. Candidate
JSON, round YAML, final harnesses, score provenance, and engine identity are
exported. Synthetic/injected evidence is excluded from publishable PROSE
comparisons.

Verification covers the installed pinned core, both search policies in short
and longform controllers, interrupted replay, promotion/Test, and completed
resume. The prepared PROSE longform lifecycle matrix covers all three
experience modes using deterministic CPU services; it proves control-flow functionality,
not real H3 generation quality or optimization gains. A real-service pilot is
still required to assess those outcomes.

```powershell
python -m pytest -q -p no:cacheprovider
```
