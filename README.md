# codemirror6-skill

A Claude Code skill for building, configuring, and extending [CodeMirror 6](https://codemirror.net/) editors.

Provides the full CodeMirror 6 documentation — system guide, API reference for all core packages, 24 examples with inline code, migration guide, and community package catalog — organized as markdown for Claude to reference when working with CM6.

## Install

### Personal (all projects)

```bash
git clone https://github.com/rbbydotdev/codemirror6-skill.git ~/.claude/skills/codemirror6
```

Or symlink from wherever you cloned it:

```bash
ln -s /path/to/codemirror6-skill ~/.claude/skills/codemirror6
```

### Per-project

```bash
git clone https://github.com/rbbydotdev/codemirror6-skill.git .claude/skills/codemirror6
```

Or as a git submodule:

```bash
git submodule add https://github.com/rbbydotdev/codemirror6-skill.git .claude/skills/codemirror6
```

## Usage

The skill auto-triggers when Claude detects you're working with CodeMirror 6 (`@codemirror/*` imports, `EditorView`, `EditorState`, etc.). You can also invoke it directly:

```
/codemirror6
```

## What's Included

| Category | Content | Files |
|----------|---------|-------|
| **System Guide** | Architecture, state model, extensions, views, styling, commands | 1 |
| **API Reference** | Full docs for all 11 core @codemirror/* packages | 12 |
| **Examples** | 24 examples with inline TypeScript code | 24 |
| **Extensions List** | All core extensions organized by category | 1 |
| **Community Packages** | Third-party themes, languages, framework wrappers | 1 |
| **Tips & Gotchas** | Non-obvious behaviors and hard-won discoveries | 1 |
| **Migration Guide** | CodeMirror 5 to 6 translation guide | 1 |
| **Issue Tracker** | `gh` CLI commands to search codemirror/dev issues | in SKILL.md |

### API Reference Modules

- `@codemirror/state` — EditorState, Transaction, ChangeSet, Selection, Facet, StateField, StateEffect, Compartment
- `@codemirror/view` — EditorView, ViewPlugin, Decoration, keymap, tooltips, gutters, panels
- `@codemirror/language` — Language, syntaxHighlighting, indentation, folding, HighlightStyle
- `@codemirror/commands` — defaultKeymap, history, undo/redo, cursor movement
- `@codemirror/search` — search, replace, SearchQuery
- `@codemirror/autocomplete` — autocompletion, CompletionSource, snippets
- `@codemirror/lint` — linter, Diagnostic, lintGutter
- `@codemirror/collab` — collaborative editing
- `@codemirror/merge` — diff/merge view
- `@codemirror/lsp-client` — Language Server Protocol client
- `codemirror` — basicSetup, minimalSetup

### Examples

autocompletion, basic setup, bidi text, bundling, document changes, collaborative editing, configuration, decorations, gutters, inverted effects, language packages, linting, large documents, mixed-language parsing, panels, read-only, selection, split view, styling, tab handling, tooltips, internationalization, zebra stripes

## Structure

```
SKILL.md                          # Skill entry point
README.md                         # This file
docs/
  guide/
    system-guide.md               # Full system guide
  tips/
    gotchas.md                    # Non-obvious behaviors, alpha gotcha, etc.
  migration/
    migration-guide.md            # CM5 to CM6 migration
  examples/
    basic.md                      # 24 examples with inline code
    decoration.md
    ...
  reference/
    extensions-list.md            # Core extensions catalog
    community-packages.md         # Third-party packages
    api-index.md                  # API module index
    api/
      state.md                    # @codemirror/state API
      view.md                     # @codemirror/view API
      language.md                 # @codemirror/language API
      commands.md                 # @codemirror/commands API
      search.md                   # @codemirror/search API
      autocomplete.md             # @codemirror/autocomplete API
      lint.md                     # @codemirror/lint API
      collab.md                   # @codemirror/collab API
      merge.md                    # @codemirror/merge API
      lsp-client.md               # @codemirror/lsp-client API
      codemirror.md               # codemirror (basicSetup) API
```

## How It Was Built

The docs were extracted from the [CodeMirror website repo](https://github.com/codemirror/website) and the [codemirror/dev monorepo](https://github.com/codemirror/dev):

1. **Guide, migration, examples** — extracted from the website repo markdown, with code snippets injected from their TypeScript source files (same process the website build uses)
2. **API reference** — built from TypeScript source by cloning the full codemirror/dev monorepo, running the website build, then converting the generated HTML to markdown
3. **Extensions list, community packages** — converted from the website's templated HTML to clean markdown
4. **GitHub issues** — not downloaded (too noisy); instead the skill provides `gh` CLI commands to search the issue tracker on demand

## Sources

All documentation content is from the [CodeMirror project](https://codemirror.net/) by Marijn Haverbeke, licensed under MIT.

## License

MIT
