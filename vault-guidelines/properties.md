---
tags:
  - resource
agent_edits: ask
---

# Note properties

The table below provides a quick view of all of the properties in the vault. Further explanations and usage rules of these properties will be contained in this or other supporting notes.

| **Property**    | **Type** | **Requirement** |
| --------------- | -------- | --------------- |
| tags            | List     | Always          |
| agent_edits     | Text     | Always          |
| status          | Text     | Optional        |
| decision_status | Text     | Conditional     |
| description     | Text     | Optional        |

## tags

`tags` are a complex property type when used in Obsidian. See [tags](tags.md) for guidelines on this property.

## agent_edits

The `agent_edits` property is a Text enum style property. It's job is to provide a soft guideline to agents on which notes they can or cannot edit without explicit permission. The table below details the valid values and how their permission should be interpretted.

| `agent_edits` | Permission |
| --- | --- |
| `auto` or omitted | Follow the request. A recall question calls for reading. A request to maintain the note allows edits. |
| `ask` | Get the owner's permission before changing the note or this field. A direct request to edit this note grants permission for that change. A general cleanup still requires asking. |
| `always` | An agent may edit the note as it works. This suits working notes an agent creates for its own handoff. |

## status

A `status` property can live on any note, however, it will most typically live on notes related to work or projects whose items have a clear definition of "done".

| `status`            | Meaning                                                              |
| ------------------- | -------------------------------------------------------------------- |
| `active` or omitted | The note is still a work in progress or the content isn't finalized. |
| `done`              | The note is complete and shouldn't receive any further changes       |
| `abandoned`         | The note was left incomplete on purpose.                             |

## decision_status

Standing decision records also carry `decision_status`. These follow the typical MADR style statuses. Any decision note **must** have this property.

| Value | Meaning |
| --- | --- |
| `proposed` | The question is open. |
| `accepted` | The owner adopted the decision for its stated scope. |
| `rejected` | The owner declined the proposal. Keep the reason. |
| `deprecated` | The owner retired an accepted decision without replacing it. |
| `superseded` | A newer decision replaces this one. Link the two records. |
