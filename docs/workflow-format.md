# Workflow format

Single source of truth for the file-based workflow between `rd-orchestrator`,
`rd-link-consolidator` and `rd-link-writer`. All three agent definitions reference
this file instead of repeating its content. The proposal itself is specified in
`docs/proposal-format.md`.

## Principles

- **Files are the only interface.** Agents communicate exclusively through the files
  of a run. A subagent's chat reply is a short receipt; it is never parsed for data.
- **Every step is restartable from files.** A subagent step must produce the same
  result in a fresh session as in a resumed one. It re-reads all inputs at the start
  of every step and never relies on conversation memory as the source of truth.
  Reusing a subagent session is only an optimization.
- **Single writer per file.** Each file has exactly one owner (see Files). Other
  agents only read it.
- **Subagents never talk to the user.** When a step needs a human decision, the
  subagent writes the questions into its output file and ends the step with
  `status: "needs_input"`. The orchestrator (or later a workflow engine) presents the
  questions to the user and records the answers in the decisions file.
- **No write to Raindrop without a recorded decision.** The writer only writes when
  the decisions file contains an answered write-gate decision (see Gates).

## Run

A run is one reorganization of one source folder, identified by a `run_id`:

```text
<folder-slug>-<YYYY-MM-DD>        # e.g. ai-2026-12-18
```

- `<folder-slug>` is the `folder` input in kebab-case (last path segment; for a
  numeric id: `collection-<id>`).
- If any file of that run id already exists in `proposals/` and the user starts a new
  run, append `-2`, `-3`, ... to the run id.
- The proposal of a run uses the run id as its base name, so the proposal file
  naming of `docs/proposal-format.md` is satisfied.

## Files

| File | Owner (only writer) | Content |
| --- | --- | --- |
| `proposals/<run_id>.decisions.json` | `rd-orchestrator` | Run state: inputs, artifact paths, sessions, all questions and answers. |
| `proposals/<run_id>.draft.json` | `rd-link-consolidator` | Step output `draft`: preliminary classification + questions. |
| `proposals/<run_id>.json` | `rd-link-consolidator` | The proposal (`docs/proposal-format.md`). |
| `proposals/<run_id>.md` | `rd-link-consolidator` | Review rendering of the proposal. |
| `proposals/<run_id>.apply-plan.json` | `rd-link-writer` | Step output `plan`: copy plan + questions. |
| `proposals/<run_id>.apply-<YYYY-MM-DD>.md` | `rd-link-writer` | Apply log of step `apply`. |

## Steps

Each step is one subagent invocation. The orchestrator passes `run_id` and `step` in
the prompt; everything else is read from files.

| Step | Agent | Reads | Writes | Ends with |
| --- | --- | --- | --- | --- |
| `draft` | `rd-link-consolidator` | decisions (`inputs.folder`, `inputs.structure`, answers of earlier `draft` attempts) | `draft.json` | `needs_input` (gate G1) or `failed` |
| `propose` | `rd-link-consolidator` | decisions, `draft.json` | proposal `.json` + `.md` | `ready` or `failed` |
| `revise` | `rd-link-consolidator` | decisions (latest G2 answer), proposal `.json`, `draft.json` | proposal `.json` + `.md` (updated in place) | `ready` or `failed` |
| `plan` | `rd-link-writer` | decisions (`inputs.target`, earlier `plan` answers), proposal `.json` | `apply-plan.json` | `needs_input` (gate G3) or `failed` |
| `apply` | `rd-link-writer` | decisions (G3 answers), `apply-plan.json`, proposal `.json` | apply log `.md` | `ready` or `failed` |

A step that ends with `needs_input` is re-run with the same `step` after the answers
were recorded (e.g. an ambiguous folder in `draft`, an ambiguous target in `plan`).
The step then continues from the answered state.

### Receipt (subagent chat reply)

At the end of every step the subagent replies with exactly this block and nothing
else of importance:

```text
run_id: <run_id>
step: <step>
status: needs_input | ready | failed
output: <path of the written file>
```

## Gates

| Gate | After step | Questions come from | Typical questions |
| --- | --- | --- | --- |
| G0 | start | orchestrator | `folder`, `structure` |
| G1 | `draft` | `draft.json` | ambiguous folder; approve/adjust categories and tree; full-text analysis for unclear links |
| G2 | `propose` / `revise` | orchestrator | approve proposal, request changes (free text), abort |
| G3a | G2 approved | orchestrator | `target` folder |
| G3 | `plan` | `apply-plan.json` | ambiguous/missing target; drift handling; write mode; duplicates |
| G4 | `apply` | orchestrator | none; final report only |

## Step output envelope

`draft.json` and `apply-plan.json` share this envelope:

