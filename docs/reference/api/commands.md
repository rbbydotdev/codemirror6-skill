# @codemirror/commands

## @codemirror/commands

This package exports a collection of generic editing commands, along with key bindings for a lot of them.


### Keymaps


#### `commands.standardKeymap`
`**`standardKeymap`**: readonly `KeyBinding`[]`


An array of key bindings closely sticking to platform-standard or widely used bindings. (This includes the bindings from ``emacsStyleKeymap``, with their `key` property changed to `mac`.) - ArrowLeft: ``cursorCharLeft`` (``selectCharLeft`` with Shift) - ArrowRight: ``cursorCharRight`` (``selectCharRight`` with Shift) - Ctrl-ArrowLeft (Alt-ArrowLeft on macOS): ``cursorGroupLeft`` (``selectGroupLeft`` with Shift) - Ctrl-ArrowRight (Alt-ArrowRight on macOS): ``cursorGroupRight`` (``selectGroupRight`` with Shift) - Cmd-ArrowLeft (on macOS): ``cursorLineStart`` (``selectLineStart`` with Shift) - Cmd-ArrowRight (on macOS): ``cursorLineEnd`` (``selectLineEnd`` with Shift) - ArrowUp: ``cursorLineUp`` (``selectLineUp`` with Shift) - ArrowDown: ``cursorLineDown`` (``selectLineDown`` with Shift) - Cmd-ArrowUp (on macOS): ``cursorDocStart`` (``selectDocStart`` with Shift) - Cmd-ArrowDown (on macOS): ``cursorDocEnd`` (``selectDocEnd`` with Shift) - Ctrl-ArrowUp (on macOS): ``cursorPageUp`` (``selectPageUp`` with Shift) - Ctrl-ArrowDown (on macOS): ``cursorPageDown`` (``selectPageDown`` with Shift) - PageUp: ``cursorPageUp`` (``selectPageUp`` with Shift) - PageDown: ``cursorPageDown`` (``selectPageDown`` with Shift) - Home: ``cursorLineBoundaryBackward`` (``selectLineBoundaryBackward`` with Shift) - End: ``cursorLineBoundaryForward`` (``selectLineBoundaryForward`` with Shift) - Ctrl-Home (Cmd-Home on macOS): ``cursorDocStart`` (``selectDocStart`` with Shift) - Ctrl-End (Cmd-Home on macOS): ``cursorDocEnd`` (``selectDocEnd`` with Shift) - Enter and Shift-Enter: ``insertNewlineAndIndent`` - Ctrl-a (Cmd-a on macOS): ``selectAll`` - Backspace: ``deleteCharBackward`` - Delete: ``deleteCharForward`` - Ctrl-Backspace (Alt-Backspace on macOS): ``deleteGroupBackward`` - Ctrl-Delete (Alt-Delete on macOS): ``deleteGroupForward`` - Cmd-Backspace (macOS): ``deleteLineBoundaryBackward``. - Cmd-Delete (macOS): ``deleteLineBoundaryForward``.


#### `commands.defaultKeymap`
`**`defaultKeymap`**: readonly `KeyBinding`[]`


The default keymap. Includes all bindings from ``standardKeymap`` plus the following: - Alt-ArrowLeft (Ctrl-ArrowLeft on macOS): ``cursorSyntaxLeft`` (``selectSyntaxLeft`` with Shift) - Alt-ArrowRight (Ctrl-ArrowRight on macOS): ``cursorSyntaxRight`` (``selectSyntaxRight`` with Shift) - Alt-ArrowUp: ``moveLineUp`` - Alt-ArrowDown: ``moveLineDown`` - Shift-Alt-ArrowUp: ``copyLineUp`` - Shift-Alt-ArrowDown: ``copyLineDown`` - Ctrl-Alt-ArrowUp (Cmd-Alt-ArrowUp on macOS): ``addCursorAbove``. - Ctrl-Alt-ArrowDown (Cmd-Alt-ArrowDown on macOS): ``addCursorBelow``. - Escape: ``simplifySelection`` - Ctrl-Enter (Cmd-Enter on macOS): ``insertBlankLine`` - Alt-l (Ctrl-l on macOS): ``selectLine`` - Ctrl-i (Cmd-i on macOS): ``selectParentSyntax`` - Ctrl-[ (Cmd-[ on macOS): ``indentLess`` - Ctrl-] (Cmd-] on macOS): ``indentMore`` - Ctrl-Alt-\ (Cmd-Alt-\ on macOS): ``indentSelection`` - Shift-Ctrl-k (Shift-Cmd-k on macOS): ``deleteLine`` - Shift-Ctrl-\ (Shift-Cmd-\ on macOS): ``cursorMatchingBracket`` - Ctrl-/ (Cmd-/ on macOS): ``toggleComment``. - Shift-Alt-a: ``toggleBlockComment``. - Ctrl-m (Alt-Shift-m on macOS): ``toggleTabFocusMode``.


