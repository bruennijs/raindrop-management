# raindrop-management
Manages/consolidates links in raindrop using agentic ai

## Workflow

Start with `/rd-reorg <folder> [structure]` (agent `rd-orchestrator`):

1. `rd-link-consolidator` drafts categories and a folder tree (`draft.json`) → you review (G1).
2. `rd-link-consolidator` writes the proposal (`<run_id>.json` / `.md`) → you approve or request changes (G2).
3. You choose the target folder (G3a), `rd-link-writer` plans the copies (`apply-plan.json`) → you confirm the write (G3).
4. `rd-link-writer` creates copies in the target folder and writes the apply log (G4).

All state lives in `proposals/<run_id>.*`; answers are recorded in
`proposals/<run_id>.decisions.json`, so a run can be resumed with
`/rd-reorg resume <run_id>`. Formats: `docs/workflow-format.md`,
`docs/proposal-format.md`.
