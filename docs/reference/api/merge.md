# @codemirror/merge

## @codemirror/merge

### Side-by-side Merge View


#### `merge.MergeConfig`
#### `interface` MergeConfig


Configuration options to `MergeView` that can be provided both initially and to ``reconfigure``. #### `merge.MergeConfig.orientation` `**`orientation`**?: "a-b" | "b-a"` Controls whether editor A or editor B is shown first. Defaults to `"a-b"`.

#### `merge.MergeConfig.revertControls`
`**`revertControls`**?: "a-to-b" | "b-to-a"`


Controls whether revert controls are shown between changed chunks.

#### `merge.MergeConfig.renderRevertControl`
`**`renderRevertControl`**?: fn() → [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)`


When given, this function is called to render the button to revert a chunk.

#### `merge.MergeConfig.highlightChanges`
`**`highlightChanges`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, the merge view will mark inserted and deleted text in changed chunks. Set this to false to turn that off.

#### `merge.MergeConfig.gutter`
`**`gutter`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Controls whether a gutter marker is shown next to changed lines.

#### `merge.MergeConfig.collapseUnchanged`
`**`collapseUnchanged`**?: {margin?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), minSize?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}`


When given, long stretches of unchanged text are collapsed. `margin` gives the number of lines to leave visible after/before a change (default is 3), and `minSize` gives the minimum amount of collapsible lines that need to be present (defaults to 4).

#### `merge.MergeConfig.diffConfig`
`**`diffConfig`**?: `DiffConfig``


Pass options to the diff algorithm. By default, the merge view sets ``scanLimit`` to 500.


#### `merge.DirectMergeConfig`
#### `interface` DirectMergeConfig `extends MergeConfig`


Configuration options given to the ``MergeView`` constructor. #### `merge.DirectMergeConfig.a` `**`a`**: `EditorStateConfig`` Configuration for the first editor (the left one in a left-to-right context).

#### `merge.DirectMergeConfig.b`
`**`b`**: `EditorStateConfig``


Configuration for the second editor.

#### `merge.DirectMergeConfig.parent`
`**`parent`**?: [Element](https://developer.mozilla.org/en/docs/DOM/Element) | [DocumentFragment](https://developer.mozilla.org/en/docs/DOM/document.createDocumentFragment)`


Parent element to append the view to.

#### `merge.DirectMergeConfig.root`
`**`root`**?: [Document](https://developer.mozilla.org/en/docs/DOM/document) | [ShadowRoot](https://developer.mozilla.org/en-US/docs/Web/API/ShadowRoot)`


An optional root. Only necessary if the view is mounted in a shadow root or a document other than the global `document` object.


#### `merge.MergeView`
#### `class` MergeView


A merge view manages two editors side-by-side, highlighting the difference between them and vertically aligning unchanged lines. If you want one of the editors to be read-only, you have to configure that in its extensions. By default, views are not scrollable. Style them (`.cm-mergeView`) with a height and `overflow: auto` to make them scrollable. #### `merge.MergeView.constructor` `new **`MergeView`**(`config`: `DirectMergeConfig`)` Create a new merge view.

#### `merge.MergeView.a`
`**`a`**: `EditorView``


The first editor.

#### `merge.MergeView.b`
`**`b`**: `EditorView``


The second editor.

#### `merge.MergeView.dom`
`**`dom`**: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)`


The outer DOM element holding the view.

#### `merge.MergeView.chunks`
`**`chunks`**: readonly `Chunk`[]`


The current set of changed chunks.

#### `merge.MergeView.reconfigure`
`**`reconfigure`**(`config`: `MergeConfig`)`


Reconfigure an existing merge view.

#### `merge.MergeView.destroy`
`**`destroy`**()`


Destroy this merge view.