#### `commands.emacsStyleKeymap`
`**`emacsStyleKeymap`**: readonly `KeyBinding`[]`


Array of key bindings containing the Emacs-style bindings that are available on macOS by default. - Ctrl-b: ``cursorCharLeft`` (``selectCharLeft`` with Shift) - Ctrl-f: ``cursorCharRight`` (``selectCharRight`` with Shift) - Ctrl-p: ``cursorLineUp`` (``selectLineUp`` with Shift) - Ctrl-n: ``cursorLineDown`` (``selectLineDown`` with Shift) - Ctrl-a: ``cursorLineStart`` (``selectLineStart`` with Shift) - Ctrl-e: ``cursorLineEnd`` (``selectLineEnd`` with Shift) - Ctrl-d: ``deleteCharForward`` - Ctrl-h: ``deleteCharBackward`` - Ctrl-k: ``deleteToLineEnd`` - Ctrl-Alt-h: ``deleteGroupBackward`` - Ctrl-o: ``splitLine`` - Ctrl-t: ``transposeChars`` - Ctrl-v: ``cursorPageDown`` - Alt-v: ``cursorPageUp``


#### `commands.indentWithTab`
`**`indentWithTab`**: `KeyBinding``


A binding that binds Tab to ``indentMore`` and Shift-Tab to ``indentLess``. Please see the [Tab example](../../examples/tab/) before using this.


### Selection


#### `commands.simplifySelection`
`**`simplifySelection`**: `StateCommand``


Simplify the current selection. When multiple ranges are selected, reduce it to its main range. Otherwise, if the selection is non-empty, convert it to a cursor selection.


#### By character


#### `commands.cursorCharLeft`
`**`cursorCharLeft`**: `Command``


Move the selection one character to the left (which is backward in left-to-right text, forward in right-to-left text).


#### `commands.selectCharLeft`
`**`selectCharLeft`**: `Command``


Move the selection head one character to the left, while leaving the anchor in place.


#### `commands.cursorCharRight`
`**`cursorCharRight`**: `Command``


Move the selection one character to the right.


#### `commands.selectCharRight`
`**`selectCharRight`**: `Command``


Move the selection head one character to the right.


#### `commands.cursorCharForward`
`**`cursorCharForward`**: `Command``


Move the selection one character forward.


#### `commands.selectCharForward`
`**`selectCharForward`**: `Command``


Move the selection head one character forward.


#### `commands.cursorCharBackward`
`**`cursorCharBackward`**: `Command``


Move the selection one character backward.


#### `commands.selectCharBackward`
`**`selectCharBackward`**: `Command``


Move the selection head one character backward.


#### `commands.cursorCharForwardLogical`
`**`cursorCharForwardLogical`**: `StateCommand``


Move the selection one character forward, in logical (non-text-direction-aware) string index order.


#### `commands.selectCharForwardLogical`
`**`selectCharForwardLogical`**: `StateCommand``


Move the selection head one character forward by logical (non-direction aware) string index order.


#### `commands.cursorCharBackwardLogical`
`**`cursorCharBackwardLogical`**: `StateCommand``


Move the selection one character backward, in logical string index order.


