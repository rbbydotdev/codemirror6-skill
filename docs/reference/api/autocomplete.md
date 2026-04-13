# @codemirror/autocomplete

## @codemirror/autocomplete


#### `autocomplete.Completion`
#### `interface` Completion


Objects type used to represent individual completions. #### `autocomplete.Completion.label` `**`label`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` The label to show in the completion picker. This is what input is matched against to determine whether a completion matches (and how well it matches).

#### `autocomplete.Completion.displayLabel`
`**`displayLabel`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


An optional override for the completion's visible label. When using this, matched characters will only be highlighted if you provide a ``getMatch`` function.

#### `autocomplete.Completion.sortText`
`**`sortText`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Overrides the text that is used to sort completions. Will default to `label` if not given.

#### `autocomplete.Completion.detail`
`**`detail`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


An optional short piece of information to show (with a different style) after the label.

#### `autocomplete.Completion.info`
`**`info`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | fn(`completion`: `Completion`) → [Node](https://developer.mozilla.org/en/docs/DOM/Node) | {dom: [Node](https://developer.mozilla.org/en/docs/DOM/Node), destroy?: fn()} | [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Additional info to show when the completion is selected. Can be a plain string or a function that'll render the DOM structure to show when invoked.

#### `autocomplete.Completion.apply`
`**`apply`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | fn(`view`: `EditorView`, `completion`: `Completion`, `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))`


How to apply the completion. The default is to replace it with its `label`. When this holds a string, the completion range is replaced by that string. When it is a function, that function is called to perform the completion. If it fires a transaction, it is responsible for adding the ``pickedCompletion`` annotation to it.

#### `autocomplete.Completion.type`
`**`type`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The type of the completion. This is used to pick an icon to show for the completion. Icons are styled with a CSS class created by appending the type name to `"cm-completionIcon-"`. You can define or restyle icons by defining these selectors. The base library defines simple icons for `class`, `constant`, `enum`, `function`, `interface`, `keyword`, `method`, `namespace`, `property`, `text`, `type`, and `variable`. Multiple types can be provided by separating them with spaces.

#### `autocomplete.Completion.commitCharacters`
`**`commitCharacters`**?: readonly [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[]`


When this option is selected, and one of these characters is typed, insert the completion before typing the character.

