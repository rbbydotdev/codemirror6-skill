# @codemirror/view

## @codemirror/view

The “view” is the part of the editor that the user sees—a DOM component that displays the editor state and allows text input.


#### `view.EditorViewConfig`
#### `interface` EditorViewConfig `extends EditorStateConfig`


The type of object given to the ``EditorView`` constructor. #### `view.EditorViewConfig.state` `**`state`**?: `EditorState`` The view's initial state. If not given, a new state is created by passing this configuration object to ``EditorState.create``, using its `doc`, `selection`, and `extensions` field (if provided).

#### `view.EditorViewConfig.parent`
`**`parent`**?: [Element](https://developer.mozilla.org/en/docs/DOM/Element) | [DocumentFragment](https://developer.mozilla.org/en/docs/DOM/document.createDocumentFragment)`


When given, the editor is immediately appended to the given element on creation. (Otherwise, you'll have to place the view's ``dom`` element in the document yourself.)

#### `view.EditorViewConfig.root`
`**`root`**?: [Document](https://developer.mozilla.org/en/docs/DOM/document) | [ShadowRoot](https://developer.mozilla.org/en-US/docs/Web/API/ShadowRoot)`


If the view is going to be mounted in a shadow root or document other than the one held by the global variable `document` (the default), you should pass it here. If you provide `parent`, but not this option, the editor will automatically look up a root from the parent.

#### `view.EditorViewConfig.scrollTo`
`**`scrollTo`**?: `StateEffect``


Pass an effect created with ``EditorView.scrollIntoView`` or ``EditorView.scrollSnapshot`` here to set an initial scroll position.

#### `view.EditorViewConfig.dispatchTransactions`
`**`dispatchTransactions`**?: fn(`trs`: readonly `Transaction`[], `view`: `EditorView`)`


Override the way transactions are `dispatched` for this editor view. Your implementation, if provided, should probably call the view's ``update` method`.

#### `view.EditorViewConfig.dispatch`
`**`dispatch`**?: fn(`tr`: `Transaction`, `view`: `EditorView`)`


**Deprecated** single-transaction version of `dispatchTransactions`. Will force transactions to be dispatched one at a time when used.


#### `view.EditorView`
#### `class` EditorView


An editor view represents the editor's user interface. It holds the editable DOM surface, and possibly other elements such as the line number gutter. It handles events and dispatches state transactions for editing actions. #### `view.EditorView.constructor` `new **`EditorView`**(`config`?: `EditorViewConfig` = {})` Construct a new view. You'll want to either provide a `parent` option, or put `view.dom` into your document after creating a view, so that the user can see the editor.

#### `view.EditorView.state`
`**`state`**: `EditorState``


The current editor state.

#### `view.EditorView.viewport`
`**`viewport`**: {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}`


To be able to display large documents without consuming too much memory or overloading the browser, CodeMirror only draws the code that is visible (plus a margin around it) to the DOM. This property tells you the extent of the current drawn viewport, in document positions.

#### `view.EditorView.visibleRanges`
`**`visibleRanges`**: readonly {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}[]`


When there are, for example, large collapsed ranges in the viewport, its size can be a lot bigger than the actual visible content. Thus, if you are doing something like styling the content in the viewport, it is preferable to only do so for these ranges, which are the subset of the viewport that is actually drawn.

