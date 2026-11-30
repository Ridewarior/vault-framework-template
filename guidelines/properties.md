# Note properties

Use YAML frontmatter on structured notes. Include a nonempty list of lowercase `tags` and a short `description`. Quick inbox captures and thought bubbles can omit these fields. These requirements apply to knowledge notes only.

```yaml
---
tags:
  - resource
description: How the backup rotation works and where its settings live.
---
```

Use an optional `title` for a display name. Use `YYYY-MM-DD` for known dates. Preserve `date_created` when moving a note. If the note tracks `date_updated`, update it when the text changes.

## Editing permissions

| `agent_edits` | Permission |
| --- | --- |
| `auto` or omitted | Follow the request. A recall question calls for reading. A request to maintain the note allows edits. |
| `ask` | Get the owner's permission before changing the note or this field. A direct request to edit this note grants permission for that change. A general cleanup still requires asking. |
| `always` | An agent may edit the note as it works. This suits working notes an agent creates for its own handoff. |

## Status

An omitted `status` means `active`. Use `done` when the planned work is complete or `abandoned` when you stop pursuing it.

Standing decision records also carry `decision_status`.

| Value | Meaning |
| --- | --- |
| `proposed` | The question is open. |
| `accepted` | The owner adopted the decision for its stated scope. |
| `rejected` | The owner declined the proposal. Keep the reason. |
| `deprecated` | The owner retired an accepted decision without replacing it. |
| `superseded` | A newer decision replaces this one. Link the two records. |
