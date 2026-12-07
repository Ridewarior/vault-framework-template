---
tags:
  - resource
agent_edits: ask
---

# Tags

The `tags` property is the primary classification mechanism for notes in this vault. Obisidian provides many useful features using this special property.

A note's tags establish what kind of note it is, how it should be organized, and which conventions apply to it.

Tags can control:

- Required or permitted properties
- Folder placement
- Note structure and templates
- Lifecycle conventions
- Agent behavior and validation rules
- Search, filtering, and grouping

## Tag Tiers

Not every tag has the same level of importance. There are 3 tiers for classifications:

| **Tier** | **Name**    | **Purpose**                                                                   |
| -------- | ----------- | ----------------------------------------------------------------------------- |
| 1        | Structurual | Defines the note's primary identity and baseline requirements                 |
| 2        | Specialized | Refines a structural classification and may introduce additional requirements |
| 3        | Descriptive | Adds searchable context without changing the document's metadata contract     |

### Tier 1: Structural

Structural tags define what a document is, rather than it's topic(s).

Examples can include tags like `resource`, `research`, and `decision` classification family.

Structural classifications may define requirements for properties, file organization, document structure, and other conventions.

**Rules:**

- Every note must belong to **exactly one** structural classification family
- Structural classifications define the baseline rules for a document
- A structural classification may be represented by a standalone tag or a nested specialized tag
- Structural classifications must be registered in this document before use

For example - `resource` establishes the requirements shared by all resource notes, regardless of what sort of resource it is.

### Tier 2: Specialized

Specialized tags identify a specific sub-type of a structural classification.

Examples can be `decision/architecture` or `resource/project`.

**Rules:**

- Specialized tags inherit all rules defined by their parent classification
- Specialized tags may introduce additional requirements, but cannot override or remove inherited requirements
- When a specialized tag is used, the parent tag should not be repeated
- A note may have at most one specialized tag from its structural classification family
- Specialized tags must be registered before use

For example - `decision/architecture` inherits the requirements of `decision`.

### Tier 3: Descriptive

Descriptive tags provide additional context for search, filtering, and grouping.

Examples include project names, technical areas, and attributions.

**Rules:**

- Descriptive tags may be combined freely.
- Descriptive tags must never require additional properties
- Descriptive tags may define organizational conventions, such as directory placement.
- Descriptive tags must not change a document's structural identity or lifecycle requirements
- New descriptive tags may be introduced without prior registration, provided they follow established naming conventions
- Common descriptive tags should be documented in this standard to encourage consistent usage

For example - `description` literally provides a custom description of a note's contents.

### Nested Tags

Obsidian supports nested tags using `/` as a separator.

Example:

```yaml
tags:
  - work/bug
```

This represents a specialized classification within the `work` family

Obsidian supports searching parent tag hierarchies. A search for `tag:#work` includes notes tagged `work/bug`, `work/feature`, and other descendants.

Agents and validation tools must explicitly implement equivalent parent-tag matching.

**Nesting Conventions:**

- Nest tags only when one category is genuinely a subtype of another
- Prefer one level of nesting (`parent/child`)
- Introduce deeper nesting only when it provides a meaningful classification distinction
- Do not repeat parent tags when their specialized descendants are present
- Do not use nesting solely to group unrelated tags under a common prefix
- Nesting depth does not determine a tag's classification tier, its registered definition does

For example:

```md
# Correct
tags:
  - work/bug
  - project
  - feature_area
    
# Incorrect: Redundant parent classification
tags:
  - work
  - work/bug
  - project

# Incorrect: Unrelated categories nested together
tags:
  - project/feature_area
```

`project` and `feature_area` in this example represent different classification dimensions. The feature_area may be part of that particular project, however, the difference in the tags is one identifies a project, while the other is a functional area.

### Classification Precedence

When evaluating a note's tags, agents and validation tools must apply the following rules:

- Determine a note's structural classification
- Apply all baseline requirements associated with that classification
- Apply any additional requirements defined by its specialized tag
- Evaluate descriptive tags for applicable organizational rules
- Enforce all applicable rules together

A more specific classification adds requirements without removing requirements inherited from its parent

If multiple organizational rules conflict, agents must report the conflict rather than arbitrarily choosing one.

## Registered Tags

The following tags are recognized classifications in the vault.

Structural and specialized tags must be registered here before use. Descriptive tags are documented for consistency, but this list is not exhaustive for them.

### Structural & Specialized Classifications

| **Tag**                 | **Tier** | **Description**                                       |
| ----------------------- | -------- | ----------------------------------------------------- |
| `resource`              | 1        | Reference information such as guidelines, wikis, etc. |
| `research`              | 1        | Questions, findings, and sources                      |
| `meeting`               | 1        | Meeting notes                                         |
| `decision`              | 1        | A standing decision record                            |
| `decision/architecture` | 2        | An architectural standing decision record             |

### Descriptive Classifications

| Tag              | Category | Description                                       |
| ---------------- | -------- | ------------------------------------------------- |
| `thought-bubble` |          | Ideas still taking shape, wherever they are filed |

Descriptive tags may be added to any compatible structural classification.

### Naming Conventions

All tags must follow these naming rules:

- Use lowercase
- Use hyphens to separate words
- Use `/` to separate nested classifications
- Prefer short, recognizable terms
- Avoid synonyms that represent the same classification
- Do not create tags containing ticket IDs, dates, or other values that belong to properties

## Classification Rules

A tag may define one or more rules beyond its classification purpose.

Rules are divided into two categories.

**Metadata rules** define required properties and their permitted values.

**Organizational rules** define directory placement, document layout, templates, or other conventions.

These rule categories are independent of the classification tiers. For example, a Tier 3 descriptive tag may define a directory requirement without introducing any metadata requirements.


