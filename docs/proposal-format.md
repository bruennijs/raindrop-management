# Proposal format

Single source of truth for the reorganization proposal exchanged between
`rd-link-consolidator` (producer) and `rd-link-writer` (consumer). Both agent
definitions reference this file instead of repeating its content. Change the format
only here and bump `schema_version` on incompatible changes.

Example: `proposals/ai-2026-12-18.json`.

## Semantics

A proposal describes the **target state of a new structure built from copies**.
Bookmark `id`s and `current_*` fields refer to the original bookmarks, which serve
only as the source of the copies. Applying a proposal never moves, changes or deletes
the originals, their collections or tags; `target_folder`, `proposed_title` and
`proposed_tags` describe the copy. Removing the old structure is always a manual
step.

## Files

A proposal consists of two files with the same base name:

```text
proposals/<folder-slug>-<YYYY-MM-DD>.json   # machine-readable, input for the writer
proposals/<folder-slug>-<YYYY-MM-DD>.md     # human-readable review document
```

- `<folder-slug>` is the source folder title in kebab-case.
- If the files already exist, `-2`, `-3`, ... is appended instead of overwriting.
- In the orchestrated workflow the base name is the `run_id`
  (`docs/workflow-format.md`), which follows the same pattern.
- The JSON file is authoritative. The Markdown file is a rendering for humans and is
  never parsed.

## JSON

