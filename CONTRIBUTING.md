---
agent_edits: ask
tags:
  - resource
---

# Contributing

The rules and conventions covered here are not all encompassing. Full documentation lives in the [vault-guidelines/](./vault-guidelines/) folder.

{{describe what type of vault this is, what's it's purpose, and how the content should be treated as well as any other important call outs}}.

## Organization Rules

Every note should be grouped by subject. Every unique subject should have it's own subject folder at the root level of the vault. The following folders are part of the framework and carry guidance across all subjects in the vault: `inbox`, `templates`, and `vault-guidelines`. There are also two special folders, the `attachments` and `decisions`.

`inbox/` is the default folder new notes can be put in when subject or organization is uncertain or can wait. Notes shouldn't live in the inbox and should be sorted or deleted quickly to avoid a full and stale inbox.

`templates/` contains obsidian template files for common note types. All templates will be suffixed with `-template` so files utilizing the same name as the template don't get mixed up.

`vault-guidelines` as mentioned, holds the remaining rules and conventions that should be followed when working across any subject within the vault. These guidelines can be layered meaning each subject can over-rule or extend any existing rule/convention or add new ones. Subject specific guidelines **MUST** exist in a sub-folder in the `vault-guidelines` folder and the name **MUST** match the one of the root folder (e.g. `agent-files/` would have `vault-guidelines/agent-files/organization.md`).

The special `attachments` folder contains anything that's used as an attachment in a note, images, audio, video, supporting files, etc. The special trait of this folder is that these will be created as a sub-folder nearest to the note where the attachment is used.

`decisions`, similar to the attachments folder, can live as a sub-folder within each subject. It's purpose is to keep standing decisions for anything regarding the subject. A root level folder can also be created for decisions impacting the entire vault. Every new decision should preserve the original scope and reasoning when a ruling changes, and link a replacement and its predecessor in both directions.

### Nested Folders

Folder nesting should not go deeper than 3 or 4 levels. Additional nesting is *allowed*, however, it should only be done when there is enough notes of a specific sub-type that it makes sense to nest further. When possible, substitute additional folder nesting by using `tags` to categorize further.

## Naming

File and folder names **must use lowercase**. Folders **use kebab-case** (e.g. `vault-guidelines`) while file names **use spaces** as separators. Dashes may be used for file names that are naturally separated by dashes.

Names should aim to be as concise as possible. Aim to use the least amount of words as possible without losing context.

## Notes

Notes should be created within the folder that is associated with their **subject**. Always respect subject level rulings on note placement if any exist.

Notes created via templates may retain the same file name as the template (without the dashes and suffix). This can be common for "sub-doc" style notes that play supporting roles more than they serve as independent notes.

### Frontmatter Properties

Notes in the vault should have use YAML frontmatter so that they can have **properties** set for classification. Notes in `inbox/` should be the only exception to this rule, as those should always be notes in progress and awaiting classification.

```yaml
---
tags:
  - resource
description: How the backup rotation works and where its settings live.
```

In Obsidian, **properties** can provide additional benefits by enabling some features such as advanced searching, filtering, sorting, special views in bases, etc.

New properties **must** be documented in the guidelines before they are used in the vault. Subject specific properties are allowed and will live in a guidelines sub-folder for the subject. See [properties](vault-guidelines/properties.md) for more info.

### Writing Practices

For guidelines on style, tone, links, and other writing conventions - refer to the [writing](vault-guidelines/writing.md) guidelines.