#### `commands.selectCharBackwardLogical`
`**`selectCharBackwardLogical`**: `StateCommand``


Move the selection head one character backward by logical string index order.


#### By group


#### `commands.cursorGroupLeft`
`**`cursorGroupLeft`**: `Command``


Move the selection to the left across one group of word or non-word (but also non-space) characters.


#### `commands.selectGroupLeft`
`**`selectGroupLeft`**: `Command``


Move the selection head one `group` to the left.


#### `commands.cursorGroupRight`
`**`cursorGroupRight`**: `Command``


Move the selection one group to the right.


#### `commands.selectGroupRight`
`**`selectGroupRight`**: `Command``


Move the selection head one group to the right.


#### `commands.cursorGroupForward`
`**`cursorGroupForward`**: `Command``


Move the selection one group forward.


#### `commands.selectGroupForward`
`**`selectGroupForward`**: `Command``


Move the selection head one group forward.


#### `commands.cursorGroupBackward`
`**`cursorGroupBackward`**: `Command``


Move the selection one group backward.


#### `commands.selectGroupBackward`
`**`selectGroupBackward`**: `Command``


Move the selection head one group backward.


#### `commands.cursorGroupForwardWin`
`**`cursorGroupForwardWin`**: `Command``


Move the cursor one group forward in the default Windows style, where it moves to the start of the next group.


#### `commands.selectGroupForwardWin`
`**`selectGroupForwardWin`**: `Command``


Move the selection head one group forward in the default Windows style, skipping to the start of the next group.


#### `commands.cursorSubwordForward`
`**`cursorSubwordForward`**: `Command``


Move the selection one group or camel-case subword forward.


#### `commands.selectSubwordForward`
`**`selectSubwordForward`**: `Command``


Move the selection head one group or camel-case subword forward.


#### `commands.cursorSubwordBackward`
`**`cursorSubwordBackward`**: `Command``


Move the selection one group or camel-case subword backward.


#### `commands.selectSubwordBackward`
`**`selectSubwordBackward`**: `Command``


Move the selection head one group or subword backward.


#### Vertical motion


#### `commands.cursorLineUp`
`**`cursorLineUp`**: `Command``


Move the selection one line up.


#### `commands.selectLineUp`
`**`selectLineUp`**: `Command``


Move the selection head one line up.


#### `commands.cursorLineDown`
`**`cursorLineDown`**: `Command``


Move the selection one line down.


#### `commands.selectLineDown`
`**`selectLineDown`**: `Command``


Move the selection head one line down.


#### `commands.cursorPageUp`
`**`cursorPageUp`**: `Command``


Move the selection one page up.


#### `commands.selectPageUp`
`**`selectPageUp`**: `Command``


Move the selection head one page up.


#### `commands.cursorPageDown`
`**`cursorPageDown`**: `Command``


Move the selection one page down.


#### `commands.selectPageDown`
`**`selectPageDown`**: `Command``


Move the selection head one page down.


#### `commands.addCursorAbove`
`**`addCursorAbove`**: `Command``


Expand the selection by adding a cursor above the heads of currently selected ranges.


#### `commands.addCursorBelow`
`**`addCursorBelow`**: `Command``


Expand the selection by adding a cursor below the heads of currently selected ranges.


#### By line boundary


#### `commands.cursorLineBoundaryForward`
`**`cursorLineBoundaryForward`**: `Command``


Move the selection to the next line wrap point, or to the end of the line if there isn't one left on this line.


#### `commands.selectLineBoundaryForward`
`**`selectLineBoundaryForward`**: `Command``


Move the selection head to the next line boundary.


#### `commands.cursorLineBoundaryBackward`
`**`cursorLineBoundaryBackward`**: `Command``


Move the selection to previous line wrap point, or failing that to the start of the line. If the line is indented, and the cursor isn't already at the end of the indentation, this will move to the end of the indentation instead of the start of the line.


#### `commands.selectLineBoundaryBackward`
`**`selectLineBoundaryBackward`**: `Command``


Move the selection head to the previous line boundary.