```json
{
  "schema_version": 1,
  "run_id": "ai-2026-12-18",
  "step": "draft",
  "attempt": 1,
  "status": "needs_input",
  "generated_at": "2026-12-18T10:00:00Z",
  "summary": "Short Markdown summary for the user (what was found, what is asked).",
  "questions": [
    {
      "id": "draft.tree",
      "gate": "G1",
      "header": "Ordnerstruktur",
      "question": "Passen Kategorien und Ordnerbaum so?",
      "multiple": false,
      "allow_custom": true,
      "default": "approve",
      "options": [
        { "value": "approve", "label": "Freigeben", "description": "Baum wie im Entwurf übernehmen" },
        { "value": "adjust", "label": "Anpassen", "description": "Änderungen als Freitext angeben" }
      ]
    }
  ],
  "data": {}
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `schema_version` | integer | Current version: `1`. |
| `run_id`, `step` | string | Identify run and step. |
| `attempt` | integer | 1 for the first run of this step, incremented on every re-run. |
| `status` | string | `needs_input`, `ready` or `failed`. |
| `generated_at` | string (ISO 8601, UTC) | Time the file was written. |
| `summary` | string | Markdown for the user, in the user's language. |
| `questions` | array | Empty unless `status` is `needs_input`. |
| `error` | string or absent | Reason when `status` is `failed`. |
| `data` | object | Step-specific payload, see below. |

### `questions[]`

Designed to map 1:1 onto the OpenCode question tool and onto a form/wait node of a
workflow engine (e.g. n8n).

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | Stable id, unique within the run, `<step>.<name>` (e.g. `plan.write_mode`). Re-asking the same question on a re-run reuses the id. |
| `gate` | string | Gate id from the table above. |
| `header` | string | Very short label, max. 30 characters. |
| `question` | string | Complete question in the user's language. |
| `multiple` | boolean | Multiple options may be selected. |
| `allow_custom` | boolean | A free-text answer is meaningful. |
| `default` | string or `null` | `value` of the recommended option. |
| `options[]` | array | `{ value, label, description }`; `value` is machine-readable and stable, `label` has 1–5 words. |

### `data` of step `draft`

Contains everything the `propose` step needs without reloading the classification:

| Field | Meaning |
| --- | --- |
| `source` | As `source` in the proposal format. |
| `structure_variant`, `structure_reasoning` | As in the proposal format. |
| `categories[]` | `{ name, description, count }`. |
| `folders[]` | `{ path, description, count }`. |
| `tag_mappings[]` | Planned `{ from, to }`. |
| `duplicates[]` | As in the proposal format. |
| `bookmarks[]` | Preliminary classification per bookmark: `{ id, url, current_title, current_collection_id, current_tags, category, topic, target_folder, confidence, unclear, reason }`. |
| `unclear[]` | `{ id, title, url, reason, best_guess }`. |
| `candidates[]` | Only when the folder is ambiguous: `{ id, path }`; then the other fields may be empty. |

### `data` of step `plan`

Contains everything the `apply` step needs:

| Field | Meaning |
| --- | --- |
| `proposal` | Path of the proposal JSON and its `generated_at`. |
| `target` | `{ id, path }` of the resolved target, or `null` while unresolved. |
| `candidates[]` | Only when the target is ambiguous: `{ id, path }`. |
| `folders[]` | `{ path, action: "create" \| "reuse", collection_id, planned_copies }`. |
| `copies[]` | `{ original_id, link, title, proposed_title_used, tags, note, created, target_folder, duplicate_of }`. |
| `skipped[]` | `{ id, reason: "already_copied" \| "missing" \| "drift" \| "duplicate" }`. |
| `drift[]` | `{ id, changes: { field: { proposal, live } } }`. |
| `originals_snapshot[]` | `{ id, collection_id, title, tags }` as loaded, for the verification in `apply`. |

## Decisions file

```json
{
  "schema_version": 1,
  "run_id": "ai-2026-12-18",
  "created_at": "2026-12-18T09:55:00Z",
  "updated_at": "2026-12-18T10:05:00Z",
  "status": "waiting_for_input",
  "current_step": "draft",
  "inputs": { "folder": "software/ai", "structure": "auto", "target": null },
  "artifacts": {
    "draft": "proposals/ai-2026-12-18.draft.json",
    "proposal": null,
    "proposal_md": null,
    "apply_plan": null,
    "apply_log": null
  },
  "sessions": { "rd-link-consolidator": "ses_abc", "rd-link-writer": null },
  "decisions": [
    {
      "id": "draft.tree",
      "gate": "G1",
      "step": "draft",
      "attempt": 1,
      "source": "proposals/ai-2026-12-18.draft.json",
      "question": "Passen Kategorien und Ordnerbaum so?",
      "answer": { "values": ["adjust"], "custom": "Learning und Blog zusammenlegen" },
      "answered_by": "user",
      "answered_at": "2026-12-18T10:05:00Z",
      "channel": "opencode-question"
    }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `status` | `running`, `waiting_for_input`, `done`, `aborted`, `failed`. |
| `current_step` | Step that runs next or waits for input; `done` at the end. |
| `inputs` | `folder`, `structure` (G0) and `target` (G3a); `null` until known. |
| `artifacts` | Paths of all files of the run; `null` until written. |
| `sessions` | Last session id per subagent. Optional optimization; may be `null` or stale. |
| `decisions[]` | Append-only log of all questions and answers. |
| `decisions[].answer` | `values` = selected option `value`s; `custom` = free text or `null`. |
| `decisions[].channel` | Where the answer came from, e.g. `opencode-question`, `chat`, `n8n-form`. |

Rules for readers:

- The **latest** entry per `id` is authoritative (a re-asked question overrides older
  answers).
- An entry without `answered_at` is an open question.
- A subagent applies every answered decision relevant to its step and ignores the
  rest.

## Mapping to a workflow engine

The format is designed so that the orchestrator can later be replaced by a
distributed workflow engine (e.g. n8n, Temporal) without changing the subagents:

| This workflow | Workflow engine |
| --- | --- |
| Run / `run_id` | Workflow execution id |
| Step = subagent invocation with `run_id` + `step` | Activity / node executing the agent headless (fresh context) |
| `status: needs_input` + `questions[]` | Wait node / signal with a form rendered from `questions[]` |
| Recording answers in `decisions.json` | Form submission / signal payload written back to the file |
| `sessions` | Not needed; every step works with a fresh context |