#### `merge.mergeViewSiblings`
`**`mergeViewSiblings`**(`view`: `EditorView`) → {a: `EditorView`, b: `EditorView`} | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Query whether the given view is displayed next to another editor in a merge view. Returns `null` if it isn't, and a pair of editors (one of which will be the view itself) otherwise.


#### `merge.uncollapseUnchanged`
`**`uncollapseUnchanged`**: `StateEffectType``


A state effect that expands the section of collapsed unchanged code starting at the given position.


### Unified Merge View


#### `merge.unifiedMergeView`
`**`unifiedMergeView`**(`config`: Object) → (`Extension` | `StateField`)[]`


Create an extension that causes the editor to display changes between its content and the given original document. Changed chunks will be highlighted, with uneditable widgets displaying the original text displayed above the new text. #### `merge.unifiedMergeView^config` `**`config`**` #### `merge.unifiedMergeView^config.original` `**`original`**: `Text` | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` The other document to compare the editor content with.

#### `merge.unifiedMergeView^config.highlightChanges`
`**`highlightChanges`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, the merge view will mark inserted and deleted text in changed chunks. Set this to false to turn that off.

#### `merge.unifiedMergeView^config.gutter`
`**`gutter`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Controls whether a gutter marker is shown next to changed lines.

#### `merge.unifiedMergeView^config.syntaxHighlightDeletions`
`**`syntaxHighlightDeletions`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, deleted chunks are highlighted using the main editor's language. Since these are just fragments, not full documents, this doesn't always work well. Set this option to false to disable syntax highlighting for deleted lines.

#### `merge.unifiedMergeView^config.allowInlineDiffs`
`**`allowInlineDiffs`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When enabled (off by default), chunks that look like they contain only inline changes will have the changes displayed inline, rather than as separate deleted/inserted lines.

#### `merge.unifiedMergeView^config.syntaxHighlightDeletionsMaxLength`
`**`syntaxHighlightDeletionsMaxLength`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Deleted blocks larger than this size do not get syntax-highlighted. Defaults to 3000.

#### `merge.unifiedMergeView^config.mergeControls`
`**`mergeControls`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | fn(`type`: "reject" | "accept", `action`: fn(`e`: [MouseEvent](https://developer.mozilla.org/en/docs/DOM/MouseEvent))) → [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)`


Controls whether accept/reject buttons are displayed for each changed chunk. Defaults to true. When set to a function, that function is used to render the buttons.

#### `merge.unifiedMergeView^config.diffConfig`
`**`diffConfig`**?: `DiffConfig``


Pass options to the diff algorithm. By default, the merge view sets ``scanLimit`` to 500.

#### `merge.unifiedMergeView^config.collapseUnchanged`
`**`collapseUnchanged`**?: {margin?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), minSize?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}`


When given, long stretches of unchanged text are collapsed. `margin` gives the number of lines to leave visible after/before a change (default is 3), and `minSize` gives the minimum amount of collapsible lines that need to be present (defaults to 4).


