# @codemirror/lint

## @codemirror/lint


#### `lint.lintKeymap`
`**`lintKeymap`**: readonly `KeyBinding`[]`


A set of default key bindings for the lint functionality. - Ctrl-Shift-m (Cmd-Shift-m on macOS): ``openLintPanel`` - F8: ``nextDiagnostic``


#### `lint.Diagnostic`
#### `interface` Diagnostic


Describes a problem or hint for a piece of code. #### `lint.Diagnostic.from` `**`from`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The start position of the relevant text.

#### `lint.Diagnostic.to`
`**`to`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The end position. May be equal to `from`, though actually covering text is preferable.

#### `lint.Diagnostic.severity`
`**`severity`**: "error" | "hint" | "info" | "warning"`


The severity of the problem. This will influence how it is displayed.

#### `lint.Diagnostic.markClass`
`**`markClass`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


When given, add an extra CSS class to parts of the code that this diagnostic applies to.

#### `lint.Diagnostic.source`
`**`source`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


An optional source string indicating where the diagnostic is coming from. You can put the name of your linter here, if applicable.

#### `lint.Diagnostic.message`
`**`message`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The message associated with this diagnostic.

#### `lint.Diagnostic.renderMessage`
`**`renderMessage`**?: fn(`view`: `EditorView`) → [Node](https://developer.mozilla.org/en/docs/DOM/Node)`


An optional custom rendering function that displays the message as a DOM node.

#### `lint.Diagnostic.actions`
`**`actions`**?: readonly `Action`[]`


An optional array of actions that can be taken on this diagnostic.


#### `lint.Action`
#### `interface` Action


An action associated with a diagnostic. #### `lint.Action.name` `**`name`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` The label to show to the user. Should be relatively short.

#### `lint.Action.markClass`
`**`markClass`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


When given, add an extra CSS class to the action button.

#### `lint.Action.apply`
`**`apply`**(`view`: `EditorView`, `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))`


The function to call when the user activates this action. Is given the diagnostic's *current* position, which may have changed since the creation of the diagnostic, due to editing.


#### `lint.linter`
`**`linter`**(`source`: `LintSource` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null), `config`?: Object = {}) → `Extension``


Given a diagnostic source, this function returns an extension that enables linting with that source. It will be called whenever the editor is idle (after its content changed). Note that settings given here will apply to all linters active in the editor. If `null` is given as source, this only configures the lint extension. #### `lint.linter^config` `**`config`**` #### `lint.linter^config.delay` `**`delay`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` Time to wait (in milliseconds) after a change before running the linter. Defaults to 750ms.

#### `lint.linter^config.needsRefresh`
`**`needsRefresh`**?: fn(`update`: `ViewUpdate`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Optional predicate that can be used to indicate when diagnostics need to be recomputed. Linting is always re-done on document changes.

#### `lint.linter^config.markerFilter`
`**`markerFilter`**?: fn(`diagnostics`: readonly `Diagnostic`[], `state`: `EditorState`) → `Diagnostic`[]`


Optional filter to determine which diagnostics produce markers in the content.

#### `lint.linter^config.tooltipFilter`
`**`tooltipFilter`**?: fn(`diagnostics`: readonly `Diagnostic`[], `state`: `EditorState`) → `Diagnostic`[]`


Filter applied to a set of diagnostics shown in a tooltip. No tooltip will appear if the empty set is returned.

#### `lint.linter^config.hideOn`
`**`hideOn`**?: fn(`tr`: `Transaction`, `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Can be used to control what kind of transactions cause lint hover tooltips associated with the given document range to be hidden. By default any transactions that changes the line around the range will hide it. Returning null falls back to this behavior.

#### `lint.linter^config.autoPanel`
`**`autoPanel`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When enabled (defaults to off), this will cause the lint panel to automatically open when diagnostics are found, and close when all diagnostics are resolved or removed.


#### `lint.LintSource`
`type **`LintSource`** = fn(`view`: `EditorView`) → readonly `Diagnostic`[] | [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)`


The type of a function that produces diagnostics.


#### `lint.diagnosticCount`
`**`diagnosticCount`**(`state`: `EditorState`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Returns the number of active lint diagnostics in the given state.


#### `lint.forceLinting`
`**`forceLinting`**(`view`: `EditorView`)`


Forces any linters `configured` to run when the editor is idle to run right away.


#### `lint.openLintPanel`
`**`openLintPanel`**: `Command``


Command to open and focus the lint panel.


#### `lint.closeLintPanel`
`**`closeLintPanel`**: `Command``


Command to close the lint panel, when open.


#### `lint.nextDiagnostic`
`**`nextDiagnostic`**: `Command``


Move the selection to the next diagnostic.


#### `lint.previousDiagnostic`
`**`previousDiagnostic`**: `Command``


Move the selection to the previous diagnostic.


#### `lint.setDiagnostics`
`**`setDiagnostics`**(`state`: `EditorState`, `diagnostics`: readonly `Diagnostic`[]) → `TransactionSpec``


Returns a transaction spec which updates the current set of diagnostics, and enables the lint extension if if wasn't already active.


#### `lint.setDiagnosticsEffect`
`**`setDiagnosticsEffect`**: `StateEffectType``


The state effect that updates the set of active diagnostics. Can be useful when writing an extension that needs to track these.


#### `lint.forEachDiagnostic`
`**`forEachDiagnostic`**(`state`: `EditorState`, `f`: fn(`d`: `Diagnostic`, `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)))`


Iterate over the marked diagnostics for the given editor state, calling `f` for each of them. Note that, if the document changed since the diagnostics were created, the `Diagnostic` object will hold the original outdated position, whereas the `to` and `from` arguments hold the diagnostic's current position.


#### `lint.lintGutter`
`**`lintGutter`**(`config`?: Object = {}) → `Extension``


Returns an extension that installs a gutter showing markers for each line that has diagnostics, which can be hovered over to see the diagnostics. #### `lint.lintGutter^config` `**`config`**` #### `lint.lintGutter^config.hoverTime` `**`hoverTime`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The delay before showing a tooltip when hovering over a lint gutter marker.

#### `lint.lintGutter^config.markerFilter`
`**`markerFilter`**?: fn(`diagnostics`: readonly `Diagnostic`[], `state`: `EditorState`) → `Diagnostic`[]`


Optional filter determining which diagnostics show a marker in the gutter.

#### `lint.lintGutter^config.tooltipFilter`
`**`tooltipFilter`**?: fn(`diagnostics`: readonly `Diagnostic`[], `state`: `EditorState`) → `Diagnostic`[]`


Optional filter for diagnostics displayed in a tooltip, which can also be used to prevent a tooltip appearing.