#### `autocomplete.Completion.boost`
`**`boost`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


When given, should be a number from -99 to 99 that adjusts how this completion is ranked compared to other completions that match the input as well as this one. A negative number moves it down the list, a positive number moves it up.

#### `autocomplete.Completion.section`
`**`section`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | `CompletionSection``


Can be used to divide the completion list into sections. Completions in a given section (matched by name) will be grouped together, with a heading above them. Options without section will appear above all sections. A string value is equivalent to a `{name}` object.


#### `autocomplete.CompletionInfo`
`type **`CompletionInfo`** = [Node](https://developer.mozilla.org/en/docs/DOM/Node) | {dom: [Node](https://developer.mozilla.org/en/docs/DOM/Node), destroy?: fn()} | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


The type returned from ``Completion.info``. May be a DOM node, null to indicate there is no info, or an object with an optional `destroy` method that cleans up the node.


#### `autocomplete.CompletionSection`
#### `interface` CompletionSection


Object used to describe a completion `section`. It is recommended to create a shared object used by all the completions in a given section. #### `autocomplete.CompletionSection.name` `**`name`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` The name of the section. If no `render` method is present, this will be displayed above the options.

#### `autocomplete.CompletionSection.header`
`**`header`**?: fn(`section`: `CompletionSection`) → [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)`


An optional function that renders the section header. Since the headers are shown inside a list, you should make sure the resulting element has a `display: list-item` style.

#### `autocomplete.CompletionSection.rank`
`**`rank`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | "dynamic"`


By default, sections are ordered alphabetically by name. To specify an explicit order, `rank` can be used. Sections with a lower rank will be shown above sections with a higher rank. When set to `"dynamic"`, the section's position compared to other dynamic sections depends on the matching score of the best-matching option in the sections.


#### `autocomplete.autocompletion`
`**`autocompletion`**(`config`?: Object = {}) → `Extension``


Returns an extension that enables autocompletion. #### `autocomplete.autocompletion^config` `**`config`**` #### `autocomplete.autocompletion^config.activateOnTyping` `**`activateOnTyping`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` When enabled (defaults to true), autocompletion will start whenever the user types something that can be completed.

#### `autocomplete.autocompletion^config.activateOnCompletion`
`**`activateOnCompletion`**?: fn(`completion`: `Completion`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When given, if a completion that matches the predicate is picked, reactivate completion again as if it was typed normally.

#### `autocomplete.autocompletion^config.activateOnTypingDelay`
`**`activateOnTypingDelay`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The amount of time to wait for further typing before querying completion sources via ``activateOnTyping``. Defaults to 100, which should be fine unless your completion source is very slow and/or doesn't use `validFor`.

#### `autocomplete.autocompletion^config.selectOnOpen`
`**`selectOnOpen`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, when completion opens, the first option is selected and can be confirmed with ``acceptCompletion``. When this is set to false, the completion widget starts with no completion selected, and the user has to explicitly move to a completion before you can confirm one.

#### `autocomplete.autocompletion^config.override`
`**`override`**?: readonly `CompletionSource`[]`


Override the completion sources used. By default, they will be taken from the `"autocomplete"` `language data` (which should hold `completion sources` or arrays of `completions`).

#### `autocomplete.autocompletion^config.closeOnBlur`
`**`closeOnBlur`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Determines whether the completion tooltip is closed when the editor loses focus. Defaults to true.

#### `autocomplete.autocompletion^config.maxRenderedOptions`
`**`maxRenderedOptions`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The maximum number of options to render to the DOM.

#### `autocomplete.autocompletion^config.defaultKeymap`
`**`defaultKeymap`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Set this to false to disable the `default completion keymap`. (This requires you to add bindings to control completion yourself. The bindings should probably have a higher precedence than other bindings for the same keys.)

#### `autocomplete.autocompletion^config.aboveCursor`
`**`aboveCursor`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, completions are shown below the cursor when there is space. Setting this to true will make the extension put the completions above the cursor when possible.

#### `autocomplete.autocompletion^config.tooltipClass`
`**`tooltipClass`**?: fn(`state`: `EditorState`) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


When given, this may return an additional CSS class to add to the completion dialog element.

#### `autocomplete.autocompletion^config.optionClass`
`**`optionClass`**?: fn(`completion`: `Completion`) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


This can be used to add additional CSS classes to completion options.

#### `autocomplete.autocompletion^config.icons`
`**`icons`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, the library will render icons based on the completion's `type` in front of each option. Set this to false to turn that off.

#### `autocomplete.autocompletion^config.addToOptions`
`**`addToOptions`**?: {render: fn(`completion`: `Completion`, `state`: `EditorState`, `view`: `EditorView`) → [Node](https://developer.mozilla.org/en/docs/DOM/Node) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null), position: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}[]`


This option can be used to inject additional content into options. The `render` function will be called for each visible completion, and should produce a DOM node to show. `position` determines where in the DOM the result appears, relative to other added widgets and the standard content. The default icons have position 20, the label position 50, and the detail position 80.

#### `autocomplete.autocompletion^config.positionInfo`
`**`positionInfo`**?: fn(`view`: `EditorView`, `list`: `Rect`, `option`: `Rect`, `info`: `Rect`, `space`: `Rect`) → {style?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), class?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)}`


By default, `info` tooltips are placed to the side of the selected completion. This option can be used to override that. It will be given rectangles for the list of completions, the selected option, the info element, and the availble `tooltip space`, and should return style and/or class strings for the info element.

#### `autocomplete.autocompletion^config.compareCompletions`
`**`compareCompletions`**?: fn(`a`: `Completion`, `b`: `Completion`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The comparison function to use when sorting completions with the same match score. Defaults to using [`localeCompare`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare).

#### `autocomplete.autocompletion^config.filterStrict`
`**`filterStrict`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When set to true (the default is false), turn off fuzzy matching of completions and only show those that start with the text the user typed. Only takes effect for results where ``filter`` isn't false.

#### `autocomplete.autocompletion^config.interactionDelay`
`**`interactionDelay`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


By default, commands relating to an open completion only take effect 75 milliseconds after the completion opened, so that key presses made before the user is aware of the tooltip don't go to the tooltip. This option can be used to configure that delay.

#### `autocomplete.autocompletion^config.updateSyncTime`
`**`updateSyncTime`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


When there are multiple asynchronous completion sources, this controls how long the extension waits for a slow source before displaying results from faster sources. Defaults to 100 milliseconds.


#### `autocomplete.completionStatus`
`**`completionStatus`**(`state`: `EditorState`) → "active" | "pending" | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Get the current completion status. When completions are available, this will return `"active"`. When completions are pending (in the process of being queried), this returns `"pending"`. Otherwise, it returns `null`.


#### `autocomplete.currentCompletions`
`**`currentCompletions`**(`state`: `EditorState`) → readonly `Completion`[]`


Returns the available completions as an array.


#### `autocomplete.selectedCompletion`
`**`selectedCompletion`**(`state`: `EditorState`) → `Completion` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Return the currently selected completion, if any.


#### `autocomplete.selectedCompletionIndex`
`**`selectedCompletionIndex`**(`state`: `EditorState`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Returns the currently selected position in the active completion list, or null if no completions are active.


#### `autocomplete.setSelectedCompletion`
`**`setSelectedCompletion`**(`index`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `StateEffect``


Create an effect that can be attached to a transaction to change the currently selected completion.


#### `autocomplete.pickedCompletion`
`**`pickedCompletion`**: `AnnotationType``


This annotation is added to transactions that are produced by picking a completion.


### Sources


#### `autocomplete.CompletionContext`
#### `class` CompletionContext


An instance of this is passed to completion source functions. #### `autocomplete.CompletionContext.constructor` `new **`CompletionContext`**(`state`: `EditorState`, `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `explicit`: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean), `view`?: `EditorView`)` Create a new completion context. (Mostly useful for testing completion sources—in the editor, the extension will create these for you.)

#### `autocomplete.CompletionContext.state`
`**`state`**: `EditorState``


The editor state that the completion happens in.

#### `autocomplete.CompletionContext.pos`
`**`pos`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The position at which the completion is happening.

#### `autocomplete.CompletionContext.explicit`
`**`explicit`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Indicates whether completion was activated explicitly, or implicitly by typing. The usual way to respond to this is to only return completions when either there is part of a completable entity before the cursor, or `explicit` is true.

#### `autocomplete.CompletionContext.view`
`**`view`**?: `EditorView``


The editor view. May be undefined if the context was created in a situation where there is no such view available, such as in synchronous updates via ``CompletionResult.update`` or when called by test code.

#### `autocomplete.CompletionContext.tokenBefore`
`**`tokenBefore`**(`types`: readonly [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[]) → {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), text: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), type: [NodeType](https://lezer.codemirror.net/docs/ref/#common.NodeType)} | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Get the extent, content, and (if there is a token) type of the token before `this.pos`.

#### `autocomplete.CompletionContext.matchBefore`
`**`matchBefore`**(`expr`: [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)) → {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), text: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)} | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Get the match of the given expression directly before the cursor.

#### `autocomplete.CompletionContext.aborted`
`**`aborted`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Yields true when the query has been aborted. Can be useful in asynchronous queries to avoid doing work that will be ignored.

#### `autocomplete.CompletionContext.addEventListener`
`**`addEventListener`**(`type`: "abort", `listener`: fn(), `options`?: {onDocChange: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)})`


Allows you to register abort handlers, which will be called when the query is `aborted`. By default, running queries will not be aborted for regular typing or backspacing, on the assumption that they are likely to return a result with a ``validFor`` field that allows the result to be used after all. Passing `onDocChange: true` will cause this query to be aborted for any document change.


#### `autocomplete.CompletionResult`
#### `interface` CompletionResult


Interface for objects returned by completion sources. #### `autocomplete.CompletionResult.from` `**`from`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The start of the range that is being completed.