#### `commands.cursorLineBoundaryLeft`
`**`cursorLineBoundaryLeft`**: `Command``


Move the selection one line wrap point to the left.


#### `commands.selectLineBoundaryLeft`
`**`selectLineBoundaryLeft`**: `Command``


Move the selection head one line boundary to the left.


#### `commands.cursorLineBoundaryRight`
`**`cursorLineBoundaryRight`**: `Command``


Move the selection one line wrap point to the right.


#### `commands.selectLineBoundaryRight`
`**`selectLineBoundaryRight`**: `Command``


Move the selection head one line boundary to the right.


#### `commands.cursorLineStart`
`**`cursorLineStart`**: `Command``


Move the selection to the start of the line.


#### `commands.selectLineStart`
`**`selectLineStart`**: `Command``


Move the selection head to the start of the line.


#### `commands.cursorLineEnd`
`**`cursorLineEnd`**: `Command``


Move the selection to the end of the line.


#### `commands.selectLineEnd`
`**`selectLineEnd`**: `Command``


Move the selection head to the end of the line.


#### `commands.selectLine`
`**`selectLine`**: `StateCommand``


Expand the selection to cover entire lines.


#### By document boundary


#### `commands.cursorDocStart`
`**`cursorDocStart`**: `StateCommand``


Move the selection to the start of the document.


#### `commands.selectDocStart`
`**`selectDocStart`**: `StateCommand``


Move the selection head to the start of the document.


#### `commands.cursorDocEnd`
`**`cursorDocEnd`**: `StateCommand``


Move the selection to the end of the document.


#### `commands.selectDocEnd`
`**`selectDocEnd`**: `StateCommand``


Move the selection head to the end of the document.


#### `commands.selectAll`
`**`selectAll`**: `StateCommand``


Select the entire document.


#### By syntax


#### `commands.cursorSyntaxLeft`
`**`cursorSyntaxLeft`**: `Command``


Move the cursor over the next syntactic element to the left.


#### `commands.selectSyntaxLeft`
`**`selectSyntaxLeft`**: `Command``


Move the selection head over the next syntactic element to the left.


#### `commands.cursorSyntaxRight`
`**`cursorSyntaxRight`**: `Command``


Move the cursor over the next syntactic element to the right.


#### `commands.selectSyntaxRight`
`**`selectSyntaxRight`**: `Command``


Move the selection head over the next syntactic element to the right.


#### `commands.selectParentSyntax`
`**`selectParentSyntax`**: `StateCommand``


Select the next syntactic construct that is larger than the selection. Note that this will only work insofar as the language `provider` you use builds up a full syntax tree.


#### `commands.cursorMatchingBracket`
`**`cursorMatchingBracket`**: `StateCommand``


Move the selection to the bracket matching the one it is currently on, if any.


#### `commands.selectMatchingBracket`
`**`selectMatchingBracket`**: `StateCommand``


Extend the selection to the bracket matching the one the selection head is currently on, if any.


### Deletion


#### `commands.deleteCharBackward`
`**`deleteCharBackward`**: `Command``


Delete the selection, or, for cursor selections, the character or indentation unit before the cursor.


#### `commands.deleteCharBackwardStrict`
`**`deleteCharBackwardStrict`**: `Command``


Delete the selection or the character before the cursor. Does not implement any extended behavior like deleting whole indentation units in one go.


#### `commands.deleteCharForward`
`**`deleteCharForward`**: `Command``


Delete the selection or the character after the cursor.


#### `commands.deleteGroupBackward`
`**`deleteGroupBackward`**: `StateCommand``


Delete the selection or backward until the end of the next `group`, only skipping groups of whitespace when they consist of a single space.


#### `commands.deleteGroupForward`
`**`deleteGroupForward`**: `StateCommand``


Delete the selection or forward until the end of the next group.


#### `commands.deleteGroupForwardWin`
`**`deleteGroupForwardWin`**: `Command``


Variant of ``deleteGroupForward`` that uses the Windows convention of also deleting the whitespace after a word.


