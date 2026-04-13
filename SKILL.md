---
name: codemirror6
description: Build, configure, and extend CodeMirror 6 editors. Use when working with @codemirror/* packages, EditorView, EditorState, extensions, decorations, language support, themes, view plugins, or integrating CM6 into applications.
allowed-tools: Read Grep Glob Bash
---

# CodeMirror 6 Skill

CodeMirror 6 is a code editor library for the web. It is a complete rewrite of CodeMirror (v5) with a modular, functional architecture.

## Key Resources

- **Website**: https://codemirror.net/
- **GitHub (dev monorepo)**: https://github.com/codemirror/dev
- **Issue tracker**: https://github.com/codemirror/dev/issues
- **Discussion forum**: https://discuss.codemirror.net/
- **Website source**: https://github.com/codemirror/website

To search for known issues or bugs, use:
```
gh api "repos/codemirror/dev/issues?q=SEARCH_TERMS&state=all&per_page=10" --jq '.[].title'
```

To read a specific issue with its comments:
```
gh issue view NUMBER --repo codemirror/dev --comments
```

## Documentation Index

All documentation is in the `docs/` directory relative to this skill.

### Guide
- [docs/guide/system-guide.md](docs/guide/system-guide.md) - Architecture overview, state model, extensions, views, styling, commands. **Read this first for any CM6 work.**

### Migration (CM5 to CM6)
- [docs/migration/migration-guide.md](docs/migration/migration-guide.md) - Translating CM5 patterns to CM6.

### API Reference (per module)
- [docs/reference/api/state.md](docs/reference/api/state.md) - `@codemirror/state` — EditorState, Transaction, ChangeSet, Selection, Facet, StateField, StateEffect, Compartment, Text
- [docs/reference/api/view.md](docs/reference/api/view.md) - `@codemirror/view` — EditorView, ViewPlugin, Decoration, keymap, tooltips, gutters, panels
- [docs/reference/api/language.md](docs/reference/api/language.md) - `@codemirror/language` — Language, syntaxHighlighting, indentation, folding, HighlightStyle
- [docs/reference/api/commands.md](docs/reference/api/commands.md) - `@codemirror/commands` — defaultKeymap, history, undo/redo, cursor movement
- [docs/reference/api/search.md](docs/reference/api/search.md) - `@codemirror/search` — search, replace, SearchQuery
- [docs/reference/api/autocomplete.md](docs/reference/api/autocomplete.md) - `@codemirror/autocomplete` — autocompletion, CompletionSource, snippets
- [docs/reference/api/lint.md](docs/reference/api/lint.md) - `@codemirror/lint` — linter, Diagnostic, lintGutter
- [docs/reference/api/collab.md](docs/reference/api/collab.md) - `@codemirror/collab` — collaborative editing
- [docs/reference/api/merge.md](docs/reference/api/merge.md) - `@codemirror/merge` — diff/merge view
- [docs/reference/api/lsp-client.md](docs/reference/api/lsp-client.md) - `@codemirror/lsp-client` — Language Server Protocol client
- [docs/reference/api/codemirror.md](docs/reference/api/codemirror.md) - `codemirror` — basicSetup, minimalSetup

### Extensions & Community
- [docs/reference/extensions-list.md](docs/reference/extensions-list.md) - All core extensions organized by category
- [docs/reference/community-packages.md](docs/reference/community-packages.md) - Community themes, language packages, framework wrappers

### Tips & Gotchas
- [docs/tips/gotchas.md](docs/tips/gotchas.md) - Non-obvious behaviors and hard-won discoveries (active line alpha, etc.)

### Examples (with code)
- [docs/examples/basic.md](docs/examples/basic.md) - Basic editor setup
- [docs/examples/bundle.md](docs/examples/bundle.md) - Bundling with Rollup
- [docs/examples/config.md](docs/examples/config.md) - Configuration and reconfiguration
- [docs/examples/styling.md](docs/examples/styling.md) - Themes and styling
- [docs/examples/tab.md](docs/examples/tab.md) - Tab handling
- [docs/examples/decoration.md](docs/examples/decoration.md) - Mark, widget, replace, line decorations
- [docs/examples/gutter.md](docs/examples/gutter.md) - Custom gutters
- [docs/examples/tooltip.md](docs/examples/tooltip.md) - Tooltips and hover tooltips
- [docs/examples/panel.md](docs/examples/panel.md) - Editor panels
- [docs/examples/autocompletion.md](docs/examples/autocompletion.md) - Custom autocompletion
- [docs/examples/lint.md](docs/examples/lint.md) - Custom linter
- [docs/examples/lang-package.md](docs/examples/lang-package.md) - Writing a language package
- [docs/examples/mixed-language.md](docs/examples/mixed-language.md) - Mixed-language parsing
- [docs/examples/collab.md](docs/examples/collab.md) - Collaborative editing
- [docs/examples/split.md](docs/examples/split.md) - Split view (shared state)
- [docs/examples/zebra.md](docs/examples/zebra.md) - Extension with config (zebra stripes)
- [docs/examples/inverted-effect.md](docs/examples/inverted-effect.md) - Undoable effects
- [docs/examples/selection.md](docs/examples/selection.md) - Selection handling
- [docs/examples/change.md](docs/examples/change.md) - Document changes
- [docs/examples/readonly.md](docs/examples/readonly.md) - Read-only editor
- [docs/examples/bidi.md](docs/examples/bidi.md) - Right-to-left text
- [docs/examples/translate.md](docs/examples/translate.md) - Internationalization

## Core Architecture (Quick Reference)

### Core packages
- `@codemirror/state` — immutable state, transactions, facets, state fields
- `@codemirror/view` — DOM rendering, view plugins, decorations, keymaps
- `@codemirror/commands` — editing commands, default keymap, history
- `@codemirror/language` — syntax highlighting, indentation, folding
- `codemirror` — convenience bundle (basicSetup)

### Key patterns

**Minimal editor:**
```typescript
import {EditorView, basicSetup} from "codemirror"
import {javascript} from "@codemirror/lang-javascript"

let view = new EditorView({
  extensions: [basicSetup, javascript()],
  parent: document.body
})
```

**State is immutable** — never mutate state properties directly. Create transactions:
```typescript
view.dispatch({changes: {from: 0, to: 5, insert: "hello"}})
```

**Extensions compose** — extensions are values (or arrays of values) passed to configuration. Duplicates are deduplicated. Order determines precedence (first = highest, unless `Prec` is used).

**Facets** — typed extension points. Multiple inputs, single combined output. Use `Facet.define()` to create, `.of()` to provide values, `state.facet()` to read.

**StateField** — custom state stored alongside doc/selection. Updated via reducer pattern (create + update functions). Use StateEffect to communicate changes.

**ViewPlugin** — imperative component in the view for DOM manipulation, event handling. Should not hold primary state (derive from EditorState instead).

**Decorations** — mark, widget, replace, line. Provided via `EditorView.decorations` facet. Must be in RangeSets, mapped through changes.

**Compartment** — allows dynamic reconfiguration of part of the extension tree:
```typescript
let langCompartment = new Compartment
// Initial config
let state = EditorState.create({extensions: [langCompartment.of(javascript())]})
// Reconfigure later
view.dispatch({effects: langCompartment.reconfigure(python())})
```

**Transactions** — combine changes, selection updates, effects, annotations. Positions in changes refer to start document; positions in selection/effects refer to the new document.

### Important conventions
- Document positions are plain numbers (UTF-16 offsets), not {line, ch} objects
- Line numbers are 1-based (unlike CM5 which was 0-based)
- Line breaks always count as 1 character regardless of separator
- The `##module.Symbol` notation in docs refers to API symbols (e.g., `##state.EditorState`)
- Packages use ES modules — a bundler (Rollup, Vite, webpack) is required

### When to read specific docs
- Setting up an editor: system-guide.md + basic.md example
- Custom extension: system-guide.md "Extending CodeMirror" section + zebra.md example
- Styling/themes: styling.md example + view.md API (EditorView.theme, baseTheme)
- Autocompletion: autocompletion.md example + autocomplete.md API
- Syntax highlighting: lang-package.md example + language.md API
- Collaborative editing: collab.md example + collab.md API
- Decorations: decoration.md example + view.md API (Decoration section)
- Looking up a specific class/method: the appropriate API reference in docs/reference/api/
