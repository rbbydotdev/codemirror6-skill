# @codemirror/search

## @codemirror/search


#### `search.searchKeymap`
`**`searchKeymap`**: readonly `KeyBinding`[]`


Default search-related key bindings. - Mod-f: ``openSearchPanel`` - F3, Mod-g: ``findNext`` - Shift-F3, Shift-Mod-g: ``findPrevious`` - Mod-Alt-g: ``gotoLine`` - Mod-d: ``selectNextOccurrence``


#### `search.search`
`**`search`**(`config`?: Object) → `Extension``


Add search state to the editor configuration, and optionally configure the search extension. (``openSearchPanel`` will automatically enable this if it isn't already on). #### `search.search^config` `**`config`**` #### `search.search^config.top` `**`top`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` Whether to position the search panel at the top of the editor (the default is at the bottom).

#### `search.search^config.caseSensitive`
`**`caseSensitive`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether to enable case sensitivity by default when the search panel is activated (defaults to false).

#### `search.search^config.literal`
`**`literal`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether to treat string searches literally by default (defaults to false).

#### `search.search^config.wholeWord`
`**`wholeWord`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Controls whether the default query has by-word matching enabled. Defaults to false.

#### `search.search^config.regexp`
`**`regexp`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Used to turn on regular expression search in the default query. Defaults to false.

#### `search.search^config.createPanel`
`**`createPanel`**?: fn(`view`: `EditorView`) → `Panel``


Can be used to override the way the search panel is implemented. Should create a `Panel` that contains a form which lets the user: - See the `current` search query. - Manipulate the `query` and `update` the search state with a new query. - Notice external changes to the query by reacting to the appropriate `state effect`. - Run some of the search commands. The field that should be focused when opening the panel must be tagged with a `main-field=true` DOM attribute.

#### `search.search^config.scrollToMatch`
`**`scrollToMatch`**?: fn(`range`: `SelectionRange`, `view`: `EditorView`) → `StateEffect``


By default, matches are scrolled into view using the default behavior of ``EditorView.scrollIntoView``. This option allows you to pass a custom function to produce the scroll effect.


### Commands


#### `search.findNext`
`**`findNext`**: `Command``


Open the search panel if it isn't already open, and move the selection to the first match after the current main selection. Will wrap around to the start of the document when it reaches the end.


#### `search.findPrevious`
`**`findPrevious`**: `Command``


Move the selection to the previous instance of the search query, before the current main selection. Will wrap past the start of the document to start searching at the end again.


#### `search.selectMatches`
`**`selectMatches`**: `Command``


Select all instances of the search query.


#### `search.selectSelectionMatches`
`**`selectSelectionMatches`**: `StateCommand``


Select all instances of the currently selected text.


#### `search.selectNextOccurrence`
`**`selectNextOccurrence`**: `StateCommand``


Select next occurrence of the current selection. Expand selection to the surrounding word when the selection is empty.


#### `search.replaceNext`
`**`replaceNext`**: `Command``


Replace the current match of the search query.


#### `search.replaceAll`
`**`replaceAll`**: `Command``


Replace all instances of the search query with the given replacement.


#### `search.openSearchPanel`
`**`openSearchPanel`**: `Command``


Make sure the search panel is open and focused.


#### `search.closeSearchPanel`
`**`closeSearchPanel`**: `Command``


Close the search panel.


#### `search.gotoLine`
`**`gotoLine`**: `Command``


Command that shows a dialog asking the user for a line number, and when a valid position is provided, moves the cursor to that line. Supports line numbers, relative line offsets prefixed with `+` or `-`, document percentages suffixed with `%`, and an optional column position by adding `:` and a second number after the line number.


### Search Query


#### `search.SearchQuery`
#### `class` SearchQuery


A search query. Part of the editor's search state. #### `search.SearchQuery.constructor` `new **`SearchQuery`**(`config`: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))` Create a query object. #### `search.SearchQuery.constructor^config` `**`config`**` #### `search.SearchQuery.constructor^config.search` `**`search`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` The search string.

#### `search.SearchQuery.constructor^config.caseSensitive`
`**`caseSensitive`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Controls whether the search should be case-sensitive.

#### `search.SearchQuery.constructor^config.literal`
`**`literal`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, string search will replace `\n`, `\r`, and `\t` in the query with newline, return, and tab characters. When this is set to true, that behavior is disabled.

#### `search.SearchQuery.constructor^config.regexp`
`**`regexp`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When true, interpret the search string as a regular expression.

#### `search.SearchQuery.constructor^config.replace`
`**`replace`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The replace text.

#### `search.SearchQuery.constructor^config.wholeWord`
`**`wholeWord`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Enable whole-word matching.

#### `search.SearchQuery.constructor^config.test`
`**`test`**?: fn(`match`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `state`: `EditorState`, `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Optional custom filter. It is passed the matched string, the editor state, and the match range. Matches for which it returns false will be ignored.


#### `search.SearchQuery.search`
`**`search`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The search string (or regular expression).

#### `search.SearchQuery.caseSensitive`
`**`caseSensitive`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Indicates whether the search is case-sensitive.

#### `search.SearchQuery.literal`
`**`literal`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, string search will replace `\n`, `\r`, and `\t` in the query with newline, return, and tab characters. When this is set to true, that behavior is disabled.

#### `search.SearchQuery.regexp`
`**`regexp`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When true, the search string is interpreted as a regular expression.

#### `search.SearchQuery.replace`
`**`replace`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The replace text, or the empty string if no replace text has been given.

#### `search.SearchQuery.valid`
`**`valid`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether this query is non-empty and, in case of a regular expression search, syntactically valid.

#### `search.SearchQuery.wholeWord`
`**`wholeWord`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When true, matches that contain words are ignored when there are further word characters around them.

#### `search.SearchQuery.test`
`**`test`**: fn(`match`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `state`: `EditorState`, `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


Optional test function used to filter matches.

#### `search.SearchQuery.eq`
`**`eq`**(`other`: `SearchQuery`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Compare this query to another query.

#### `search.SearchQuery.getCursor`
`**`getCursor`**(`state`: `EditorState` | `Text`, `from`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = 0, `to`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [Iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols)`


Get a search cursor for this query, searching through the given range in the given state.


#### `search.getSearchQuery`
`**`getSearchQuery`**(`state`: `EditorState`) → `SearchQuery``


Get the current search query from an editor state.


#### `search.setSearchQuery`
`**`setSearchQuery`**: `StateEffectType``


A state effect that updates the current search query. Note that this only has an effect if the search state has been initialized (by including ``search`` in your configuration or by running ``openSearchPanel`` at least once).


#### `search.searchPanelOpen`
`**`searchPanelOpen`**(`state`: `EditorState`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Query whether the search panel is open in the given editor state.


### Cursor


#### `search.SearchCursor`
#### `class` SearchCursor `implements Iteratornumber, to: number}>`


A search cursor provides an iterator over text matches in a document. #### `search.SearchCursor.constructor` `new **`SearchCursor`**(`text`: `Text`, `query`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `from`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = 0, `to`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = text.length, `normalize`?: fn(`string`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `test`?: fn(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `buffer`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `bufferPos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))` Create a text cursor. The query is the search string, `from` to `to` provides the region to search. When `normalize` is given, it will be called, on both the query string and the content it is matched against, before comparing. You can, for example, create a case-insensitive search by passing `s => s.toLowerCase()`. Text is always normalized with [`.normalize("NFKD")`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/normalize) (when supported).

#### `search.SearchCursor.value`
`**`value`**: {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}`


The current match (only holds a meaningful value after ``next`` has been called and when `done` is false).

#### `search.SearchCursor.done`
`**`done`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether the end of the iterated region has been reached.

#### `search.SearchCursor.next`
`**`next`**() → `SearchCursor``


Look for the next match. Updates the iterator's ``value`` and ``done`` properties. Should be called at least once before using the cursor.

#### `search.SearchCursor.nextOverlapping`
`**`nextOverlapping`**() → `SearchCursor``


The `next` method will ignore matches that partially overlap a previous match. This method behaves like `next`, but includes such matches.

#### `search.SearchCursor.[symbol iterator]`
`**`[symbol iterator]`**() → [Iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols)`


#### `search.RegExpCursor`
#### `class` RegExpCursor `implements Iteratornumber, to: number, match: RegExpExecArray}>`


This class is similar to ``SearchCursor`` but searches for a regular expression pattern instead of a plain string. #### `search.RegExpCursor.constructor` `new **`RegExpCursor`**(`text`: `Text`, `query`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `options`?: {ignoreCase?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean), test?: fn(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `match`: [RegExpExecArray](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/match#Return_value)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)}, `from`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = 0, `to`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = text.length)` Create a cursor that will search the given range in the given document. `query` should be the raw pattern (as you'd pass it to `new RegExp`).

#### `search.RegExpCursor.done`
`**`done`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Set to `true` when the cursor has reached the end of the search range.

#### `search.RegExpCursor.value`
`**`value`**: {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), match: [RegExpExecArray](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/match#Return_value)}`


Will contain an object with the extent of the match and the match object when ``next`` sucessfully finds a match.

#### `search.RegExpCursor.next`
`**`next`**() → `RegExpCursor``


Move to the next match, if there is one.

#### `search.RegExpCursor.[symbol iterator]`
`**`[symbol iterator]`**() → [Iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols)`


### Selection matching


#### `search.highlightSelectionMatches`
`**`highlightSelectionMatches`**(`options`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) → `Extension``


This extension highlights text that matches the selection. It uses the `"cm-selectionMatch"` class for the highlighting. When `highlightWordAroundCursor` is enabled, the word at the cursor itself will be highlighted with `"cm-selectionMatch-main"`. #### `search.highlightSelectionMatches^options` `**`options`**` #### `search.highlightSelectionMatches^options.highlightWordAroundCursor` `**`highlightWordAroundCursor`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` Determines whether, when nothing is selected, the word around the cursor is matched instead. Defaults to false.

#### `search.highlightSelectionMatches^options.minSelectionLength`
`**`minSelectionLength`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The minimum length of the selection before it is highlighted. Defaults to 1 (always highlight non-cursor selections).

#### `search.highlightSelectionMatches^options.maxMatches`
`**`maxMatches`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The amount of matches (in the viewport) at which to disable highlighting. Defaults to 100.

#### `search.highlightSelectionMatches^options.wholeWords`
`**`wholeWords`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether to only highlight whole words.