#### `merge.acceptChunk`
`**`acceptChunk`**(`view`: `EditorView`, `pos`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


In a `unified` merge view, accept the chunk under the given position or the cursor. This chunk will no longer be highlighted unless it is edited again.


#### `merge.rejectChunk`
`**`rejectChunk`**(`view`: `EditorView`, `pos`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


In a `unified` merge view, reject the chunk under the given position or the cursor. Reverts that range to the content it has in the original document.


#### `merge.getOriginalDoc`
`**`getOriginalDoc`**(`state`: `EditorState`) → `Text``


Get the original document from a unified merge editor's state.


#### `merge.originalDocChangeEffect`
`**`originalDocChangeEffect`**(`state`: `EditorState`, `changes`: `ChangeSet`) → `StateEffect``


Create an effect that, when added to a transaction on a unified merge view, will update the original document that's being compared against.


#### `merge.updateOriginalDoc`
`**`updateOriginalDoc`**: `StateEffectType``


The state effect used to signal changes in the original doc in a unified merge view.


### Chunks


#### `merge.Chunk`
#### `class` Chunk


A chunk describes a range of lines which have changed content in them. Either side (a/b) may either be empty (when its `to` is equal to its `from`), or points at a range starting at the start of the first changed line, to 1 past the end of the last changed line. Note that `to` positions may point past the end of the document. Use `endA`/`endB` if you need an end position that is certain to be a valid document position. #### `merge.Chunk.constructor` `new **`Chunk`**(`changes`: readonly `Change`[], `fromA`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `toA`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `fromB`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `toB`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `precise`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = true)`

#### `merge.Chunk.changes`
`**`changes`**: readonly `Change`[]`


The individual changes inside this chunk. These are stored relative to the start of the chunk, so you have to add `chunk.fromA`/`fromB` to get document positions.

#### `merge.Chunk.fromA`
`**`fromA`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The start of the chunk in document A.

#### `merge.Chunk.toA`
`**`toA`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The end of the chunk in document A. This is equal to `fromA` when the chunk covers no lines in document A, or is one unit past the end of the last line in the chunk if it does. (Note that this may point outside the document if the chunk ends at the end of the last line. See also `endA`.)

#### `merge.Chunk.fromB`
`**`fromB`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The start of the chunk in document B.

#### `merge.Chunk.toB`
`**`toB`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The end of the chunk in document A.

#### `merge.Chunk.precise`
`**`precise`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


This is set to false when the diff used to compute this chunk fell back to fast, imprecise diffing.

#### `merge.Chunk.endA`
`**`endA`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Returns `fromA` if the chunk is empty in A, or the end of the last line in the chunk otherwise.

#### `merge.Chunk.endB`
`**`endB`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Returns `fromB` if the chunk is empty in B, or the end of the last line in the chunk otherwise.

#### `merge.Chunk^build`
`static **`build`**(`a`: `Text`, `b`: `Text`, `conf`?: `DiffConfig`) → readonly `Chunk`[]`


Build a set of changed chunks for the given documents.

#### `merge.Chunk^updateA`
`static **`updateA`**(`chunks`: readonly `Chunk`[], `a`: `Text`, `b`: `Text`, `changes`: `ChangeDesc`, `conf`?: `DiffConfig`) → readonly `Chunk`[]`


Update a set of chunks for changes in document A. `a` should hold the updated document A.

#### `merge.Chunk^updateB`
`static **`updateB`**(`chunks`: readonly `Chunk`[], `a`: `Text`, `b`: `Text`, `changes`: `ChangeDesc`, `conf`?: `DiffConfig`) → readonly `Chunk`[]`


Update a set of chunks for changes in document B.


#### `merge.getChunks`
`**`getChunks`**(`state`: `EditorState`) → {chunks: readonly `Chunk`[], side: "a" | "b" | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)} | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Get the changed chunks for the merge view that this editor is part of, plus the side it is on if it is part of a `MergeView`. Returns null if the editor doesn't have a merge extension active or the merge view hasn't finished initializing yet.


#### `merge.goToNextChunk`
`**`goToNextChunk`**: `StateCommand``


Move the selection to the next changed chunk.


#### `merge.goToPreviousChunk`
`**`goToPreviousChunk`**: `StateCommand``


Move the selection to the previous changed chunk.


### Diffing Utilities


#### `merge.Change`
#### `class` Change


A changed range. #### `merge.Change.constructor` `new **`Change`**(`fromA`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `toA`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `fromB`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `toB`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))`

#### `merge.Change.fromA`
`**`fromA`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The start of the change in document A.

#### `merge.Change.toA`
`**`toA`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The end of the change in document A. This is equal to `fromA` in case of insertions.

#### `merge.Change.fromB`
`**`fromB`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The start of the change in document B.

#### `merge.Change.toB`
`**`toB`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The end of the change in document B. This is equal to `fromB` for deletions.


#### `merge.diff`
`**`diff`**(`a`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `b`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `config`?: `DiffConfig`) → readonly `Change`[]`


Compute the difference between two strings.


#### `merge.presentableDiff`
`**`presentableDiff`**(`a`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `b`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `config`?: `DiffConfig`) → readonly `Change`[]`


Compute the difference between the given strings, and clean up the resulting diff for presentation to users by dropping short unchanged ranges, and aligning changes to word boundaries when appropriate.


#### `merge.DiffConfig`
#### `interface` DiffConfig


Options passed to diffing functions. #### `merge.DiffConfig.scanLimit` `**`scanLimit`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` When given, this limits the depth of full (expensive) diff computations, causing them to give up and fall back to a faster but less precise approach when there is more than this many changed characters in a scanned range. This should help avoid quadratic running time on large, very different inputs.

#### `merge.DiffConfig.timeout`
`**`timeout`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


When set, this makes the algorithm periodically check how long it has been running, and if it has taken more than the given number of milliseconds, it aborts detailed diffing in falls back to the imprecise algorithm.

#### `merge.DiffConfig.override`
`**`override`**?: fn(`a`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `b`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → readonly `Change`[]`


Provide your own diff algorithm, replacing this package's `diff` function.