#### `view.EditorView.inView`
`**`inView`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Returns false when the editor is entirely scrolled out of view or otherwise hidden.

#### `view.EditorView.composing`
`**`composing`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Indicates whether the user is currently composing text via [IME](https://en.wikipedia.org/wiki/Input_method), and at least one change has been made in the current composition.

#### `view.EditorView.compositionStarted`
`**`compositionStarted`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Indicates whether the user is currently in composing state. Note that on some platforms, like Android, this will be the case a lot, since just putting the cursor on a word starts a composition there.

#### `view.EditorView.root`
`**`root`**: [DocumentOrShadowRoot](https://developer.mozilla.org/en-US/docs/Web/API/DocumentOrShadowRoot)`


The document or shadow root that the view lives in.

#### `view.EditorView.dom`
`**`dom`**: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)`


The DOM element that wraps the entire editor view.

#### `view.EditorView.scrollDOM`
`**`scrollDOM`**: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)`


The DOM element that can be styled to scroll. (Note that it may not have been, so you can't assume this is scrollable.)

#### `view.EditorView.contentDOM`
`**`contentDOM`**: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)`


The editable DOM element holding the editor content. You should not, usually, interact with this content directly though the DOM, since the editor will immediately undo most of the changes you make. Instead, `dispatch` `transactions` to modify content, and `decorations` to style it.

#### `view.EditorView.dispatch`
`**`dispatch`**(`tr`: `Transaction`)``**`dispatch`**(`trs`: readonly `Transaction`[])``**`dispatch`**(...`specs`: `TransactionSpec`[])`


All regular editor state updates should go through this. It takes a transaction, array of transactions, or transaction spec and updates the view to show the new state produced by that transaction. Its implementation can be overridden with an `option`. This function is bound to the view instance, so it does not have to be called as a method. Note that when multiple `TransactionSpec` arguments are provided, these define a single transaction (the specs will be merged), not a sequence of transactions.

#### `view.EditorView.update`
`**`update`**(`transactions`: readonly `Transaction`[])`


Update the view for the given array of transactions. This will update the visible document and selection to match the state produced by the transactions, and notify view plugins of the change. You should usually call ``dispatch`` instead, which uses this as a primitive.

#### `view.EditorView.setState`
`**`setState`**(`newState`: `EditorState`)`


Reset the view to the given state. (This will cause the entire document to be redrawn and all view plugins to be reinitialized, so you should probably only use it when the new state isn't derived from the old state. Otherwise, use ``dispatch`` instead.)

#### `view.EditorView.themeClasses`
`**`themeClasses`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Get the CSS classes for the currently active editor themes.

#### `view.EditorView.requestMeasure`
`**`requestMeasure`**(`request`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))`


Schedule a layout measurement, optionally providing callbacks to do custom DOM measuring followed by a DOM write phase. Using this is preferable reading DOM layout directly from, for example, an event handler, because it'll make sure measuring and drawing done by other components is synchronized, avoiding unnecessary DOM layout computations. #### `view.EditorView.requestMeasure^request` `**`request`**` #### `view.EditorView.requestMeasure^request.read` `**`read`**(`view`: `EditorView`) → `T`` Called in a DOM read phase to gather information that requires DOM layout. Should *not* mutate the document.

#### `view.EditorView.requestMeasure^request.write`
`**`write`**?: fn(`measure`: `T`, `view`: `EditorView`)`


Called in a DOM write phase to update the document. Should *not* do anything that triggers DOM layout.

#### `view.EditorView.requestMeasure^request.key`
`**`key`**?: any`


When multiple requests with the same key are scheduled, only the last one will actually be run.


#### `view.EditorView.plugin`
`**`plugin`**(`plugin`: `ViewPlugin`) → `T` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Get the value of a specific plugin, if present. Note that plugins that crash can be dropped from a view, so even when you know you registered a given plugin, it is recommended to check the return value of this method.

#### `view.EditorView.documentTop`
`**`documentTop`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The top position of the document, in screen coordinates. This may be negative when the editor is scrolled down. Points directly to the top of the first line, not above the padding.

#### `view.EditorView.documentPadding`
`**`documentPadding`**: {top: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), bottom: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}`


Reports the padding above and below the document.

#### `view.EditorView.scaleX`
`**`scaleX`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


If the editor is transformed with CSS, this provides the scale along the X axis. Otherwise, it will just be 1. Note that transforms other than translation and scaling are not supported.

#### `view.EditorView.scaleY`
`**`scaleY`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Provide the CSS transformed scale along the Y axis.

#### `view.EditorView.elementAtHeight`
`**`elementAtHeight`**(`height`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `BlockInfo``


Find the text line or block widget at the given vertical position (which is interpreted as relative to the `top of the document`).

#### `view.EditorView.lineBlockAtHeight`
`**`lineBlockAtHeight`**(`height`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `BlockInfo``


Find the line block (see ``lineBlockAt``) at the given height, again interpreted relative to the `top of the document`.

#### `view.EditorView.viewportLineBlocks`
`**`viewportLineBlocks`**: `BlockInfo`[]`


Get the extent and vertical position of all `line blocks` in the viewport. Positions are relative to the `top of the document`;

#### `view.EditorView.lineBlockAt`
`**`lineBlockAt`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `BlockInfo``


Find the line block around the given document position. A line block is a range delimited on both sides by either a non-`hidden` line break, or the start/end of the document. It will usually just hold a line of text, but may be broken into multiple textblocks by block widgets.

#### `view.EditorView.contentHeight`
`**`contentHeight`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The editor's total content height.

#### `view.EditorView.moveByChar`
`**`moveByChar`**(`start`: `SelectionRange`, `forward`: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean), `by`?: fn(`initial`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → fn(`next`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → `SelectionRange``


Move a cursor position by `grapheme cluster`. `forward` determines whether the motion is away from the line start, or towards it. In bidirectional text, the line is traversed in visual order, using the editor's `text direction`. When the start position was the last one on the line, the returned position will be across the line break. If there is no further line, the original position is returned. By default, this method moves over a single cluster. The optional `by` argument can be used to move across more. It will be called with the first cluster as argument, and should return a predicate that determines, for each subsequent cluster, whether it should also be moved over.

#### `view.EditorView.moveByGroup`
`**`moveByGroup`**(`start`: `SelectionRange`, `forward`: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → `SelectionRange``


Move a cursor position across the next group of either `letters` or non-letter non-whitespace characters.

#### `view.EditorView.visualLineSide`
`**`visualLineSide`**(`line`: `Line`, `end`: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → `SelectionRange``


Get the cursor position visually at the start or end of a line. Note that this may differ from the *logical* position at its start or end (which is simply at `line.from`/`line.to`) if text at the start or end goes against the line's base text direction.

#### `view.EditorView.moveToLineBoundary`
`**`moveToLineBoundary`**(`start`: `SelectionRange`, `forward`: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean), `includeWrap`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = true) → `SelectionRange``


Move to the next line boundary in the given direction. If `includeWrap` is true, line wrapping is on, and there is a further wrap point on the current line, the wrap point will be returned. Otherwise this function will return the start or end of the line.

#### `view.EditorView.moveVertically`
`**`moveVertically`**(`start`: `SelectionRange`, `forward`: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean), `distance`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `SelectionRange``


Move a cursor position vertically. When `distance` isn't given, it defaults to moving to the next line (including wrapped lines). Otherwise, `distance` should provide a positive distance in pixels. When `start` has a ``goalColumn``, the vertical motion will use that as a target horizontal position. Otherwise, the cursor's own horizontal position is used. The returned cursor will have its goal column set to whichever column was used.

#### `view.EditorView.domAtPos`
`**`domAtPos`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `side`?: -1 | 1 = 1) → {node: [Node](https://developer.mozilla.org/en/docs/DOM/Node), offset: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}`


Find the DOM parent node and offset (child offset if `node` is an element, character offset when it is a text node) at the given document position. Note that for positions that aren't currently in `visibleRanges`, the resulting DOM position isn't necessarily meaningful (it may just point before or after a placeholder element).

#### `view.EditorView.posAtDOM`
`**`posAtDOM`**(`node`: [Node](https://developer.mozilla.org/en/docs/DOM/Node), `offset`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = 0) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Find the document position at the given DOM node. Can be useful for associating positions with DOM events. Will raise an error when `node` isn't part of the editor content.

#### `view.EditorView.posAtCoords`
`**`posAtCoords`**(`coords`: {x: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), y: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}, `precise`: [false](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)``**`posAtCoords`**(`coords`: {x: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), y: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Get the document position at the given screen coordinates. For positions not covered by the visible viewport's DOM structure, this will return null, unless `false` is passed as second argument, in which case it'll return an estimated position that would be near the coordinates if it were rendered.

#### `view.EditorView.posAndSideAtCoords`
`**`posAndSideAtCoords`**(`coords`: {x: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), y: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}, `precise`: [false](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → {pos: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), assoc: -1 | 1}``**`posAndSideAtCoords`**(`coords`: {x: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), y: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}) → {pos: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), assoc: -1 | 1} | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Like ``posAtCoords``, but also returns which side of the position the coordinates are closest to. For example, for coordinates on the left side of a left-to-right character, the position before that letter is returned, with `assoc` 1, whereas on the right side, you'd get the position after the character, with `assoc` -1.

#### `view.EditorView.coordsAtPos`
`**`coordsAtPos`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `side`?: -1 | 1 = 1) → `Rect` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Get the screen coordinates at the given document position. `side` determines whether the coordinates are based on the element before (-1) or after (1) the position (if no element is available on the given side, the method will transparently use another strategy to get reasonable coordinates).

#### `view.EditorView.coordsForChar`
`**`coordsForChar`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `Rect` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Return the rectangle around a given character. If `pos` does not point in front of a character that is in the viewport and rendered (i.e. not replaced, not a line break), this will return null. For space characters that are a line wrap point, this will return the position before the line break.

#### `view.EditorView.defaultCharacterWidth`
`**`defaultCharacterWidth`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The default width of a character in the editor. May not accurately reflect the width of all characters (given variable width fonts or styling of invididual ranges).

#### `view.EditorView.defaultLineHeight`
`**`defaultLineHeight`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The default height of a line in the editor. May not be accurate for all lines.

#### `view.EditorView.textDirection`
`**`textDirection`**: `Direction``


The text direction ([`direction`](https://developer.mozilla.org/en-US/docs/Web/CSS/direction) CSS property) of the editor's content element.

#### `view.EditorView.textDirectionAt`
`**`textDirectionAt`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `Direction``


Find the text direction of the block at the given position, as assigned by CSS. If ``perLineTextDirection`` isn't enabled, or the given position is outside of the viewport, this will always return the same as ``textDirection``. Note that this may trigger a DOM layout.

#### `view.EditorView.lineWrapping`
`**`lineWrapping`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether this editor `wraps lines` (as determined by the [`white-space`](https://developer.mozilla.org/en-US/docs/Web/CSS/white-space) CSS property of its content element).

#### `view.EditorView.bidiSpans`
`**`bidiSpans`**(`line`: `Line`) → readonly `BidiSpan`[]`


Returns the bidirectional text structure of the given line (which should be in the current document) as an array of span objects. The order of these spans matches the `text direction`—if that is left-to-right, the leftmost spans come first, otherwise the rightmost spans come first.

#### `view.EditorView.hasFocus`
`**`hasFocus`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Check whether the editor has focus.

#### `view.EditorView.focus`
`**`focus`**()`


Put focus on the editor.

#### `view.EditorView.setRoot`
`**`setRoot`**(`root`: [Document](https://developer.mozilla.org/en/docs/DOM/document) | [ShadowRoot](https://developer.mozilla.org/en-US/docs/Web/API/ShadowRoot))`


Update the `root` in which the editor lives. This is only necessary when moving the editor's existing DOM to a new window or shadow root.

#### `view.EditorView.destroy`
`**`destroy`**()`


Clean up this editor view, removing its element from the document, unregistering event handlers, and notifying plugins. The view instance can no longer be used after calling this.

#### `view.EditorView.scrollSnapshot`
`**`scrollSnapshot`**() → `StateEffect`{range: `SelectionRange`, y: "nearest" | "start" | "end" | "center", x: "nearest" | "start" | "end" | "center", yMargin: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), xMargin: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), isSnapshot: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean), map: fn(`changes`: `ChangeDesc`) → [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object), clip: fn(`state`: `EditorState`) → [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)}>`


Return an effect that resets the editor to its current (at the time this method was called) scroll position. Note that this only affects the editor's own scrollable element, not parents. See also ``EditorViewConfig.scrollTo``. The effect should be used with a document identical to the one it was created for. Failing to do so is not an error, but may not scroll to the expected position. You can `map` the effect to account for changes.

#### `view.EditorView.setTabFocusMode`
`**`setTabFocusMode`**(`to`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))`


Enable or disable tab-focus mode, which disables key bindings for Tab and Shift-Tab, letting the browser's default focus-changing behavior go through instead. This is useful to prevent trapping keyboard users in your editor. Without argument, this toggles the mode. With a boolean, it enables (true) or disables it (false). Given a number, it temporarily enables the mode until that number of milliseconds have passed or another non-Tab key is pressed.

#### `view.EditorView^scrollIntoView`
`static **`scrollIntoView`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | `SelectionRange`, `options`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) = {}) → `StateEffect``


Returns an effect that can be `added` to a transaction to cause it to scroll the given position or range into view. #### `view.EditorView^scrollIntoView^options` `**`options`**` #### `view.EditorView^scrollIntoView^options.y` `**`y`**?: "nearest" | "start" | "end" | "center"` By default (`"nearest"`) the position will be vertically scrolled only the minimal amount required to move the given position into view. You can set this to `"start"` to move it to the top of the view, `"end"` to move it to the bottom, or `"center"` to move it to the center.

#### `view.EditorView^scrollIntoView^options.x`
`**`x`**?: "nearest" | "start" | "end" | "center"`


Effect similar to ``y``, but for the horizontal scroll position.

#### `view.EditorView^scrollIntoView^options.yMargin`
`**`yMargin`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Extra vertical distance to add when moving something into view. Not used with the `"center"` strategy. Defaults to 5. Must be less than the height of the editor.

#### `view.EditorView^scrollIntoView^options.xMargin`
`**`xMargin`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Extra horizontal distance to add. Not used with the `"center"` strategy. Defaults to 5. Must be less than the width of the editor.


#### `view.EditorView^styleModule`
`static **`styleModule`**: `Facet``


Facet to add a [style module](https://github.com/marijnh/style-mod#documentation) to an editor view. The view will ensure that the module is mounted in its `document root`.

#### `view.EditorView^domEventHandlers`
`static **`domEventHandlers`**(`handlers`: `DOMEventHandlers`) → `Extension``


Returns an extension that can be used to add DOM event handlers. The value should be an object mapping event names to handler functions. For any given event, such functions are ordered by extension precedence, and the first handler to return true will be assumed to have handled that event, and no other handlers or built-in behavior will be activated for it. These are registered on the `content element`, except for `scroll` handlers, which will be called any time the editor's `scroll element` or one of its parent nodes is scrolled.

#### `view.EditorView^domEventObservers`
`static **`domEventObservers`**(`observers`: `DOMEventHandlers`) → `Extension``


Create an extension that registers DOM event observers. Contrary to event `handlers`, observers can't be prevented from running by a higher-precedence handler returning true. They also don't prevent other handlers and observers from running when they return true, and should not call `preventDefault`.

#### `view.EditorView^inputHandler`
`static **`inputHandler`**: `Facet`fn(`view`: `EditorView`, `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `text`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `insert`: fn() → `Transaction`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>`


An input handler can override the way changes to the editable DOM content are handled. Handlers are passed the document positions between which the change was found, and the new content. When one returns true, no further input handlers are called and the default behavior is prevented. The `insert` argument can be used to get the default transaction that would be applied for this input. This can be useful when dispatching the custom behavior as a separate transaction.

#### `view.EditorView^clipboardInputFilter`
`static **`clipboardInputFilter`**: `Facet``


Functions provided in this facet will be used to transform text pasted or dropped into the editor.

#### `view.EditorView^clipboardOutputFilter`
`static **`clipboardOutputFilter`**: `Facet``


Transform text copied or dragged from the editor.

#### `view.EditorView^scrollHandler`
`static **`scrollHandler`**: `Facet`fn(`view`: `EditorView`, `range`: `SelectionRange`, `options`: {x: "nearest" | "start" | "end" | "center", y: "nearest" | "start" | "end" | "center", xMargin: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), yMargin: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>`


Scroll handlers can override how things are scrolled into view. If they return `true`, no further handling happens for the scrolling. If they return false, the default scroll behavior is applied. Scroll handlers should never initiate editor updates.

#### `view.EditorView^focusChangeEffect`
`static **`focusChangeEffect`**: `Facet`fn(`state`: `EditorState`, `focusing`: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → `StateEffect` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)>`


This facet can be used to provide functions that create effects to be dispatched when the editor's focus state changes.

#### `view.EditorView^perLineTextDirection`
`static **`perLineTextDirection`**: `Facet``


By default, the editor assumes all its content has the same `text direction`. Configure this with a `true` value to make it read the text direction of every (rendered) line separately.

#### `view.EditorView^exceptionSink`
`static **`exceptionSink`**: `Facet``


Allows you to provide a function that should be called when the library catches an exception from an extension (mostly from view plugins, but may be used by other extensions to route exceptions from user-code-provided callbacks). This is mostly useful for debugging and logging. See ``logException``.

#### `view.EditorView^updateListener`
`static **`updateListener`**: `Facet``


A facet that can be used to register a function to be called every time the view updates.

#### `view.EditorView^editable`
`static **`editable`**: `Facet``


Facet that controls whether the editor content DOM is editable. When its highest-precedence value is `false`, the element will not have its `contenteditable` attribute set. (Note that this doesn't affect API calls that change the editor content, even when those are bound to keys or buttons. See the ``readOnly`` facet for that.)

#### `view.EditorView^mouseSelectionStyle`
`static **`mouseSelectionStyle`**: `Facet`fn(`view`: `EditorView`, `event`: [MouseEvent](https://developer.mozilla.org/en/docs/DOM/MouseEvent)) → `MouseSelectionStyle` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)>`


Allows you to influence the way mouse selection happens. The functions in this facet will be called for a `mousedown` event on the editor, and can return an object that overrides the way a selection is computed from that mouse click or drag.

#### `view.EditorView^dragMovesSelection`
`static **`dragMovesSelection`**: `Facet``


Facet used to configure whether a given selection drag event should move or copy the selection. The given predicate will be called with the `mousedown` event, and can return `true` when the drag should move the content.

#### `view.EditorView^clickAddsSelectionRange`
`static **`clickAddsSelectionRange`**: `Facet``


Facet used to configure whether a given selecting click adds a new range to the existing selection or replaces it entirely. The default behavior is to check `event.metaKey` on macOS, and `event.ctrlKey` elsewhere.

#### `view.EditorView^decorations`
`static **`decorations`**: `Facet``


A facet that determines which `decorations` are shown in the view. Decorations can be provided in two ways—directly, or via a function that takes an editor view. Only decoration sets provided directly are allowed to influence the editor's vertical layout structure. The ones provided as functions are called *after* the new viewport has been computed, and thus **must not** introduce block widgets or replacing decorations that cover line breaks. If you want decorated ranges to behave like atomic units for cursor motion and deletion purposes, also provide the range set containing the decorations to ``EditorView.atomicRanges``.

#### `view.EditorView^blockWrappers`
`static **`blockWrappers`**: `Facet``RangeSet` | fn(`view`: `EditorView`) → `RangeSet`>`


`Block wrappers` provide a way to add DOM structure around editor lines and block widgets. Sets of wrappers are provided in a similar way to decorations, and are nested in a similar way when they overlap. A wrapper affects all lines and block widgets that start inside its range.

#### `view.EditorView^outerDecorations`
`static **`outerDecorations`**: `Facet``


Facet that works much like ``decorations``, but puts its inputs at the very bottom of the precedence stack, meaning mark decorations provided here will only be split by other, partially overlapping `outerDecorations` ranges, and wrap around all regular decorations. Use this for mark elements that should, as much as possible, remain in one piece.

#### `view.EditorView^atomicRanges`
`static **`atomicRanges`**: `Facet`>`


Used to provide ranges that should be treated as atoms as far as cursor motion is concerned. This causes methods like ``moveByChar`` and ``moveVertically`` (and the commands built on top of them) to skip across such regions when a selection endpoint would enter them. This does *not* prevent direct programmatic `selection updates` from moving into such regions.

#### `view.EditorView^bidiIsolatedRanges`
`static **`bidiIsolatedRanges`**: `Facet``


When range decorations add a `unicode-bidi: isolate` style, they should also include a ``bidiIsolate`` property in their decoration spec, and be exposed through this facet, so that the editor can compute the proper text order. (Other values for `unicode-bidi`, except of course `normal`, are not supported.)

#### `view.EditorView^cursorScrollMargin`
`static **`cursorScrollMargin`**: `Facet`[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | {x: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), y: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}, {x: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), y: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}>`


Can be used to specify the distance that scrolling cursor into view keeps it away from the sides of the editor, either as a single pixel number or two different values for the different axes. Defaults to 5 pixels on both axes.

#### `view.EditorView^scrollMargins`
`static **`scrollMargins`**: `Facet` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)>`


Facet that allows extensions to provide additional scroll margins (space around the sides of the scrolling element that should be considered invisible). This can be useful when the plugin introduces elements that cover part of that element (for example a horizontally fixed gutter). Not to be confused with ``cursorScrollMargin``.

#### `view.EditorView^theme`
`static **`theme`**(`spec`: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object), `options`?: {dark?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)}) → `Extension``


Create a theme extension. The first argument can be a [`style-mod`](https://github.com/marijnh/style-mod#documentation) style spec providing the styles for the theme. These will be prefixed with a generated class for the style. Because the selectors will be prefixed with a scope class, rule that directly match the editor's `wrapper element`—to which the scope class will be added—need to be explicitly differentiated by adding an `&` to the selector for that element—for example `&.cm-focused`. When `dark` is set to true, the theme will be marked as dark, which will cause the `&dark` rules from `base themes` to be used (as opposed to `&light` when a light theme is active).

#### `view.EditorView^darkTheme`
`static **`darkTheme`**: `Facet``


This facet records whether a dark theme is active. The extension returned by ``theme`` automatically includes an instance of this when the `dark` option is set to true.

#### `view.EditorView^baseTheme`
`static **`baseTheme`**(`spec`: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) → `Extension``


Create an extension that adds styles to the base theme. Like with ``theme``, use `&` to indicate the place of the editor wrapper element when directly targeting that. You can also use `&dark` or `&light` instead to only target editors with a dark or light theme.

#### `view.EditorView^cspNonce`
`static **`cspNonce`**: `Facet``


Provides a Content Security Policy nonce to use when creating the style sheets for the editor. Holds the empty string when no nonce has been provided.

#### `view.EditorView^contentAttributes`
`static **`contentAttributes`**: `Facet`[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | fn(`view`: `EditorView`) → [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)>`


Facet that provides additional DOM attributes for the editor's editable DOM element.

#### `view.EditorView^editorAttributes`
`static **`editorAttributes`**: `Facet`[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | fn(`view`: `EditorView`) → [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)>`


Facet that provides DOM attributes for the editor's outer element.

#### `view.EditorView^lineWrapping`
`static **`lineWrapping`**: `Extension``


An extension that enables line wrapping in the editor (by setting CSS `white-space` to `pre-wrap` in the content).

#### `view.EditorView^announce`
`static **`announce`**: `StateEffectType``


State effect used to include screen reader announcements in a transaction. These will be added to the DOM in a visually hidden element with `aria-live="polite"` set, and should be used to describe effects that are visually obvious but may not be noticed by screen reader users (such as moving to the next search match).

#### `view.EditorView^findFromDOM`
`static **`findFromDOM`**(`dom`: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)) → `EditorView` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Retrieve an editor view instance from the view's DOM representation.


#### `view.Direction`
`enum **`Direction`**`


Used to indicate `text direction`. #### `view.Direction.LTR` `**`LTR`**` Left-to-right.

#### `view.Direction.RTL`
`**`RTL`**`
Right-to-left.


#### `view.BlockInfo`
#### `class` BlockInfo


Record used to represent information about a block-level element in the editor view. #### `view.BlockInfo.from` `**`from`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The start of the element in the document.

#### `view.BlockInfo.length`
`**`length`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The length of the element.

#### `view.BlockInfo.top`
`**`top`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The top position of the element (relative to the top of the document).

#### `view.BlockInfo.height`
`**`height`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Its height.

#### `view.BlockInfo.type`
`**`type`**: `BlockType` | readonly `BlockInfo`[]`


The type of element this is. When querying lines, this may be an array of all the blocks that make up the line.

#### `view.BlockInfo.to`
`**`to`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The end of the element as a document position.

#### `view.BlockInfo.bottom`
`**`bottom`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The bottom position of the element.

#### `view.BlockInfo.widget`
`**`widget`**: `WidgetType` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


If this is a widget block, this will return the widget associated with it.

#### `view.BlockInfo.widgetLineBreaks`
`**`widgetLineBreaks`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


If this is a textblock, this holds the number of line breaks that appear in widgets inside the block.


#### `view.BlockType`
`enum **`BlockType`**`


The different types of blocks that can occur in an editor view. #### `view.BlockType.Text` `**`Text`**` A line of text.

#### `view.BlockType.WidgetBefore`
`**`WidgetBefore`**`
A block widget associated with the position after it.

#### `view.BlockType.WidgetAfter`
`**`WidgetAfter`**`
A block widget associated with the position before it.

#### `view.BlockType.WidgetRange`
`**`WidgetRange`**`
A block widget `replacing` a range of content.


#### `view.BidiSpan`
#### `class` BidiSpan


Represents a contiguous range of text that has a single direction (as in left-to-right or right-to-left). #### `view.BidiSpan.dir` `**`dir`**: `Direction`` The direction of this span.

#### `view.BidiSpan.from`
`**`from`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The start of the span (relative to the start of the line).

#### `view.BidiSpan.to`
`**`to`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The end of the span.

#### `view.BidiSpan.level`
`**`level`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The ["bidi level"](https://unicode.org/reports/tr9/#Basic_Display_Algorithm) of the span (in this context, 0 means left-to-right, 1 means right-to-left, 2 means left-to-right number inside right-to-left text).


#### `view.DOMEventHandlers`
`type **`DOMEventHandlers`** = {[`event` in keyof `DOMEventMap`]: fn(`event`: `DOMEventMap`[`event`], `view`: `EditorView`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)}`


Event handlers are specified with objects like this. For event types known by TypeScript, this will infer the event argument type to hold the appropriate event object type. For unknown events, it is inferred to `any`, and should be explicitly set if you want type checking.


#### `view.DOMEventMap`
#### `interface` DOMEventMap `extends HTMLElementEventMap`


Helper type that maps event names to event object types, or the `any` type for unknown events. #### `view.DOMEventMap^string` `**`[string]`**: any`


#### `view.Rect`
#### `interface` Rect


Basic rectangle type. #### `view.Rect.left` `**`left`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`

#### `view.Rect.right`
`**`right`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


#### `view.Rect.top`
`**`top`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


#### `view.Rect.bottom`
`**`bottom`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


### Extending the View


#### `view.Command`
`type **`Command`** = fn(`target`: `EditorView`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Command functions are used in key bindings and other types of user actions. Given an editor view, they check whether their effect can apply to the editor, and if it can, perform it as a side effect (which usually means `dispatching` a transaction) and return `true`.


#### `view.ViewPlugin`
#### `class` ViewPlugin`V extends PluginValue, Arg = undefined>`


View plugins associate stateful values with a view. They can influence the way the content is drawn, and are notified of things that happen in the view. They optionally take an argument, in which case you need to call ``of`` to create an extension for the plugin. When the argument type is undefined, you can use the plugin instance as an extension directly. #### `view.ViewPlugin.extension` `**`extension`**: `Arg` extends [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined) ? `Extension` : [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)` When `Arg` is undefined, instances of this class act as extensions. Otherwise, you have to call `of` to create an extension value.

#### `view.ViewPlugin.of`
`**`of`**(`arg`: `Arg`) → `Extension``


Create an extension for this plugin with the given argument.

#### `view.ViewPlugin^define`
`static **`define`**(`create`: fn(`view`: `EditorView`, `arg`: `Arg`) → `V`, `spec`?: `PluginSpec`) → `ViewPlugin``


Define a plugin from a constructor function that creates the plugin's value, given an editor view.

#### `view.ViewPlugin^fromClass`
`static **`fromClass`**(`cls`: {new (`view`: `EditorView`, `arg`: `Arg`) → `V`}, `spec`?: `PluginSpec`) → `ViewPlugin``


Create a plugin for a class whose constructor takes a single editor view as argument.


#### `view.PluginValue`
#### `interface` PluginValue `extends Object`


This is the interface plugin objects conform to. #### `view.PluginValue.update` `**`update`**?: fn(`update`: `ViewUpdate`)` Notifies the plugin of an update that happened in the view. This is called *before* the view updates its own DOM. It is responsible for updating the plugin's internal state (including any state that may be read by plugin fields) and *writing* to the DOM for the changes in the update. To avoid unnecessary layout recomputations, it should *not* read the DOM layout—use ``requestMeasure`` to schedule your code in a DOM reading phase if you need to.

#### `view.PluginValue.docViewUpdate`
`**`docViewUpdate`**?: fn(`view`: `EditorView`)`


Called when the document view is updated (due to content, decoration, or viewport changes). Should not try to immediately start another view update. Often useful for calling ``requestMeasure``.

#### `view.PluginValue.destroy`
`**`destroy`**?: fn()`


Called when the plugin is no longer going to be used. Should revert any changes the plugin made to the DOM.


#### `view.PluginSpec`
#### `interface` PluginSpec`V extends PluginValue>`


Provides additional information when defining a `view plugin`. #### `view.PluginSpec.eventHandlers` `**`eventHandlers`**?: `DOMEventHandlers`` Register the given `event handlers` for the plugin. When called, these will have their `this` bound to the plugin value.

#### `view.PluginSpec.eventObservers`
`**`eventObservers`**?: `DOMEventHandlers``


Registers `event observers` for the plugin. Will, when called, have their `this` bound to the plugin value.

#### `view.PluginSpec.provide`
`**`provide`**?: fn(`plugin`: `ViewPlugin`) → `Extension``


Specify that the plugin provides additional extensions when added to an editor configuration.

#### `view.PluginSpec.decorations`
`**`decorations`**?: fn(`value`: `V`) → `DecorationSet``


Allow the plugin to provide decorations. When given, this should be a function that take the plugin value and return a `decoration set`. See also the caveat about `layout-changing decorations` that depend on the view.


#### `view.ViewUpdate`
#### `class` ViewUpdate


View `plugins` are given instances of this class, which describe what happened, whenever the view is updated. #### `view.ViewUpdate.changes` `**`changes`**: `ChangeSet`` The changes made to the document by this update.

#### `view.ViewUpdate.startState`
`**`startState`**: `EditorState``


The previous editor state.

#### `view.ViewUpdate.view`
`**`view`**: `EditorView``


The editor view that the update is associated with.

#### `view.ViewUpdate.state`
`**`state`**: `EditorState``


The new editor state.

#### `view.ViewUpdate.transactions`
`**`transactions`**: readonly `Transaction`[]`


The transactions involved in the update. May be empty.

#### `view.ViewUpdate.viewportChanged`
`**`viewportChanged`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Tells you whether the `viewport` or `visible ranges` changed in this update.

#### `view.ViewUpdate.viewportMoved`
`**`viewportMoved`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Returns true when ``viewportChanged`` is true and the viewport change is not just the result of mapping it in response to document changes.

#### `view.ViewUpdate.heightChanged`
`**`heightChanged`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Indicates whether the height of a block element in the editor changed in this update.

#### `view.ViewUpdate.geometryChanged`
`**`geometryChanged`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Returns true when the document was modified or the size of the editor, or elements within the editor, changed.

#### `view.ViewUpdate.focusChanged`
`**`focusChanged`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


True when this update indicates a focus change.

#### `view.ViewUpdate.docChanged`
`**`docChanged`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether the document changed in this update.

#### `view.ViewUpdate.selectionSet`
`**`selectionSet`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether the selection was explicitly set in this update.


#### `view.logException`
`**`logException`**(`state`: `EditorState`, `exception`: any, `context`?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))`


Log or report an unhandled exception in client code. Should probably only be used by extension code that allows client code to provide functions, and calls those functions in a context where an exception can't be propagated to calling code in a reasonable way (for example when in an event handler). Either calls a handler registered with ``EditorView.exceptionSink``, `window.onerror`, if defined, or `console.error` (in which case it'll pass `context`, when given, as first argument).


#### `view.MouseSelectionStyle`
#### `interface` MouseSelectionStyle


Interface that objects registered with ``EditorView.mouseSelectionStyle`` must conform to. #### `view.MouseSelectionStyle.get` `**`get`**(`curEvent`: [MouseEvent](https://developer.mozilla.org/en/docs/DOM/MouseEvent), `extend`: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean), `multiple`: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → `EditorSelection`` Return a new selection for the mouse gesture that starts with the event that was originally given to the constructor, and ends with the event passed here. In case of a plain click, those may both be the `mousedown` event, in case of a drag gesture, the latest `mousemove` event will be passed. When `extend` is true, that means the new selection should, if possible, extend the start selection. If `multiple` is true, the new selection should be added to the original selection.

#### `view.MouseSelectionStyle.update`
`**`update`**(`update`: `ViewUpdate`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


Called when the view is updated while the gesture is in progress. When the document changes, it may be necessary to map some data (like the original selection or start position) through the changes. This may return `true` to indicate that the `get` method should get queried again after the update, because something in the update could change its result. Be wary of infinite loops when using this (where `get` returns a new selection, which will trigger `update`, which schedules another `get` in response).


#### `view.drawSelection`
`**`drawSelection`**(`config`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) = {}) → `Extension``


Returns an extension that hides the browser's native selection and cursor, replacing the selection with a background behind the text (with the `cm-selectionBackground` class), and the cursors with elements overlaid over the code (using `cm-cursor-primary` and `cm-cursor-secondary`). This allows the editor to display secondary selection ranges, and tends to produce a type of selection more in line with that users expect in a text editor (the native selection styling will often leave gaps between lines and won't fill the horizontal space after a line when the selection continues past it). It does have a performance cost, in that it requires an extra DOM layout cycle for many updates (the selection is drawn based on DOM layout information that's only available after laying out the content). #### `view.drawSelection^config` `**`config`**` #### `view.drawSelection^config.cursorBlinkRate` `**`cursorBlinkRate`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The length of a full cursor blink cycle, in milliseconds. Defaults to 1200. Can be set to 0 to disable blinking.

#### `view.drawSelection^config.drawRangeCursor`
`**`drawRangeCursor`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether to show a cursor for non-empty ranges. Defaults to true.

#### `view.drawSelection^config.iosSelectionHandles`
`**`iosSelectionHandles`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Because hiding the cursor also hides the selection handles in the iOS browser, when this is enabled (the default), the extension draws handles on the side of the selection in iOS.


#### `view.getDrawSelectionConfig`
`**`getDrawSelectionConfig`**(`state`: `EditorState`) → [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)`


Retrieve the ``drawSelection`` configuration for this state. (Note that this will return a set of defaults even if `drawSelection` isn't enabled.)


#### `view.dropCursor`
`**`dropCursor`**() → `Extension``


Draws a cursor at the current drop position when something is dragged over the editor.


#### `view.highlightActiveLine`
`**`highlightActiveLine`**() → `Extension``


Mark lines that have a cursor on them with the `"cm-activeLine"` DOM class.


#### `view.highlightSpecialChars`
`**`highlightSpecialChars`**(config?: Object = {}) → `Extension``


Returns an extension that installs highlighting of special characters. #### `view.highlightSpecialChars^config` `**`config`**` Configuration options. #### `view.highlightSpecialChars^config.render` `**`render`**?: fn(`code`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `description`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null), `placeholder`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)` An optional function that renders the placeholder elements. The `description` argument will be text that clarifies what the character is, which should be provided to screen readers (for example with the [`aria-label`](https://www.w3.org/TR/wai-aria/#aria-label) attribute) and optionally shown to the user in other ways (such as the [`title`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/title) attribute). The given placeholder string is a suggestion for how to display the character visually.

#### `view.highlightSpecialChars^config.specialChars`
`**`specialChars`**?: [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)`


Regular expression that matches the special characters to highlight. Must have its 'g'/global flag set.

#### `view.highlightSpecialChars^config.addSpecialChars`
`**`addSpecialChars`**?: [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)`


Regular expression that can be used to add characters to the default set of characters to highlight.


#### `view.highlightWhitespace`
`**`highlightWhitespace`**() → `Extension``


Returns an extension that highlights whitespace, adding a `cm-highlightSpace` class to stretches of spaces, and a `cm-highlightTab` class to individual tab characters. By default, the former are shown as faint dots, and the latter as arrows.


#### `view.highlightTrailingWhitespace`
`**`highlightTrailingWhitespace`**() → `Extension``


Returns an extension that adds a `cm-trailingSpace` class to all trailing whitespace.


#### `view.placeholder`
`**`placeholder`**(`content`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) | fn(`view`: `EditorView`) → [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)) → `Extension``


Extension that enables a placeholder—a piece of example content to show when the editor is empty.


#### `view.scrollPastEnd`
`**`scrollPastEnd`**() → `Extension``


Returns an extension that makes sure the content has a bottom margin equivalent to the height of the editor, minus one line height, so that every line in the document can be scrolled to the top of the editor. This is only meaningful when the editor is scrollable, and should not be enabled in editors that take the size of their content.


### Key bindings


#### `view.KeyBinding`
#### `interface` KeyBinding


Key bindings associate key names with `command`-style functions. Key names may be strings like `"Shift-Ctrl-Enter"`—a key identifier prefixed with zero or more modifiers. Key identifiers are based on the strings that can appear in [`KeyEvent.key`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key). Use lowercase letters to refer to letter keys (or uppercase letters if you want shift to be held). You may use `"Space"` as an alias for the `" "` name. Modifiers can be given in any order. `Shift-` (or `s-`), `Alt-` (or `a-`), `Ctrl-` (or `c-` or `Control-`) and `Cmd-` (or `m-` or `Meta-`) are recognized. When a key binding contains multiple key names separated by spaces, it represents a multi-stroke binding, which will fire when the user presses the given keys after each other. You can use `Mod-` as a shorthand for `Cmd-` on Mac and `Ctrl-` on other platforms. So `Mod-b` is `Ctrl-b` on Linux but `Cmd-b` on macOS. #### `view.KeyBinding.key` `**`key`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` The key name to use for this binding. If the platform-specific property (`mac`, `win`, or `linux`) for the current platform is used as well in the binding, that one takes precedence. If `key` isn't defined and the platform-specific binding isn't either, a binding is ignored.

#### `view.KeyBinding.mac`
`**`mac`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Key to use specifically on macOS.

#### `view.KeyBinding.win`
`**`win`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Key to use specifically on Windows.

#### `view.KeyBinding.linux`
`**`linux`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Key to use specifically on Linux.

#### `view.KeyBinding.run`
`**`run`**?: `Command``


The command to execute when this binding is triggered. When the command function returns `false`, further bindings will be tried for the key.

#### `view.KeyBinding.shift`
`**`shift`**?: `Command``


When given, this defines a second binding, using the (possibly platform-specific) key name prefixed with `Shift-` to activate this command.

#### `view.KeyBinding.any`
`**`any`**?: fn(`view`: `EditorView`, `event`: [KeyboardEvent](https://developer.mozilla.org/en/docs/DOM/KeyboardEvent)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When this property is present, the function is called for every key that is not a multi-stroke prefix.

#### `view.KeyBinding.scope`
`**`scope`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


By default, key bindings apply when focus is on the editor content (the `"editor"` scope). Some extensions, mostly those that define their own panels, might want to allow you to register bindings local to that panel. Such bindings should use a custom scope name. You may also assign multiple scope names to a binding, separating them by spaces.

#### `view.KeyBinding.preventDefault`
`**`preventDefault`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When set to true (the default is false), this will always prevent the further handling for the bound key, even if the command(s) return false. This can be useful for cases where the native behavior of the key is annoying or irrelevant but the command doesn't always apply (such as, Mod-u for undo selection, which would cause the browser to view source instead when no selection can be undone).

#### `view.KeyBinding.stopPropagation`
`**`stopPropagation`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When set to true, `stopPropagation` will be called on keyboard events that have their `preventDefault` called in response to this key binding (see also ``preventDefault``).


#### `view.keymap`
`**`keymap`**: `Facet``


Facet used for registering keymaps. You can add multiple keymaps to an editor. Their priorities determine their precedence (the ones specified early or with high priority get checked first). When a handler has returned `true` for a given key, no further handlers are called.


#### `view.runScopeHandlers`
`**`runScopeHandlers`**(`view`: `EditorView`, `event`: [KeyboardEvent](https://developer.mozilla.org/en/docs/DOM/KeyboardEvent), `scope`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Run the key handlers registered for a given scope. The event object should be a `"keydown"` event. Returns true if any of the handlers handled it.


### Decorations


Your code should not try to directly change the DOM structure CodeMirror creates for its content—that will not work. Instead, the way to influence how things are drawn is by providing decorations, which can add styling or replace content with an alternative representation.


#### `view.Decoration`
#### `class` Decoration `extends RangeValue`


A decoration provides information on how to draw or style a piece of content. You'll usually use it wrapped in a ``Range``, which adds a start and end position. #### `view.Decoration.spec` `**`spec`**: any` The config object used to create this decoration. You can include additional properties in there to store metadata about your decoration.

#### `view.Decoration^mark`
`static **`mark`**(`spec`: Object) → `Decoration``


Create a mark decoration, which influences the styling of the content in its range. Nested mark decorations will cause nested DOM elements to be created. Nesting order is determined by precedence of the `facet`, with the higher-precedence decorations creating the inner DOM nodes. Such elements are split on line boundaries and on the boundaries of lower-precedence decorations. #### `view.Decoration^mark^spec` `**`spec`**` #### `view.Decoration^mark^spec.inclusive` `**`inclusive`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` Whether the mark covers its start and end position or not. This influences whether content inserted at those positions becomes part of the mark. Defaults to false.

#### `view.Decoration^mark^spec.inclusiveStart`
`**`inclusiveStart`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Specify whether the start position of the marked range should be inclusive. Overrides `inclusive`, when both are present.

#### `view.Decoration^mark^spec.inclusiveEnd`
`**`inclusiveEnd`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether the end should be inclusive.

#### `view.Decoration^mark^spec.attributes`
`**`attributes`**?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)`


Add attributes to the DOM elements that hold the text in the marked range.

#### `view.Decoration^mark^spec.class`
`**`class`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Shorthand for `{attributes: {class: value}}`.

#### `view.Decoration^mark^spec.tagName`
`**`tagName`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Add a wrapping element around the text in the marked range. Note that there will not necessarily be a single element covering the entire range—other decorations with lower precedence might split this one if they partially overlap it, and line breaks always end decoration elements.

#### `view.Decoration^mark^spec.bidiIsolate`
`**`bidiIsolate`**?: `Direction``


When using sets of decorations in ``bidiIsolatedRanges``, this property provides the direction of the isolates. When null or not given, it indicates the range has `dir=auto`, and its direction should be derived from the first strong directional character in it.

#### `view.Decoration^mark^spec^string`
`**`[string]`**: any`


Decoration specs allow extra properties, which can be retrieved through the decoration's ``spec`` property.


#### `view.Decoration^widget`
`static **`widget`**(`spec`: Object) → `Decoration``


Create a widget decoration, which displays a DOM element at the given position. #### `view.Decoration^widget^spec` `**`spec`**` #### `view.Decoration^widget^spec.widget` `**`widget`**: `WidgetType`` The type of widget to draw here.

#### `view.Decoration^widget^spec.side`
`**`side`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Which side of the given position the widget is on. When this is positive, the widget will be drawn after the cursor if the cursor is on the same position. Otherwise, it'll be drawn before it. When multiple widgets sit at the same position, their `side` values will determine their ordering—those with a lower value come first. Defaults to 0. May not be more than 10000 or less than -10000.

#### `view.Decoration^widget^spec.inlineOrder`
`**`inlineOrder`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, to avoid unintended mixing of block and inline widgets, block widgets with a positive `side` are always drawn after all inline widgets at that position, and those with a non-positive side before inline widgets. Setting this option to `true` for a block widget will turn this off and cause it to be rendered between the inline widgets, ordered by `side`.

#### `view.Decoration^widget^spec.block`
`**`block`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Determines whether this is a block widgets, which will be drawn between lines, or an inline widget (the default) which is drawn between the surrounding text. Note that block-level decorations should not have vertical margins, and if you dynamically change their height, you should make sure to call ``requestMeasure``, so that the editor can update its information about its vertical layout.

#### `view.Decoration^widget^spec^string`
`**`[string]`**: any`


Other properties are allowed.


#### `view.Decoration^replace`
`static **`replace`**(`spec`: Object) → `Decoration``


Create a replace decoration which replaces the given range with a widget, or simply hides it. #### `view.Decoration^replace^spec` `**`spec`**` #### `view.Decoration^replace^spec.widget` `**`widget`**?: `WidgetType`` An optional widget to drawn in the place of the replaced content.

#### `view.Decoration^replace^spec.inclusive`
`**`inclusive`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether this range covers the positions on its sides. This influences whether new content becomes part of the range and whether the cursor can be drawn on its sides. Defaults to false for inline replacements, and true for block replacements.

#### `view.Decoration^replace^spec.inclusiveStart`
`**`inclusiveStart`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Set inclusivity at the start.

#### `view.Decoration^replace^spec.inclusiveEnd`
`**`inclusiveEnd`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Set inclusivity at the end.

#### `view.Decoration^replace^spec.block`
`**`block`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether this is a block-level decoration. Defaults to false.

#### `view.Decoration^replace^spec^string`
`**`[string]`**: any`


Other properties are allowed.


#### `view.Decoration^line`
`static **`line`**(`spec`: Object) → `Decoration``


Create a line decoration, which can add DOM attributes to the line starting at the given position. #### `view.Decoration^line^spec` `**`spec`**` #### `view.Decoration^line^spec.attributes` `**`attributes`**?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)` DOM attributes to add to the element wrapping the line.

#### `view.Decoration^line^spec.class`
`**`class`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Shorthand for `{attributes: {class: value}}`.

#### `view.Decoration^line^spec^string`
`**`[string]`**: any`


Other properties are allowed.


#### `view.Decoration^set`
`static **`set`**(`of`: `Range` | readonly `Range`[], `sort`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = false) → `DecorationSet``


Build a ``DecorationSet`` from the given decorated range or ranges. If the ranges aren't already sorted, pass `true` for `sort` to make the library sort them for you.

#### `view.Decoration^none`
`static **`none`**: `DecorationSet``


The empty set of decorations.


#### `view.DecorationSet`
`type **`DecorationSet`** = `RangeSet``


A decoration set represents a collection of decorated ranges, organized for efficient access and mapping. See ``RangeSet`` for its methods.


#### `view.WidgetType`
#### `abstract class` WidgetType


Widgets added to the content are described by subclasses of this class. Using a description object like that makes it possible to delay creating of the DOM structure for a widget until it is needed, and to avoid redrawing widgets even if the decorations that define them are recreated. #### `view.WidgetType.toDOM` `abstract **`toDOM`**(`view`: `EditorView`) → [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)` Build the DOM structure for this widget instance.

#### `view.WidgetType.eq`
`**`eq`**(`widget`: `WidgetType`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Compare this instance to another instance of the same type. (TypeScript can't express this, but only instances of the same specific class will be passed to this method.) This is used to avoid redrawing widgets when they are replaced by a new decoration of the same type. The default implementation just returns `false`, which will cause new instances of the widget to always be redrawn.

#### `view.WidgetType.updateDOM`
`**`updateDOM`**(`dom`: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement), `view`: `EditorView`, `from`: `WidgetType`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Update a DOM element created by a widget of the same type (but different, non-`eq` content) to reflect this widget. May return true to indicate that it could update, false to indicate it couldn't (in which case the widget will be redrawn). The default implementation just returns false.

#### `view.WidgetType.estimatedHeight`
`**`estimatedHeight`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The estimated height this widget will have, to be used when estimating the height of content that hasn't been drawn. May return -1 to indicate you don't know. The default implementation returns -1.

#### `view.WidgetType.lineBreaks`
`**`lineBreaks`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


For inline widgets that are displayed inline (as opposed to `inline-block`) and introduce line breaks (through `` tags or textual newlines), this must indicate the amount of line breaks they introduce. Defaults to 0.

#### `view.WidgetType.ignoreEvent`
`**`ignoreEvent`**(`event`: [Event](https://developer.mozilla.org/en-US/docs/DOM/event)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Can be used to configure which kinds of events inside the widget should be ignored by the editor. The default is to ignore all events.

#### `view.WidgetType.coordsAt`
`**`coordsAt`**(`dom`: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement), `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `side`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `Rect` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Override the way screen coordinates for positions at/in the widget are found. `pos` will be the offset into the widget, and `side` the side of the position that is being queried—less than zero for before, greater than zero for after, and zero for directly at that position.

#### `view.WidgetType.destroy`
`**`destroy`**(`dom`: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement))`


This is called when the an instance of the widget is removed from the editor view.


#### `view.MatchDecorator`
#### `class` MatchDecorator


Helper class used to make it easier to maintain decorations on visible code that matches a given regular expression. To be used in a `view plugin`. Instances of this object represent a matching configuration. #### `view.MatchDecorator.constructor` `new **`MatchDecorator`**(`config`: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))` Create a decorator. #### `view.MatchDecorator.constructor^config` `**`config`**` #### `view.MatchDecorator.constructor^config.regexp` `**`regexp`**: [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)` The regular expression to match against the content. Will only be matched inside lines (not across them). Should have its 'g' flag set.

#### `view.MatchDecorator.constructor^config.decoration`
`**`decoration`**?: `Decoration` | fn(`match`: [RegExpExecArray](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/match#Return_value), `view`: `EditorView`, `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `Decoration` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


The decoration to apply to matches, either directly or as a function of the match.

#### `view.MatchDecorator.constructor^config.decorate`
`**`decorate`**?: fn(`add`: fn(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `decoration`: `Decoration`), `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `match`: [RegExpExecArray](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/match#Return_value), `view`: `EditorView`)`


Customize the way decorations are added for matches. This function, when given, will be called for matches and should call `add` to create decorations for them. Note that the decorations should appear *in* the given range, and the function should have no side effects beyond calling `add`. The `decoration` option is ignored when `decorate` is provided.

#### `view.MatchDecorator.constructor^config.boundary`
`**`boundary`**?: [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)`


By default, changed lines are re-matched entirely. You can provide a boundary expression, which should match single character strings that can never occur in `regexp`, to reduce the amount of re-matching.

#### `view.MatchDecorator.constructor^config.maxLength`
`**`maxLength`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Matching happens by line, by default, but when lines are folded or very long lines are only partially drawn, the decorator may avoid matching part of them for speed. This controls how much additional invisible content it should include in its matches. Defaults to 1000.


#### `view.MatchDecorator.createDeco`
`**`createDeco`**(`view`: `EditorView`) → `RangeSet``


Compute the full set of decorations for matches in the given view's viewport. You'll want to call this when initializing your plugin.

#### `view.MatchDecorator.updateDeco`
`**`updateDeco`**(`update`: `ViewUpdate`, `deco`: `DecorationSet`) → `DecorationSet``


Update a set of decorations for a view update. `deco` *must* be the set of decorations produced by *this* `MatchDecorator` for the view state before the update.


#### `view.BlockWrapper`
#### `class` BlockWrapper `extends RangeValue`


A block wrapper defines a DOM node that wraps lines or other block wrappers at the top of the document. It affects any line or block widget that starts inside its range, including blocks starting directly at `from` but not including `to`. #### `view.BlockWrapper.tagName` `**`tagName`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`

#### `view.BlockWrapper.attributes`
`**`attributes`**: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)`


#### `view.BlockWrapper^create`
`static **`create`**(`spec`: Object) → `BlockWrapper``


Create a block wrapper object with the given tag name and attributes. #### `view.BlockWrapper^create^spec` `**`spec`**` #### `view.BlockWrapper^create^spec.tagName` `**`tagName`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` Tag name of the wrapping element.

#### `view.BlockWrapper^create^spec.attributes`
`**`attributes`**?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)`


DOM attributes to add to the wrapping element.


#### `view.BlockWrapper^set`
`static **`set`**(`of`: `Range` | readonly `Range`[], `sort`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = false) → `RangeSet``


Create a range set from the given block wrapper ranges.


### Gutters


Functionality for showing "gutters" (for line numbers or other purposes) on the side of the editor. See also the [gutter example](../../examples/gutter/).


#### `view.lineNumbers`
`**`lineNumbers`**(`config`?: Object = {}) → `Extension``


Create a line number gutter extension. #### `view.lineNumbers^config` `**`config`**` #### `view.lineNumbers^config.formatNumber` `**`formatNumber`**?: fn(`lineNo`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `state`: `EditorState`) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` How to display line numbers. Defaults to simply converting them to string.

#### `view.lineNumbers^config.domEventHandlers`
`**`domEventHandlers`**?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)fn(`view`: `EditorView`, `line`: `BlockInfo`, `event`: [Event](https://developer.mozilla.org/en-US/docs/DOM/event)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>`


Supply event handlers for DOM events on this gutter.


#### `view.highlightActiveLineGutter`
`**`highlightActiveLineGutter`**() → `Extension``


Returns an extension that adds a `cm-activeLineGutter` class to all gutter elements on the `active line`.


#### `view.gutter`
`**`gutter`**(`config`: Object) → `Extension``


Define an editor gutter. The order in which the gutters appear is determined by their extension priority. #### `view.gutter^config` `**`config`**` #### `view.gutter^config.class` `**`class`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` An extra CSS class to be added to the wrapper (`cm-gutter`) element.

#### `view.gutter^config.renderEmptyElements`
`**`renderEmptyElements`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Controls whether empty gutter elements should be rendered. Defaults to false.

#### `view.gutter^config.markers`
`**`markers`**?: fn(`view`: `EditorView`) → `RangeSet` | readonly `RangeSet`[]`


Retrieve a set of markers to use in this gutter.

#### `view.gutter^config.lineMarker`
`**`lineMarker`**?: fn(`view`: `EditorView`, `line`: `BlockInfo`, `otherMarkers`: readonly `GutterMarker`[]) → `GutterMarker` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Can be used to optionally add a single marker to every line.

#### `view.gutter^config.widgetMarker`
`**`widgetMarker`**?: fn(`view`: `EditorView`, `widget`: `WidgetType`, `block`: `BlockInfo`) → `GutterMarker` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Associate markers with block widgets in the document.

#### `view.gutter^config.lineMarkerChange`
`**`lineMarkerChange`**?: fn(`update`: `ViewUpdate`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


If line or widget markers depend on additional state, and should be updated when that changes, pass a predicate here that checks whether a given view update might change the line markers.

#### `view.gutter^config.initialSpacer`
`**`initialSpacer`**?: fn(`view`: `EditorView`) → `GutterMarker``


Add a hidden spacer element that gives the gutter its base width.

#### `view.gutter^config.updateSpacer`
`**`updateSpacer`**?: fn(`spacer`: `GutterMarker`, `update`: `ViewUpdate`) → `GutterMarker``


Update the spacer element when the view is updated.

#### `view.gutter^config.domEventHandlers`
`**`domEventHandlers`**?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)fn(`view`: `EditorView`, `line`: `BlockInfo`, `event`: [Event](https://developer.mozilla.org/en-US/docs/DOM/event)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>`


Supply event handlers for DOM events on this gutter.

#### `view.gutter^config.side`
`**`side`**?: "before" | "after"`


By default, gutters are shown horizontally before the editor content (to the left in a left-to-right layout). Set this to `"after"` to show a gutter on the other side of the content.


#### `view.gutters`
`**`gutters`**(`config`?: {fixed?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)}) → `Extension``


The gutter-drawing plugin is automatically enabled when you add a gutter, but you can use this function to explicitly configure it. Unless `fixed` is explicitly set to `false`, the gutters are fixed, meaning they don't scroll along with the content horizontally (except on Internet Explorer, which doesn't support CSS [`position: sticky`](https://developer.mozilla.org/en-US/docs/Web/CSS/position#sticky)).


#### `view.GutterMarker`
#### `abstract class` GutterMarker `extends RangeValue`


A gutter marker represents a bit of information attached to a line in a specific gutter. Your own custom markers have to extend this class. #### `view.GutterMarker.eq` `**`eq`**(`other`: `GutterMarker`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` Compare this marker to another marker of the same type.

#### `view.GutterMarker.toDOM`
`**`toDOM`**?: fn(`view`: `EditorView`) → [Node](https://developer.mozilla.org/en/docs/DOM/Node)`


Render the DOM node for this marker, if any.

#### `view.GutterMarker.elementClass`
`**`elementClass`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


This property can be used to add CSS classes to the gutter element that contains this marker.

#### `view.GutterMarker.destroy`
`**`destroy`**(`dom`: [Node](https://developer.mozilla.org/en/docs/DOM/Node))`


Called if the marker has a `toDOM` method and its representation was removed from a gutter.


#### `view.gutterLineClass`
`**`gutterLineClass`**: `Facet`>`


Facet used to add a class to all gutter elements for a given line. Markers given to this facet should *only* define an ``elementclass``, not a ``toDOM`` (or the marker will appear in all gutters for the line).


#### `view.gutterWidgetClass`
`**`gutterWidgetClass`**: `Facet`fn(`view`: `EditorView`, `widget`: `WidgetType`, `block`: `BlockInfo`) → `GutterMarker` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)>`


Facet used to add a class to all gutter elements next to a widget. Should not provide widgets with a `toDOM` method.


#### `view.lineNumberMarkers`
`**`lineNumberMarkers`**: `Facet`>`


Facet used to provide markers to the line number gutter.


#### `view.lineNumberWidgetMarker`
`**`lineNumberWidgetMarker`**: `Facet`fn(`view`: `EditorView`, `widget`: `WidgetType`, `block`: `BlockInfo`) → `GutterMarker` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)>`


Facet used to create markers in the line number gutter next to widgets.


### Tooltips


Tooltips are DOM elements overlaid on the editor near a given document position. This package helps manage and position such elements.


See also the [tooltip example](../../examples/tooltip/).


#### `view.showTooltip`
`**`showTooltip`**: `Facet``


Facet to which an extension can add a value to show a tooltip.


#### `view.Tooltip`
#### `interface` Tooltip


Describes a tooltip. Values of this type, when provided through the ``showTooltip`` facet, control the individual tooltips on the editor. #### `view.Tooltip.pos` `**`pos`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The document position at which to show the tooltip.

#### `view.Tooltip.end`
`**`end`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The end of the range annotated by this tooltip, if different from `pos`.

#### `view.Tooltip.create`
`**`create`**(`view`: `EditorView`) → `TooltipView``


A constructor function that creates the tooltip's `DOM representation`.

#### `view.Tooltip.above`
`**`above`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether the tooltip should be shown above or below the target position. Not guaranteed to be respected for hover tooltips since all hover tooltips for the same range are always positioned together. Defaults to false.

#### `view.Tooltip.strictSide`
`**`strictSide`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether the `above` option should be honored when there isn't enough space on that side to show the tooltip inside the viewport. Defaults to false.

#### `view.Tooltip.arrow`
`**`arrow`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When set to true, show a triangle connecting the tooltip element to position `pos`.

#### `view.Tooltip.clip`
`**`clip`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, tooltips are hidden when their position is outside of the visible editor content. Set this to false to turn that off.


#### `view.TooltipView`
#### `interface` TooltipView


Describes the way a tooltip is displayed. #### `view.TooltipView.dom` `**`dom`**: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)` The DOM element to position over the editor.

#### `view.TooltipView.offset`
`**`offset`**?: {x: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), y: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}`


Adjust the position of the tooltip relative to its anchor position. A positive `x` value will move the tooltip horizontally along with the text direction (so right in left-to-right context, left in right-to-left). A positive `y` will move the tooltip up when it is above its anchor, and down otherwise.

#### `view.TooltipView.getCoords`
`**`getCoords`**?: fn(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `Rect``


By default, a tooltip's screen position will be based on the text position of its `pos` property. This method can be provided to make the tooltip view itself responsible for finding its screen position.

#### `view.TooltipView.overlap`
`**`overlap`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, tooltips are moved when they overlap with other tooltips. Set this to `true` to disable that behavior for this tooltip.

#### `view.TooltipView.mount`
`**`mount`**?: fn(`view`: `EditorView`)`


Called after the tooltip is added to the DOM for the first time.

#### `view.TooltipView.update`
`**`update`**?: fn(`update`: `ViewUpdate`)`


Update the DOM element for a change in the view's state.

#### `view.TooltipView.destroy`
`**`destroy`**?: fn()`


Called when the tooltip is removed from the editor or the editor is destroyed.

#### `view.TooltipView.positioned`
`**`positioned`**?: fn(`space`: `Rect`)`


Called when the tooltip has been (re)positioned. The argument is the `space` available to the tooltip.

#### `view.TooltipView.resize`
`**`resize`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, the library will restrict the size of tooltips so that they don't stick out of the available space. Set this to false to disable that.


#### `view.tooltips`
`**`tooltips`**(`config`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) = {}) → `Extension``


Creates an extension that configures tooltip behavior. #### `view.tooltips^config` `**`config`**` #### `view.tooltips^config.position` `**`position`**?: "fixed" | "absolute"` By default, tooltips use `"fixed"` [positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/position), which has the advantage that tooltips don't get cut off by scrollable parent elements. However, CSS rules like `contain: layout` can break fixed positioning in child nodes, which can be worked about by using `"absolute"` here. On iOS, which at the time of writing still doesn't properly support fixed positioning, the library always uses absolute positioning. If the tooltip parent element sits in a transformed element, the library also falls back to absolute positioning.

#### `view.tooltips^config.parent`
`**`parent`**?: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)`


The element to put the tooltips into. By default, they are put in the editor (`cm-editor`) element, and that is usually what you want. But in some layouts that can lead to positioning issues, and you need to use a different parent to work around those.

#### `view.tooltips^config.tooltipSpace`
`**`tooltipSpace`**?: fn(`view`: `EditorView`) → `Rect``


By default, when figuring out whether there is room for a tooltip at a given position, the extension considers the entire space between 0,0 and `documentElement.clientWidth`/`clientHeight` to be available for showing tooltips. You can provide a function here that returns an alternative rectangle.


#### `view.getTooltip`
`**`getTooltip`**(`view`: `EditorView`, `tooltip`: `Tooltip`) → `TooltipView` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Get the active tooltip view for a given tooltip, if available.


#### `view.hoverTooltip`
`**`hoverTooltip`**(`source`: `HoverTooltipSource`, `options`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) = {}) → {extension: `Extension`} & {active: `StateField`} | readonly `Extension`[] & {active: `StateField`}`


Set up a hover tooltip, which shows up when the pointer hovers over ranges of text. The callback is called when the mouse hovers over the document text. It should, if there is a tooltip associated with position `pos`, return the tooltip description (either directly or in a promise). The `side` argument indicates on which side of the position the pointer is—it will be -1 if the pointer is before the position, 1 if after the position. Note that all hover tooltips are hosted within a single tooltip container element. This allows multiple tooltips over the same range to be "merged" together without overlapping. The return value is a valid `editor extension` but also provides an `active` property holding a state field that can be used to read the currently active tooltips produced by this extension. #### `view.hoverTooltip^options` `**`options`**` #### `view.hoverTooltip^options.hideOn` `**`hideOn`**?: fn(`tr`: `Transaction`, `tooltip`: `Tooltip`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` Controls whether a transaction hides the tooltip. The default is to not hide.

#### `view.hoverTooltip^options.hideOnChange`
`**`hideOnChange`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | "touch"`


When enabled (this defaults to false), close the tooltip whenever the document changes or the selection is set.

#### `view.hoverTooltip^options.hoverTime`
`**`hoverTime`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Hover time after which the tooltip should appear, in milliseconds. Defaults to 300ms.


#### `view.HoverTooltipSource`
`type **`HoverTooltipSource`** = fn(`view`: `EditorView`, `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `side`: -1 | 1) → `Tooltip` | readonly `Tooltip`[] | [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


The type of function that can be used as a `hover tooltip source`.


#### `view.hasHoverTooltips`
`**`hasHoverTooltips`**(`state`: `EditorState`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Returns true if any hover tooltips are currently active.


#### `view.closeHoverTooltips`
`**`closeHoverTooltips`**: `StateEffect``


Transaction effect that closes all hover tooltips.


#### `view.repositionTooltips`
`**`repositionTooltips`**(`view`: `EditorView`)`


Tell the tooltip extension to recompute the position of the active tooltips. This can be useful when something happens (such as a re-positioning or CSS change affecting the editor) that could invalidate the existing tooltip positions.


### Panels


Panels are UI elements positioned above or below the editor (things like a search dialog). They will take space from the editor when it has a fixed height, and will stay in view even when the editor is partially scrolled out of view.


See also the [panel example](../../examples/panel/).


#### `view.showPanel`
`**`showPanel`**: `Facet``


Opening a panel is done by providing a constructor function for the panel through this facet. (The panel is closed again when its constructor is no longer provided.) Values of `null` are ignored.


#### `view.PanelConstructor`
`type **`PanelConstructor`** = fn(`view`: `EditorView`) → `Panel``


A function that initializes a panel. Used in ``showPanel``.


#### `view.Panel`
#### `interface` Panel


Object that describes an active panel. #### `view.Panel.dom` `**`dom`**: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)` The element representing this panel. The library will add the `"cm-panel"` DOM class to this.

#### `view.Panel.mount`
`**`mount`**?: fn()`


Optionally called after the panel has been added to the editor.

#### `view.Panel.update`
`**`update`**?: fn(`update`: `ViewUpdate`)`


Update the DOM for a given view update.

#### `view.Panel.destroy`
`**`destroy`**?: fn()`


Called when the panel is removed from the editor or the editor is destroyed.

#### `view.Panel.top`
`**`top`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether the panel should be at the top or bottom of the editor. Defaults to false.


#### `view.getPanel`
`**`getPanel`**(`view`: `EditorView`, `panel`: `PanelConstructor`) → `Panel` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Get the active panel created by the given constructor, if any. This can be useful when you need access to your panels' DOM structure.


#### `view.panels`
`**`panels`**(`config`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) → `Extension``


Configures the panel-managing extension. #### `view.panels^config` `**`config`**` #### `view.panels^config.topContainer` `**`topContainer`**?: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)` By default, panels will be placed inside the editor's DOM structure. You can use this option to override where panels with `top: true` are placed.

#### `view.panels^config.bottomContainer`
`**`bottomContainer`**?: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)`


Override where panels with `top: false` are placed.


#### `view.showDialog`
`**`showDialog`**(`view`: `EditorView`, `config`: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) → {close: `StateEffect`, result: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)}`


Show a panel above or below the editor to show the user a message or prompt them for input. Returns an effect that can be dispatched to close the dialog, and a promise that resolves when the dialog is closed or a form inside of it is submitted. You are encouraged, if your handling of the result of the promise dispatches a transaction, to include the `close` effect in it. If you don't, this function will automatically dispatch a separate transaction right after. #### `view.showDialog^config` `**`config`**` #### `view.showDialog^config.content` `**`content`**?: fn(`view`: `EditorView`, `close`: fn()) → [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)` A function to render the content of the dialog. The result should contain at least one `` element. Submit handlers and a handler for the Escape key will be added to the form. If this is not given, the `label`, `input`, and `submitLabel` fields will be used to create a simple form for you.

#### `view.showDialog^config.label`
`**`label`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


When `content` isn't given, this provides the text shown in the dialog.

#### `view.showDialog^config.input`
`**`input`**?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)`


The attributes for an input element shown next to the label. If not given, no input element is added.

#### `view.showDialog^config.submitLabel`
`**`submitLabel`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The label for the button that submits the form. Defaults to `"OK"`.

#### `view.showDialog^config.class`
`**`class`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Extra classes to add to the panel.

#### `view.showDialog^config.focus`
`**`focus`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


A query selector to find the field that should be focused when the dialog is opened. When set to true, this picks the first `` or `` element in the form.

#### `view.showDialog^config.top`
`**`top`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, dialogs are shown below the editor. Set this to `true` to have it show up at the top.


#### `view.getDialog`
`**`getDialog`**(`view`: `EditorView`, `className`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → `Panel` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Find the ``Panel`` for an open dialog, using a class name as identifier.


### Layers


Layers are sets of DOM elements drawn over or below the document text. They can be useful for displaying user interface elements that don't take up space and shouldn't influence line wrapping, such as additional cursors.


Note that, being outside of the regular DOM order, such elements are invisible to screen readers. Make sure to also `provide` any important information they convey in an accessible way.


#### `view.layer`
`**`layer`**(`config`: Object) → `Extension``


Define a layer. #### `view.layer^config` `**`config`**` #### `view.layer^config.above` `**`above`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` Determines whether this layer is shown above or below the text.

#### `view.layer^config.class`
`**`class`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


When given, this class is added to the DOM element that will wrap the markers.

#### `view.layer^config.update`
`**`update`**(`update`: `ViewUpdate`, `layer`: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Called on every view update. Returning true triggers a marker update (a call to `markers` and drawing of those markers).

#### `view.layer^config.updateOnDocViewUpdate`
`**`updateOnDocViewUpdate`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether to update this layer every time the document view changes. Defaults to true.

#### `view.layer^config.markers`
`**`markers`**(`view`: `EditorView`) → readonly `LayerMarker`[]`


Build a set of markers for this layer, and measure their dimensions.

#### `view.layer^config.mount`
`**`mount`**?: fn(`layer`: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement), `view`: `EditorView`)`


If given, this is called when the layer is created.

#### `view.layer^config.destroy`
`**`destroy`**?: fn(`layer`: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement), `view`: `EditorView`)`


If given, called when the layer is removed from the editor or the entire editor is destroyed.


#### `view.LayerMarker`
#### `interface` LayerMarker


Markers shown in a `layer` must conform to this interface. They are created in a measuring phase, and have to contain all their positioning information, so that they can be drawn without further DOM layout reading. Markers are automatically absolutely positioned. Their parent element has the same top-left corner as the document, so they should be positioned relative to the document. #### `view.LayerMarker.eq` `**`eq`**(`other`: `LayerMarker`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` Compare this marker to a marker of the same type. Used to avoid unnecessary redraws.

#### `view.LayerMarker.draw`
`**`draw`**() → [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)`


Draw the marker to the DOM.

#### `view.LayerMarker.update`
`**`update`**?: fn(`dom`: [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement), `oldMarker`: `LayerMarker`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Update an existing marker of this type to this marker.


#### `view.RectangleMarker`
#### `class` RectangleMarker `implements LayerMarker`


Implementation of ``LayerMarker`` that creates a rectangle at a given set of coordinates. #### `view.RectangleMarker.constructor` `new **`RectangleMarker`**(`className`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `left`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `top`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `width`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null), `height`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))` Create a marker with the given class and dimensions. If `width` is null, the DOM element will get no width style.

#### `view.RectangleMarker.left`
`**`left`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The left position of the marker (in pixels, document-relative).

#### `view.RectangleMarker.top`
`**`top`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The top position of the marker.

#### `view.RectangleMarker.width`
`**`width`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


The width of the marker, or null if it shouldn't get a width assigned.

#### `view.RectangleMarker.height`
`**`height`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The height of the marker.

#### `view.RectangleMarker^forRange`
`static **`forRange`**(`view`: `EditorView`, `className`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `range`: `SelectionRange`) → readonly `RectangleMarker`[]`


Create a set of rectangles for the given selection range, assigning them theclass`className`. Will create a single rectangle for empty ranges, and a set of selection-style rectangles covering the range's content (in a bidi-aware way) for non-empty ones.


### Rectangular Selection


#### `view.rectangularSelection`
`**`rectangularSelection`**(`options`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) → `Extension``


Create an extension that enables rectangular selections. By default, it will react to left mouse drag with the Alt key held down. When such a selection occurs, the text within the rectangle that was dragged over will be selected, as one selection `range` per line. #### `view.rectangularSelection^options` `**`options`**` #### `view.rectangularSelection^options.eventFilter` `**`eventFilter`**?: fn(`event`: [MouseEvent](https://developer.mozilla.org/en/docs/DOM/MouseEvent)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` A custom predicate function, which takes a `mousedown` event and returns true if it should be used for rectangular selection.


#### `view.crosshairCursor`
`**`crosshairCursor`**(`options`?: {key?: "Alt" | "Control" | "Shift" | "Meta"} = {}) → `Extension``


Returns an extension that turns the pointer cursor into a crosshair when a given modifier key, defaulting to Alt, is held down. Can serve as a visual hint that rectangular selection is going to happen when paired with ``rectangularSelection``.