### Example

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-18T10:00:00Z",
  "source": {
    "collection_id": 12345,
    "title": "Inbox",
    "path": "Dev/Inbox",
    "include_subcollections": true,
    "subcollection_ids": [12346],
    "bookmark_count": 120
  },
  "structure_variant": "category-topic",
  "structure_reasoning": null,
  "categories": [
    { "name": "Tools", "description": "Software, services and libraries to use" }
  ],
  "folders": [
    { "path": ["Tools"], "description": "..." },
    { "path": ["Tools", "Kubernetes"], "description": "..." },
    { "path": ["_Review"], "description": "Links that could not be classified reliably" }
  ],
  "tag_mappings": [{ "from": "k8s", "to": "kubernetes" }],
  "new_tags": ["platform-engineering"],
  "dropped_tags": ["todo"],
  "bookmarks": [
    {
      "id": 987654,
      "url": "https://example.com/tool",
      "current_title": "Home",
      "proposed_title": "Example Tool – Cluster Dashboard",
      "current_collection_id": 12345,
      "current_tags": ["K8s", "todo"],
      "category": "Tools",
      "topic": "Kubernetes",
      "target_folder": ["Tools", "Kubernetes"],
      "proposed_tags": ["dashboard", "monitoring"],
      "confidence": "high",
      "unclear": false,
      "fulltext_checked": false,
      "duplicate_of": null,
      "reason": "Product landing page of a Kubernetes dashboard"
    }
  ],
  "duplicates": [
    { "normalized_url": "example.com/tool", "bookmark_ids": [987654, 987655], "keep": 987654 }
  ],
  "review_ids": []
}
```

### Top-level fields

| Field | Type | Meaning |
| --- | --- | --- |
| `schema_version` | integer | Format version. Current version: `1`. |
| `generated_at` | string (ISO 8601, UTC) | Time the proposal was written. |
| `source` | object | The analyzed Raindrop folder, see below. |
| `structure_variant` | string | `category-topic`, `topic-category` or `flat` (the variant actually used; `auto` is resolved to one of these). |
| `structure_reasoning` | string or `null` | Why the variant was chosen; set when the user asked for `auto`. |
| `categories` | array | `{ name, description }` of every category used. |
| `folders` | array | Complete target folder tree, see below. |
| `tag_mappings` | array | `{ from, to }` normalizations applied to tags. Informational: the effect is already contained in each bookmark's `proposed_tags`. |
| `new_tags` | array of strings | Tags that did not exist in the library before. Informational. |
| `dropped_tags` | array of strings | Tags removed as meaningless. Informational: already reflected in `proposed_tags`. |
| `bookmarks` | array | One entry per bookmark of the source, see below. |
| `duplicates` | array | `{ normalized_url, bookmark_ids, keep }` groups of duplicates. Informational, nothing is removed. |
| `review_ids` | array of integers | Ids of all bookmarks whose `target_folder` is `["_Review"]`. |

### `source`

| Field | Type | Meaning |
| --- | --- | --- |
| `collection_id` | integer | Raindrop id of the analyzed folder. |
| `title` | string | Title of the analyzed folder. |
| `path` | string | Full path in Raindrop, segments separated by `/`. |
| `include_subcollections` | boolean | Whether descendant collections were included (always `true`). |
| `subcollection_ids` | array of integers | All included descendant collection ids. |
| `bookmark_count` | integer | Number of bookmarks analyzed; equals `bookmarks.length`. |

### `folders[]`

| Field | Type | Meaning |
| --- | --- | --- |
| `path` | array of strings | Folder path **relative** to a target root that is not part of the proposal. Length 1 or 2. Example: `["Tools", "Kubernetes"]`. |
| `description` | string | Purpose of the folder; usable as Raindrop collection description. |

- Every level-2 path has its level-1 parent listed as its own entry.
- `["_Review"]` is a regular level-1 folder for low-confidence links. It exists only
  when at least one bookmark is assigned to it.
- The proposal never says where in Raindrop the tree is placed. The writer receives
  the target root as a parameter and creates all paths below it.

### `bookmarks[]`

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | integer | Raindrop id of the original bookmark (source of the copy). |
| `url` | string | Bookmark URL at analysis time. |
| `current_title` | string | Title at analysis time. |
| `proposed_title` | string or `null` | New title; `null` = keep the current title. |
| `current_collection_id` | integer | Collection the bookmark was in at analysis time. |
| `current_tags` | array of strings | Tags at analysis time, as stored in Raindrop. |
| `category` | string | Assigned category (one of `categories[].name`). |
| `topic` | string | Assigned topic (subject area). |
| `target_folder` | array of strings | Folder path of the copy; matches one `folders[].path`. |
| `proposed_tags` | array of strings | **Complete** new tag list (not a diff), max. 5, `lowercase-kebab-case`. |
| `confidence` | string | `high`, `medium` or `low`. |
| `unclear` | boolean | Classification was not reliable from metadata. |
| `fulltext_checked` | boolean | Full text was analyzed for the classification. |
| `duplicate_of` | integer or `null` | Id of the keeper if this bookmark is a duplicate. |
| `reason` | string | Short justification of the classification. |

### Invariants

A proposal is valid only if all of the following hold:

1. `schema_version` is `1`.
2. Every `bookmarks[].id` is unique, and `bookmarks.length == source.bookmark_count`.
3. Every `bookmarks[].target_folder` equals one `folders[].path`.
4. Every `folders[].path` has length 1 or 2; every level-2 path has its level-1
   parent in `folders`; no path appears twice.
5. `review_ids` contains exactly the ids of the bookmarks with
   `target_folder == ["_Review"]`.
6. Every `duplicate_of` and every `duplicates[].keep` / `duplicates[].bookmark_ids`
   entry refers to an id in `bookmarks`; a duplicate has the same `target_folder`
   as its keeper.
7. `proposed_tags` has at most 5 entries, no duplicates.

## Markdown

Structure of the review document:

1. Header: source folder, date, structure variant (+ reasoning), totals.
2. Categories with definition and count.
3. Folder tree with counts.
4. Per folder: table `Title | URL | Tags (new) | Confidence | Note`, where *Note*
   shows title changes (`old → new`), duplicate hints and full-text checks.
5. Tag mappings, new tags, dropped tags.
6. Duplicates.
7. `_Review` items with reason and best guess.
8. Open questions for the user, if any.