#### `commands.deleteToLineStart`
`**`deleteToLineStart`**: `Command``


Delete the selection, or, if it is a cursor selection, delete to the start of the line. If the cursor is directly at the start of the line, delete the line break before it.


#### `commands.deleteToLineEnd`
`**`deleteToLineEnd`**: `Command``


Delete the selection, or, if it is a cursor selection, delete to the end of the line. If the cursor is directly at the end of the line, delete the line break after it.


#### `commands.deleteLineBoundaryBackward`
`**`deleteLineBoundaryBackward`**: `Command``


Delete the selection, or, if it is a cursor selection, delete to the start of the line or the next line wrap before the cursor.


#### `commands.deleteLineBoundaryForward`
`**`deleteLineBoundaryForward`**: `Command``


Delete the selection, or, if it is a cursor selection, delete to the end of the line or the next line wrap after the cursor.


#### `commands.deleteTrailingWhitespace`
`**`deleteTrailingWhitespace`**: `StateCommand``


Delete all whitespace directly before a line end from the document.


### Line manipulation


#### `commands.splitLine`
`**`splitLine`**: `StateCommand``


Replace each selection range with a line break, leaving the cursor on the line before the break.


#### `commands.moveLineUp`
`**`moveLineUp`**: `StateCommand``


Move the selected lines up one line.


#### `commands.moveLineDown`
`**`moveLineDown`**: `StateCommand``


Move the selected lines down one line.


#### `commands.copyLineUp`
`**`copyLineUp`**: `StateCommand``


Create a copy of the selected lines. Keep the selection in the top copy.


#### `commands.copyLineDown`
`**`copyLineDown`**: `StateCommand``


Create a copy of the selected lines. Keep the selection in the bottom copy.


#### `commands.deleteLine`
`**`deleteLine`**: `Command``


Delete selected lines.


### Indentation


#### `commands.indentSelection`
`**`indentSelection`**: `StateCommand``


Auto-indent the selected lines. This uses the `indentation service facet` as source for auto-indent information.


#### `commands.indentMore`
`**`indentMore`**: `StateCommand``


Add a `unit` of indentation to all selected lines.


#### `commands.indentLess`
`**`indentLess`**: `StateCommand``


Remove a `unit` of indentation from all selected lines.


#### `commands.insertTab`
`**`insertTab`**: `StateCommand``


Insert a tab character at the cursor or, if something is selected, use ``indentMore`` to indent the entire selection.


### Character Manipulation


#### `commands.transposeChars`
`**`transposeChars`**: `StateCommand``


Flip the characters before and after the cursor(s).


#### `commands.insertNewline`
`**`insertNewline`**: `StateCommand``


Replace the selection with a newline.


#### `commands.insertNewlineAndIndent`
`**`insertNewlineAndIndent`**: `StateCommand``


Replace the selection with a newline and indent the newly created line(s). If the current line consists only of whitespace, this will also delete that whitespace. When the cursor is between matching brackets, an additional newline will be inserted after the cursor.


#### `commands.insertNewlineKeepIndent`
`**`insertNewlineKeepIndent`**: `StateCommand``


Replace the selection with a newline and the same amount of indentation as the line above.


#### `commands.insertBlankLine`
`**`insertBlankLine`**: `StateCommand``


Create a blank, indented line below the current line.


### Undo History


#### `commands.history`
`**`history`**(`config`?: Object = {}) → `Extension``


Create a history extension with the given configuration. #### `commands.history^config` `**`config`**` #### `commands.history^config.minDepth` `**`minDepth`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The minimum depth (amount of events) to store. Defaults to 100.