#### `autocomplete.CompletionResult.to`
`**`to`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The end of the range that is being completed. Defaults to the main cursor position.

#### `autocomplete.CompletionResult.options`
`**`options`**: readonly `Completion`[]`


The completions returned. These don't have to be compared with the input by the source—the autocompletion system will do its own matching (against the text between `from` and `to`) and sorting.

#### `autocomplete.CompletionResult.validFor`
`**`validFor`**?: [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) | fn(`text`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `state`: `EditorState`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When given, further typing or deletion that causes the part of the document between (`mapped`) `from` and `to` to match this regular expression or predicate function will not query the completion source again, but continue with this list of options. This can help a lot with responsiveness, since it allows the completion list to be updated synchronously.

#### `autocomplete.CompletionResult.filter`
`**`filter`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, the library filters and scores completions. Set `filter` to `false` to disable this, and cause your completions to all be included, in the order they were given. When there are other sources, unfiltered completions appear at the top of the list of completions. `validFor` must not be given when `filter` is `false`, because it only works when filtering.

#### `autocomplete.CompletionResult.getMatch`
`**`getMatch`**?: fn(`completion`: `Completion`, `matched`?: readonly [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)[]) → readonly [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)[]`


When ``filter`` is set to `false` or a completion has a ``displayLabel``, this may be provided to compute the ranges on the label that match the input. Should return an array of numbers where each pair of adjacent numbers provide the start and end of a range. The second argument, the match found by the library, is only passed when `filter` isn't `false`.

#### `autocomplete.CompletionResult.update`
`**`update`**?: fn(`current`: `CompletionResult`, `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `context`: `CompletionContext`) → `CompletionResult` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Synchronously update the completion result after typing or deletion. If given, this should not do any expensive work, since it will be called during editor state updates. The function should make sure (similar to ``validFor``) that the completion still applies in the new state.

#### `autocomplete.CompletionResult.map`
`**`map`**?: fn(`current`: `CompletionResult`, `changes`: `ChangeDesc`) → `CompletionResult` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


When results contain position-dependent information in, for example, `apply` methods, you can provide this method to update the result for transactions that happen after the query. It is not necessary to update `from` and `to`—those are tracked automatically.

#### `autocomplete.CompletionResult.commitCharacters`
`**`commitCharacters`**?: readonly [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[]`


Set a default set of `commit characters` for all options in this result.


#### `autocomplete.CompletionSource`
`type **`CompletionSource`** = fn(`context`: `CompletionContext`) → `CompletionResult` | [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


The function signature for a completion source. Such a function may return its `result` synchronously or as a promise. Returning null indicates no completions are available.


#### `autocomplete.completeFromList`
`**`completeFromList`**(`list`: readonly ([string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | `Completion`)[]) → `CompletionSource``


Given a a fixed array of options, return an autocompleter that completes them.


#### `autocomplete.ifIn`
`**`ifIn`**(`nodes`: readonly [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[], `source`: `CompletionSource`) → `CompletionSource``


Wrap the given completion source so that it will only fire when the cursor is in a syntax node with one of the given names.


#### `autocomplete.ifNotIn`
`**`ifNotIn`**(`nodes`: readonly [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[], `source`: `CompletionSource`) → `CompletionSource``


Wrap the given completion source so that it will not fire when the cursor is in a syntax node with one of the given names.


#### `autocomplete.completeAnyWord`
`**`completeAnyWord`**: `CompletionSource``


A completion source that will scan the document for words (using a `character categorizer`), and return those as completions.


#### `autocomplete.insertCompletionText`
`**`insertCompletionText`**(`state`: `EditorState`, `text`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `TransactionSpec``


Helper function that returns a transaction spec which inserts a completion's text in the main selection range, and any other selection range that has the same text in front of it.


### Commands


#### `autocomplete.startCompletion`
`**`startCompletion`**: `Command``


Explicitly start autocompletion.


#### `autocomplete.closeCompletion`
`**`closeCompletion`**: `Command``


Close the currently active completion.


#### `autocomplete.acceptCompletion`
`**`acceptCompletion`**: `Command``


Accept the current completion.


#### `autocomplete.moveCompletionSelection`
`**`moveCompletionSelection`**(`forward`: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean), `by`?: "option" | "page" = "option") → `Command``


Returns a command that moves the completion selection forward or backward by the given amount.


#### `autocomplete.completionKeymap`
`**`completionKeymap`**: readonly `KeyBinding`[]`


Basic keybindings for autocompletion. - Ctrl-Space (and Alt-` or Alt-i on macOS): ``startCompletion`` - Escape: ``closeCompletion`` - ArrowDown: ``moveCompletionSelection```(true)` - ArrowUp: ``moveCompletionSelection```(false)` - PageDown: ``moveCompletionSelection```(true, "page")` - PageUp: ``moveCompletionSelection```(false, "page")` - Enter: ``acceptCompletion``


### Snippets


#### `autocomplete.snippet`
`**`snippet`**(`template`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → fn(`editor`: {state: `EditorState`, dispatch: fn(`tr`: `Transaction`)}, `completion`: `Completion` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null), `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))`


Convert a snippet template to a function that can `apply` it. Snippets are written using syntax like this: ```javascript "for (let ${index} = 0; ${index} "`.

#### `autocomplete.CloseBracketConfig.stringPrefixes`
`**`stringPrefixes`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[]`


When determining whether a given node may be a string, recognize these prefixes before the opening quote.


#### `autocomplete.closeBrackets`
`**`closeBrackets`**() → `Extension``


Extension to enable bracket-closing behavior. When a closeable bracket is typed, its closing bracket is immediately inserted after the cursor. When closing a bracket directly in front of a closing bracket inserted by the extension, the cursor moves over that bracket.


#### `autocomplete.closeBracketsKeymap`
`**`closeBracketsKeymap`**: readonly `KeyBinding`[]`


Close-brackets related key bindings. Binds Backspace to ``deleteBracketPair``.


#### `autocomplete.deleteBracketPair`
`**`deleteBracketPair`**: `StateCommand``


Command that implements deleting a pair of matching brackets when the cursor is between them.


#### `autocomplete.insertBracket`
`**`insertBracket`**(`state`: `EditorState`, `bracket`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → `Transaction` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Implements the extension's behavior on text insertion. If the given string counts as a bracket in the language around the selection, and replacing the selection with it requires custom behavior (inserting a closing version or skipping past a previously-closed bracket), this function returns a transaction representing that custom behavior. (You only need this if you want to programmatically insert brackets—the ``closeBrackets`` extension will take care of running this for user input.)