# Vault Framework

This is a template of my take on the Google [Open Knowledge Format]([open-knowledge-format/open-knowledge-format](https://github.com/open-knowledge-format/open-knowledge-format)) (OKF) and Karpathy's [llm wiki]([llm-wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)). Obsidian is my primary platform for reading and composing my notes; the goal of this system is to provide AI agents a framework for working along side my notes.

Below is an example of how a vault is expected to be organized. Beyond the root folders from the template - each subject of the vault should have it's own folder. This allows notes to be grouped by subject easily without over complicating the process. [inbox/](./inbox/) is a folder for quickly captures notes without worrying about immediate organization.

```
├── inbox/
│   └── frontmatter.md
├── templates/
├── project-name/
├── vault-guidelines/
│   ├── properties.md
│   ├── tags.md
│   └── writing.md
├── CONTRIBUTING.md
└── README.md
```

Agents working in the vault should start with [CONTRIBUTING.md](CONTRIBUTING.md). To recall context from an earlier session, scan the relevant subject folder and follow links from its notes. The [vault-guidelines](./vault-guidelines/) folder holds the detailed conventions.

Most of this template can be used as is. Files or file sections that should be updated to reflect the actual vault purposes will be set in {{double brackets}}. This section can be deleted.

# {{Vault Name}}

What is the primary purpose and audience of this vault?

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) as a starting point for the general rules. See [vault-guidelines/](./vault-guidelines/) for the complete set of rules and conventions.