#### `commands.history^config.newGroupDelay`
`**`newGroupDelay`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The maximum time (in milliseconds) that adjacent events can be apart and still be grouped together. Defaults to 500.

#### `commands.history^config.joinToEvent`
`**`joinToEvent`**?: fn(`tr`: `Transaction`, `isAdjacent`: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, when close enough together in time, changes are joined into an existing undo event if they touch any of the changed ranges from that event. You can pass a custom predicate here to influence that logic.


#### `commands.historyKeymap`
`**`historyKeymap`**: readonly `KeyBinding`[]`


Default key bindings for the undo history. - Mod-z: ``undo``. - Mod-y (Mod-Shift-z on macOS) + Ctrl-Shift-z on Linux: ``redo``. - Mod-u: ``undoSelection``. - Alt-u (Mod-Shift-u on macOS): ``redoSelection``.


#### `commands.historyField`
`**`historyField`**: `StateField``


The state field used to store the history data. Should probably only be used when you want to `serialize` or `deserialize` state objects in a way that preserves history.


#### `commands.undo`
`**`undo`**: `StateCommand``


Undo a single group of history events. Returns false if no group was available.


#### `commands.redo`
`**`redo`**: `StateCommand``


Redo a group of history events. Returns false if no group was available.


#### `commands.undoSelection`
`**`undoSelection`**: `StateCommand``


Undo a change or selection change.


#### `commands.redoSelection`
`**`redoSelection`**: `StateCommand``


Redo a change or selection change.


#### `commands.undoDepth`
`**`undoDepth`**(`state`: `EditorState`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The amount of undoable change events available in a given state.


#### `commands.redoDepth`
`**`redoDepth`**(`state`: `EditorState`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The amount of redoable change events available in a given state.


#### `commands.isolateHistory`
`**`isolateHistory`**: `AnnotationType``


Transaction annotation that will prevent that transaction from being combined with other transactions in the undo history. Given `"before"`, it'll prevent merging with previous transactions. With `"after"`, subsequent transactions won't be combined with this one. With `"full"`, the transaction is isolated on both sides.


#### `commands.invertedEffects`
`**`invertedEffects`**: `Facet`[]>`


This facet provides a way to register functions that, given a transaction, provide a set of effects that the history should store when inverting the transaction. This can be used to integrate some kinds of effects in the history, so that they can be undone (and redone again).


### Commenting and Uncommenting


#### `commands.CommentTokens`
#### `interface` CommentTokens


An object of this type can be provided as `language data` under a `"commentTokens"` property to configure comment syntax for a language. #### `commands.CommentTokens.block` `**`block`**?: {open: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), close: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)}` The block comment syntax, if any. For example, for HTML you'd provide `{open: ""}`.

#### `commands.CommentTokens.line`
`**`line`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The line comment syntax. For example `"//"`.


#### `commands.toggleComment`
`**`toggleComment`**: `StateCommand``


Comment or uncomment the current selection. Will use line comments if available, otherwise falling back to block comments.


#### `commands.toggleLineComment`
`**`toggleLineComment`**: `StateCommand``


Comment or uncomment the current selection using line comments. The line comment syntax is taken from the ``commentTokens`` `language data`.


#### `commands.lineComment`
`**`lineComment`**: `StateCommand``


Comment the current selection using line comments.


#### `commands.lineUncomment`
`**`lineUncomment`**: `StateCommand``


Uncomment the current selection using line comments.


#### `commands.toggleBlockComment`
`**`toggleBlockComment`**: `StateCommand``


Comment or uncomment the current selection using block comments. The block comment syntax is taken from the ``commentTokens`` `language data`.


#### `commands.blockComment`
`**`blockComment`**: `StateCommand``


Comment the current selection using block comments.


#### `commands.blockUncomment`
`**`blockUncomment`**: `StateCommand``


Uncomment the current selection using block comments.


#### `commands.toggleBlockCommentByLine`
`**`toggleBlockCommentByLine`**: `StateCommand``


Comment or uncomment the lines around the current selection using block comments.


### Tab Focus Mode


#### `commands.toggleTabFocusMode`
`**`toggleTabFocusMode`**: `Command``


Enables or disables `tab-focus mode`. While on, this prevents the editor's key bindings from capturing Tab or Shift-Tab, making it possible for the user to move focus out of the editor with the keyboard.


#### `commands.temporarilySetTabFocusMode`
`**`temporarilySetTabFocusMode`**: `Command``


Temporarily enables `tab-focus mode` for two seconds or until another key is pressed.