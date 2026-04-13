# @codemirror/state

## @codemirror/state

In its most basic form, an editor's state is made up of a current `document` and a `selection`. Because there are a lot of extra pieces that an editor might need to keep in its state (such as an `undo history` or `syntax tree`), it is possible for extensions to add additional `fields` to the state object.


#### `state.EditorStateConfig`
#### `interface` EditorStateConfig


Options passed when `creating` an editor state. #### `state.EditorStateConfig.doc` `**`doc`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | `Text`` The initial document. Defaults to an empty document. Can be provided either as a plain string (which will be split into lines according to the value of the ``lineSeparator` facet`), or an instance of the ``Text`` class (which is what the state will use to represent the document).

#### `state.EditorStateConfig.selection`
`**`selection`**?: `EditorSelection` | {anchor: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), head?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}`


The starting selection. Defaults to a cursor at the very start of the document.

#### `state.EditorStateConfig.extensions`
`**`extensions`**?: `Extension``


`Extension(s)` to associate with this state.


#### `state.EditorState`
#### `class` EditorState


The editor state class is a persistent (immutable) data structure. To update a state, you `create` a `transaction`, which produces a *new* state instance, without modifying the original object. As such, *never* mutate properties of a state directly. That'll just break things. #### `state.EditorState.doc` `**`doc`**: `Text`` The current document.

#### `state.EditorState.selection`
`**`selection`**: `EditorSelection``


The current selection.

#### `state.EditorState.field`
`**`field`**(`field`: `StateField`) → `T```**`field`**(`field`: `StateField`, `require`: [false](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → `T` | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


Retrieve the value of a `state field`. Throws an error when the state doesn't have that field, unless you pass `false` as second parameter.

#### `state.EditorState.update`
`**`update`**(...`specs`: readonly `TransactionSpec`[]) → `Transaction``


Create a `transaction` that updates this state. Any number of `transaction specs` can be passed. Unless ``sequential`` is set, the `changes` (if any) of each spec are assumed to start in the *current* document (not the document produced by previous specs), and its `selection` and `effects` are assumed to refer to the document created by its *own* changes. The resulting transaction contains the combined effect of all the different specs. For `selection`, later specs take precedence over earlier ones.

#### `state.EditorState.replaceSelection`
`**`replaceSelection`**(`text`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | `Text`) → `TransactionSpec``


Create a `transaction spec` that replaces every selection range with the given content.

#### `state.EditorState.changeByRange`
`**`changeByRange`**(`f`: fn(`range`: `SelectionRange`) → {range: `SelectionRange`, changes?: `ChangeSpec`, effects?: `StateEffect` | readonly `StateEffect`[]}) → {changes: `ChangeSet`, selection: `EditorSelection`, effects: readonly `StateEffect`[]}`


Create a set of changes and a new selection by running the given function for each range in the active selection. The function can return an optional set of changes (in the coordinate space of the start document), plus an updated range (in the coordinate space of the document produced by the call's own changes). This method will merge all the changes and ranges into a single changeset and selection, and return it as a `transaction spec`, which can be passed to ``update``.

#### `state.EditorState.changes`
`**`changes`**(`spec`?: `ChangeSpec` = []) → `ChangeSet``


Create a `change set` from the given change description, taking the state's document length and line separator into account.

#### `state.EditorState.toText`
`**`toText`**(`string`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → `Text``


Using the state's `line separator`, create a ``Text`` instance from the given string.

#### `state.EditorState.sliceDoc`
`**`sliceDoc`**(`from`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = 0, `to`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = this.doc.length) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Return the given range of the document as a string.

#### `state.EditorState.facet`
`**`facet`**(`facet`: `FacetReader`) → `Output``


Get the value of a state `facet`.

#### `state.EditorState.toJSON`
`**`toJSON`**(`fields`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>) → any`


Convert this state to a JSON-serializable object. When custom fields should be serialized, you can pass them in as an object mapping property names (in the resulting object, which should not use `doc` or `selection`) to fields.

#### `state.EditorState.tabSize`
`**`tabSize`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The size (in columns) of a tab in the document, determined by the ``tabSize`` facet.

#### `state.EditorState.lineBreak`
`**`lineBreak`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Get the proper `line-break` string for this state.

#### `state.EditorState.readOnly`
`**`readOnly`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Returns true when the editor is `configured` to be read-only.

#### `state.EditorState.phrase`
`**`phrase`**(`phrase`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), ...`insert`: any[]) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Look up a translation for the given phrase (via the ``phrases`` facet), or return the original string if no translation is found. If additional arguments are passed, they will be inserted in place of markers like `$1` (for the first value) and `$2`, etc. A single `$` is equivalent to `$1`, and `$$` will produce a literal dollar sign.

#### `state.EditorState.languageDataAt`
`**`languageDataAt`**(`name`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `side`?: -1 | 0 | 1 = -1) → readonly `T`[]`


Find the values for a given language data field, provided by the the ``languageData`` facet. Examples of language data fields are... - ``"commentTokens"`` for specifying comment syntax. - ``"autocomplete"`` for providing language-specific completion sources. - ``"wordChars"`` for adding characters that should be considered part of words in this language. - ``"closeBrackets"`` controls bracket closing behavior.

#### `state.EditorState.charCategorizer`
`**`charCategorizer`**(`at`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → fn(`char`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → `CharCategory``


Return a function that can categorize strings (expected to represent a single `grapheme cluster`) into one of: - Word (contains an alphanumeric character or a character explicitly listed in the local language's `"wordChars"` language data, which should be a string) - Space (contains only whitespace) - Other (anything else)

#### `state.EditorState.wordAt`
`**`wordAt`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `SelectionRange` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Find the word at the given position, meaning the range containing all `word` characters around it. If no word characters are adjacent to the position, this returns null.

#### `state.EditorState^fromJSON`
`static **`fromJSON`**(`json`: any, `config`?: `EditorStateConfig` = {}, `fields`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>) → `EditorState``


Deserialize a state from its JSON representation. When custom fields should be deserialized, pass the same object you passed to ``toJSON`` when serializing as third argument.

#### `state.EditorState^create`
`static **`create`**(`config`?: `EditorStateConfig` = {}) → `EditorState``


Create a new state. You'll usually only need this when initializing an editor—updated states are created by applying transactions.

#### `state.EditorState^allowMultipleSelections`
`static **`allowMultipleSelections`**: `Facet``


A facet that, when enabled, causes the editor to allow multiple ranges to be selected. Be careful though, because by default the editor relies on the native DOM selection, which cannot handle multiple selections. An extension like ``drawSelection`` can be used to make secondary selections visible to the user.

#### `state.EditorState^tabSize`
`static **`tabSize`**: `Facet``


Configures the tab size to use in this state. The first (highest-precedence) value of the facet is used. If no value is given, this defaults to 4.

#### `state.EditorState^lineSeparator`
`static **`lineSeparator`**: `Facet``


The line separator to use. By default, any of `"\n"`, `"\r\n"` and `"\r"` is treated as a separator when splitting lines, and lines are joined with `"\n"`. When you configure a value here, only that precise separator will be used, allowing you to round-trip documents through the editor without normalizing line separators.

#### `state.EditorState^readOnly`
`static **`readOnly`**: `Facet``


This facet controls the value of the ``readOnly`` getter, which is consulted by commands and extensions that implement editing functionality to determine whether they should apply. It defaults to false, but when its highest-precedence value is `true`, such functionality disables itself. Not to be confused with ``EditorView.editable``, which controls whether the editor's DOM is set to be editable (and thus focusable).

#### `state.EditorState^phrases`
`static **`phrases`**: `Facet`>`


Registers translation phrases. The ``phrase`` method will look through all objects registered with this facet to find translations for its argument.

#### `state.EditorState^languageData`
`static **`languageData`**: `Facet`fn(`state`: `EditorState`, `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `side`: -1 | 0 | 1) → readonly [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)[]>`


A facet used to register `language data` providers.

#### `state.EditorState^changeFilter`
`static **`changeFilter`**: `Facet``


Facet used to register change filters, which are called for each transaction (unless explicitly `disabled`), and can suppress part of the transaction's changes. Such a function can return `true` to indicate that it doesn't want to do anything, `false` to completely stop the changes in the transaction, or a set of ranges in which changes should be suppressed. Such ranges are represented as an array of numbers, with each pair of two numbers indicating the start and end of a range. So for example `[10, 20, 100, 110]` suppresses changes between 10 and 20, and between 100 and 110.

#### `state.EditorState^transactionFilter`
`static **`transactionFilter`**: `Facet`fn(`tr`: `Transaction`) → `TransactionSpec` | readonly `TransactionSpec`[]>`


Facet used to register a hook that gets a chance to update or replace transaction specs before they are applied. This will only be applied for transactions that don't have ``filter`` set to `false`. You can either return a single transaction spec (possibly the input transaction), or an array of specs (which will be combined in the same way as the arguments to ``EditorState.update``). When possible, it is recommended to avoid accessing ``Transaction.state`` in a filter, since it will force creation of a state that will then be discarded again, if the transaction is actually filtered. (This functionality should be used with care. Indiscriminately modifying transaction is likely to break something or degrade the user experience.)

#### `state.EditorState^transactionExtender`
`static **`transactionExtender`**: `Facet`fn(`tr`: `Transaction`) → [Pick](https://www.typescriptlang.org/docs/handbook/utility-types.html#picktype-keys) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)>`


This is a more limited form of ``transactionFilter``, which can only add `annotations` and `effects`. *But*, this type of filter runs even if the transaction has disabled regular `filtering`, making it suitable for effects that don't need to touch the changes or selection, but do want to process every transaction. Extenders run *after* filters, when both are present.


#### `state.SelectionRange`
#### `class` SelectionRange


A single selection range. When ``allowMultipleSelections`` is enabled, a `selection` may hold multiple ranges. By default, selections hold exactly one range. #### `state.SelectionRange.from` `**`from`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The lower boundary of the range.

#### `state.SelectionRange.to`
`**`to`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The upper boundary of the range.

#### `state.SelectionRange.anchor`
`**`anchor`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The anchor of the range—the side that doesn't move when you extend it.

#### `state.SelectionRange.head`
`**`head`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The head of the range, which is moved when the range is `extended`.

#### `state.SelectionRange.empty`
`**`empty`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


True when `anchor` and `head` are at the same position.

#### `state.SelectionRange.assoc`
`**`assoc`**: -1 | 0 | 1`


If this is a cursor that is explicitly associated with the character on one of its sides, this returns the side. -1 means the character before its position, 1 the character after, and 0 means no association.

#### `state.SelectionRange.bidiLevel`
`**`bidiLevel`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


The bidirectional text level associated with this cursor, if any.

#### `state.SelectionRange.goalColumn`
`**`goalColumn`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


The goal column (stored vertical offset) associated with a cursor. This is used to preserve the vertical position when `moving` across lines of different length.

#### `state.SelectionRange.map`
`**`map`**(`change`: `ChangeDesc`, `assoc`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = -1) → `SelectionRange``


Map this range through a change, producing a valid range in the updated document.

#### `state.SelectionRange.extend`
`**`extend`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = from, `assoc`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = 0) → `SelectionRange``


Extend this range to cover at least `from` to `to`.

#### `state.SelectionRange.eq`
`**`eq`**(`other`: `SelectionRange`, `includeAssoc`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = false) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Compare this range to another range.

#### `state.SelectionRange.toJSON`
`**`toJSON`**() → any`


Return a JSON-serializable object representing the range.

#### `state.SelectionRange^fromJSON`
`static **`fromJSON`**(`json`: any) → `SelectionRange``


Convert a JSON representation of a range to a `SelectionRange` instance.


#### `state.EditorSelection`
#### `class` EditorSelection


An editor selection holds one or more selection ranges. #### `state.EditorSelection.ranges` `**`ranges`**: readonly `SelectionRange`[]` The ranges in the selection, sorted by position. Ranges cannot overlap (but they may touch, if they aren't empty).

#### `state.EditorSelection.mainIndex`
`**`mainIndex`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The index of the *main* range in the selection (which is usually the range that was added last).

#### `state.EditorSelection.map`
`**`map`**(`change`: `ChangeDesc`, `assoc`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = -1) → `EditorSelection``


Map a selection through a change. Used to adjust the selection position for changes.

#### `state.EditorSelection.eq`
`**`eq`**(`other`: `EditorSelection`, `includeAssoc`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = false) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Compare this selection to another selection. By default, ranges are compared only by position. When `includeAssoc` is true, cursor ranges must also have the same ``assoc`` value.

#### `state.EditorSelection.main`
`**`main`**: `SelectionRange``


Get the primary selection range. Usually, you should make sure your code applies to *all* ranges, by using methods like ``changeByRange``.

#### `state.EditorSelection.asSingle`
`**`asSingle`**() → `EditorSelection``


Make sure the selection only has one range. Returns a selection holding only the main range from this selection.

#### `state.EditorSelection.addRange`
`**`addRange`**(`range`: `SelectionRange`, `main`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = true) → `EditorSelection``


Extend this selection with an extra range.

#### `state.EditorSelection.replaceRange`
`**`replaceRange`**(`range`: `SelectionRange`, `which`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = this.mainIndex) → `EditorSelection``


Replace a given range with another range, and then normalize the selection to merge and sort ranges if necessary.

#### `state.EditorSelection.toJSON`
`**`toJSON`**() → any`


Convert this selection to an object that can be serialized to JSON.

#### `state.EditorSelection^fromJSON`
`static **`fromJSON`**(`json`: any) → `EditorSelection``


Create a selection from a JSON representation.

#### `state.EditorSelection^single`
`static **`single`**(`anchor`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `head`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = anchor) → `EditorSelection``


Create a selection holding a single range.

#### `state.EditorSelection^create`
`static **`create`**(`ranges`: readonly `SelectionRange`[], `mainIndex`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = 0) → `EditorSelection``


Sort and merge the given set of ranges, creating a valid selection.

#### `state.EditorSelection^cursor`
`static **`cursor`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `assoc`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = 0, `bidiLevel`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `goalColumn`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `SelectionRange``


Create a cursor selection range at the given position. You can safely ignore the optional arguments in most situations.

#### `state.EditorSelection^range`
`static **`range`**(`anchor`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `head`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `goalColumn`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `bidiLevel`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `assoc`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `SelectionRange``


Create a selection range.


#### `state.CharCategory`
`enum **`CharCategory`**`


The categories produced by a `character categorizer`. These are used do things like selecting by word. #### `state.CharCategory.Word` `**`Word`**` Word characters.

#### `state.CharCategory.Space`
`**`Space`**`
Whitespace.

#### `state.CharCategory.Other`
`**`Other`**`
Anything else.


### Text


The `Text` type stores documents in an immutable tree-shaped representation that allows:


- Efficient indexing both by code unit offset and by line number.

- Structure-sharing immutable updates.

- Access to and iteration over parts of the document without copying or concatenating big strings.


Line numbers start at 1. Character positions are counted from zero, and count each line break and UTF-16 code unit as one unit.


#### `state.Text`
#### `class` Text `implements Iterablestring>`


The data structure for documents. #### `state.Text.length` `**`length`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The length of the string.

#### `state.Text.lines`
`**`lines`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The number of lines in the string (always >= 1).

#### `state.Text.lineAt`
`**`lineAt`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `Line``


Get the line description around the given position.

#### `state.Text.line`
`**`line`**(`n`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `Line``


Get the description for the given (1-based) line number.

#### `state.Text.replace`
`**`replace`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `text`: `Text`) → `Text``


Replace a range of the text with the given content.

#### `state.Text.append`
`**`append`**(`other`: `Text`) → `Text``


Append another document to this one.

#### `state.Text.slice`
`**`slice`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = this.length) → `Text``


Retrieve the text between the given points.

#### `state.Text.sliceString`
`**`sliceString`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `lineSep`?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Retrieve a part of the document as a string

#### `state.Text.eq`
`**`eq`**(`other`: `Text`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Test whether this text is equal to another instance.

#### `state.Text.iter`
`**`iter`**(`dir`?: 1 | -1 = 1) → `TextIterator``


Iterate over the text. When `dir` is `-1`, iteration happens from end to start. This will return lines and the breaks between them as separate strings.

#### `state.Text.iterRange`
`**`iterRange`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = this.length) → `TextIterator``


Iterate over a range of the text. When `from` > `to`, the iterator will run in reverse.

#### `state.Text.iterLines`
`**`iterLines`**(`from`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `TextIterator``


Return a cursor that iterates over the given range of lines, *without* returning the line breaks between, and yielding empty strings for empty lines. When `from` and `to` are given, they should be 1-based line numbers.

#### `state.Text.toString`
`**`toString`**() → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Return the document as a string, using newline characters to separate lines.

#### `state.Text.toJSON`
`**`toJSON`**() → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[]`


Convert the document to an array of lines (which can be deserialized again via ``Text.of``).

#### `state.Text.children`
`**`children`**: readonly `Text`[] | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


If this is a branch node, `children` will hold the `Text` objects that it is made up of. For leaf nodes, this holds null.

#### `state.Text^of`
`static **`of`**(`text`: readonly [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[]) → `Text``


Create a `Text` instance for the given array of lines.

#### `state.Text^empty`
`static **`empty`**: `Text``


The empty document.


#### `state.Line`
#### `class` Line


This type describes a line in the document. It is created on-demand when lines are `queried`. #### `state.Line.from` `**`from`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The position of the start of the line.

#### `state.Line.to`
`**`to`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The position at the end of the line (*before* the line break, or at the end of document for the last line).

#### `state.Line.number`
`**`number`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


This line's line number (1-based).

#### `state.Line.text`
`**`text`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The line's content.

#### `state.Line.length`
`**`length`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The length of the line (not including any line break after it).


#### `state.TextIterator`
#### `interface` TextIterator `extends Iteratorstring>` `extends Iterablestring>`


A text iterator iterates over a sequence of strings. When iterating over a ``Text`` document, result values will either be lines or line breaks. #### `state.TextIterator.next` `**`next`**(`skip`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `TextIterator`` Retrieve the next string. Optionally skip a given number of positions after the current position. Always returns the object itself.

#### `state.TextIterator.value`
`**`value`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The current string. Will be the empty string when the cursor is at its end or `next` hasn't been called on it yet.

#### `state.TextIterator.done`
`**`done`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether the end of the iteration has been reached. You should probably check this right after calling `next`.

#### `state.TextIterator.lineBreak`
`**`lineBreak`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether the current string represents a line break.


#### Column Utilities


#### `state.countColumn`
`**`countColumn`**(`string`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `tabSize`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = string.length) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Count the column position at the given offset into the string, taking extending characters and tab size into account.


#### `state.findColumn`
`**`findColumn`**(`string`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `col`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `tabSize`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `strict`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Find the offset that corresponds to the given column position in a string, taking extending characters and tab size into account. By default, the string length is returned when it is too short to reach the column. Pass `strict` true to make it return -1 in that situation.


#### Code Points and Characters


If you support environments that don't yet have `String.fromCodePoint` and `codePointAt`, this package provides portable replacements for them.


#### `state.codePointAt`
`**`codePointAt`**(`str`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Find the code point at the given position in a string (like the [`codePointAt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/codePointAt) string method).


#### `state.fromCodePoint`
`**`fromCodePoint`**(`code`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Given a Unicode codepoint, return the JavaScript string that respresents it (like [`String.fromCodePoint`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/fromCodePoint)).


#### `state.codePointSize`
`**`codePointSize`**(`code`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → 1 | 2`


The amount of positions a character takes up in a JavaScript string.


#### `state.findClusterBreak`
`**`findClusterBreak`**(`str`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `forward`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = true, `includeExtending`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = true) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Returns a next grapheme cluster break *after* (not equal to) `pos`, if `forward` is true, or before otherwise. Returns `pos` itself if no further cluster break is available in the string. Moves across surrogate pairs, extending characters (when `includeExtending` is true), characters joined with zero-width joiners, and flag emoji.


### Changes and Transactions


CodeMirror treats changes to the document as `objects`, which are usually part of a `transaction`.


This is how you'd make a change to a document (replacing “world” with “editor”) and create a new state with the updated document:


```javascript
let state = EditorState.create({doc: "hello world"})
let transaction = state.update({changes: {from: 6, to: 11, insert: "editor"}})
console.log(transaction.state.doc.toString()) // "hello editor"
```


#### `state.TransactionSpec`
#### `interface` TransactionSpec


Describes a `transaction` when calling the ``EditorState.update`` method. #### `state.TransactionSpec.changes` `**`changes`**?: `ChangeSpec`` The changes to the document made by this transaction.

#### `state.TransactionSpec.selection`
`**`selection`**?: `EditorSelection` | {anchor: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), head?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)} | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


When set, this transaction explicitly updates the selection. Offsets in this selection should refer to the document as it is *after* the transaction.

#### `state.TransactionSpec.effects`
`**`effects`**?: `StateEffect` | readonly `StateEffect`[]`


Attach `state effects` to this transaction. Again, when they contain positions and this same spec makes changes, those positions should refer to positions in the updated document.

#### `state.TransactionSpec.annotations`
`**`annotations`**?: `Annotation` | readonly `Annotation`[]`


Set `annotations` for this transaction.

#### `state.TransactionSpec.userEvent`
`**`userEvent`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Shorthand for `annotations:` ``Transaction.userEvent```.of(...)`.

#### `state.TransactionSpec.scrollIntoView`
`**`scrollIntoView`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When set to `true`, the transaction is marked as needing to scroll the current selection into view.

#### `state.TransactionSpec.filter`
`**`filter`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, transactions can be modified by `change filters` and `transaction filters`. You can set this to `false` to disable that. This can be necessary for transactions that, for example, include annotations that must be kept consistent with their changes.

#### `state.TransactionSpec.sequential`
`**`sequential`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Normally, when multiple specs are combined (for example by ``EditorState.update``), the positions in `changes` are taken to refer to the document positions in the initial document. When a spec has `sequental` set to true, its positions will be taken to refer to the document created by the specs before it instead.


#### `state.ChangeSpec`
`type **`ChangeSpec`** = {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), insert?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | `Text`} | `ChangeSet` | readonly `ChangeSpec`[]`


This type is used as argument to ``EditorState.changes`` and in the ``changes` field` of transaction specs to succinctly describe document changes. It may either be a plain object describing a change (a deletion, insertion, or replacement, depending on which fields are present), a `change set`, or an array of change specs.


#### `state.Transaction`
#### `class` Transaction


Changes to the editor state are grouped into transactions. Typically, a user action creates a single transaction, which may contain any number of document changes, may change the selection, or have other effects. Create a transaction by calling ``EditorState.update``, or immediately dispatch one by calling ``EditorView.dispatch``. #### `state.Transaction.startState` `**`startState`**: `EditorState`` The state from which the transaction starts.

#### `state.Transaction.changes`
`**`changes`**: `ChangeSet``


The document changes made by this transaction.

#### `state.Transaction.selection`
`**`selection`**: `EditorSelection` | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


The selection set by this transaction, or undefined if it doesn't explicitly set a selection.

#### `state.Transaction.effects`
`**`effects`**: readonly `StateEffect`[]`


The effects added to the transaction.

#### `state.Transaction.scrollIntoView`
`**`scrollIntoView`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether the selection should be scrolled into view after this transaction is dispatched.

#### `state.Transaction.newDoc`
`**`newDoc`**: `Text``


The new document produced by the transaction. Contrary to ``.state```.doc`, accessing this won't force the entire new state to be computed right away, so it is recommended that `transaction filters` use this getter when they need to look at the new document.

#### `state.Transaction.newSelection`
`**`newSelection`**: `EditorSelection``


The new selection produced by the transaction. If ``this.selection`` is undefined, this will `map` the start state's current selection through the changes made by the transaction.

#### `state.Transaction.state`
`**`state`**: `EditorState``


The new state created by the transaction. Computed on demand (but retained for subsequent access), so it is recommended not to access it in `transaction filters` when possible.

#### `state.Transaction.annotation`
`**`annotation`**(`type`: `AnnotationType`) → `T` | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


Get the value of the given annotation type, if any.

#### `state.Transaction.docChanged`
`**`docChanged`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Indicates whether the transaction changed the document.

#### `state.Transaction.reconfigured`
`**`reconfigured`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Indicates whether this transaction reconfigures the state (through a `configuration compartment` or with a top-level configuration `effect`.

#### `state.Transaction.isUserEvent`
`**`isUserEvent`**(`event`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Returns true if the transaction has a `user event` annotation that is equal to or more specific than `event`. For example, if the transaction has `"select.pointer"` as user event, `"select"` and `"select.pointer"` will match it.

#### `state.Transaction^time`
`static **`time`**: `AnnotationType``


Annotation used to store transaction timestamps. Automatically added to every transaction, holding `Date.now()`.

#### `state.Transaction^userEvent`
`static **`userEvent`**: `AnnotationType``


Annotation used to associate a transaction with a user interface event. Holds a string identifying the event, using a dot-separated format to support attaching more specific information. The events used by the core libraries are: - `"input"` when content is entered `"input.type"` for typed input `"input.type.compose"` for composition - `"input.paste"` for pasted input - `"input.drop"` when adding content with drag-and-drop - `"input.complete"` when autocompleting - `"delete"` when the user deletes content `"delete.selection"` when deleting the selection - `"delete.forward"` when deleting forward from the selection - `"delete.backward"` when deleting backward from the selection - `"delete.cut"` when cutting to the clipboard - `"move"` when content is moved `"move.drop"` when content is moved within the editor through drag-and-drop - `"select"` when explicitly changing the selection `"select.pointer"` when selecting with a mouse or other pointing device - `"undo"` and `"redo"` for history actions Use ``isUserEvent`` to check whether the annotation matches a given event.

#### `state.Transaction^addToHistory`
`static **`addToHistory`**: `AnnotationType``


Annotation indicating whether a transaction should be added to the undo history or not.

#### `state.Transaction^remote`
`static **`remote`**: `AnnotationType``


Annotation indicating (when present and true) that a transaction represents a change made by some other actor, not the user. This is used, for example, to tag other people's changes in collaborative editing.


#### `state.ChangeDesc`
#### `class` ChangeDesc


A change description is a variant of `change set` that doesn't store the inserted text. As such, it can't be applied, but is cheaper to store and manipulate. #### `state.ChangeDesc.length` `**`length`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The length of the document before the change.

#### `state.ChangeDesc.newLength`
`**`newLength`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The length of the document after the change.

#### `state.ChangeDesc.empty`
`**`empty`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


False when there are actual changes in this set.

#### `state.ChangeDesc.iterGaps`
`**`iterGaps`**(`f`: fn(`posA`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `posB`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `length`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)))`


Iterate over the unchanged parts left by these changes. `posA` provides the position of the range in the old document, `posB` the new position in the changed document.

#### `state.ChangeDesc.iterChangedRanges`
`**`iterChangedRanges`**(`f`: fn(`fromA`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `toA`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `fromB`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `toB`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)), `individual`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = false)`


Iterate over the ranges changed by these changes. (See ``ChangeSet.iterChanges`` for a variant that also provides you with the inserted text.) `fromA`/`toA` provides the extent of the change in the starting document, `fromB`/`toB` the extent of the replacement in the changed document. When `individual` is true, adjacent changes (which are kept separate for `position mapping`) are reported separately.

#### `state.ChangeDesc.invertedDesc`
`**`invertedDesc`**: `ChangeDesc``


Get a description of the inverted form of these changes.

#### `state.ChangeDesc.composeDesc`
`**`composeDesc`**(`other`: `ChangeDesc`) → `ChangeDesc``


Compute the combined effect of applying another set of changes after this one. The length of the document after this set should match the length before `other`.

#### `state.ChangeDesc.mapDesc`
`**`mapDesc`**(`other`: `ChangeDesc`, `before`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = false) → `ChangeDesc``


Map this description, which should start with the same document as `other`, over another set of changes, so that it can be applied after it. When `before` is true, map as if the changes in `this` happened before the ones in `other`.

#### `state.ChangeDesc.mapPos`
`**`mapPos`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `assoc`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)``**`mapPos`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `assoc`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `mode`: `MapMode`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Map a given position through these changes, to produce a position pointing into the new document. `assoc` indicates which side the position should be associated with. When it is negative, the mapping will try to keep the position close to the character before it (if any), and will move it before insertions at that point or replacements across that point. When it is zero or positive, the position is associated with the character after it, and will be moved forward for `mode` determines whether deletions should be `reported`. It defaults to ``MapMode.Simple`` (don't report deletions).

#### `state.ChangeDesc.touchesRange`
`**`touchesRange`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = from) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | "cover"`


Check whether these changes touch a given range. When one of the changes entirely covers the range, the string `"cover"` is returned.

#### `state.ChangeDesc.toJSON`
`**`toJSON`**() → readonly [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)[]`


Serialize this change desc to a JSON-representable value.

#### `state.ChangeDesc^fromJSON`
`static **`fromJSON`**(`json`: any) → `ChangeDesc``


Create a change desc from its JSON representation (as produced by ``toJSON``.


#### `state.MapMode`
`enum **`MapMode`**`


Distinguishes different ways in which positions can be mapped. #### `state.MapMode.Simple` `**`Simple`**` Map a position to a valid new position, even when its context was deleted.

#### `state.MapMode.TrackDel`
`**`TrackDel`**`
Return null if deletion happens across the position.

#### `state.MapMode.TrackBefore`
`**`TrackBefore`**`
Return null if the character *before* the position is deleted.

#### `state.MapMode.TrackAfter`
`**`TrackAfter`**`
Return null if the character *after* the position is deleted.


#### `state.ChangeSet`
#### `class` ChangeSet `extends ChangeDesc`


A change set represents a group of modifications to a document. It stores the document length, and can only be applied to documents with exactly that length. #### `state.ChangeSet.apply` `**`apply`**(`doc`: `Text`) → `Text`` Apply the changes to a document, returning the modified document.

#### `state.ChangeSet.invert`
`**`invert`**(`doc`: `Text`) → `ChangeSet``


Given the document as it existed *before* the changes, return a change set that represents the inverse of this set, which could be used to go from the document created by the changes back to the document as it existed before the changes.

#### `state.ChangeSet.compose`
`**`compose`**(`other`: `ChangeSet`) → `ChangeSet``


Combine two subsequent change sets into a single set. `other` must start in the document produced by `this`. If `this` goes `docA` → `docB` and `other` represents `docB` → `docC`, the returned value will represent the change `docA` → `docC`.

#### `state.ChangeSet.map`
`**`map`**(`other`: `ChangeDesc`, `before`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = false) → `ChangeSet``


Given another change set starting in the same document, maps this change set over the other, producing a new change set that can be applied to the document produced by applying `other`. When `before` is `true`, order changes as if `this` comes before `other`, otherwise (the default) treat `other` as coming first. Given two changes `A` and `B`, `A.compose(B.map(A))` and `B.compose(A.map(B, true))` will produce the same document. This provides a basic form of [operational transformation](https://en.wikipedia.org/wiki/Operational_transformation), and can be used for collaborative editing.

#### `state.ChangeSet.iterChanges`
`**`iterChanges`**(`f`: fn(`fromA`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `toA`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `fromB`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `toB`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `inserted`: `Text`), `individual`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = false)`


Iterate over the changed ranges in the document, calling `f` for each, with the range in the original document (`fromA`-`toA`) and the range that replaces it in the new document (`fromB`-`toB`). When `individual` is true, adjacent changes are reported separately.

#### `state.ChangeSet.desc`
`**`desc`**: `ChangeDesc``


Get a `change description` for this change set.

#### `state.ChangeSet.toJSON`
`**`toJSON`**() → any`


Serialize this change set to a JSON-representable value.

#### `state.ChangeSet^of`
`static **`of`**(`changes`: `ChangeSpec`, `length`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `lineSep`?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → `ChangeSet``


Create a change set for the given changes, for a document of the given length, using `lineSep` as line separator.

#### `state.ChangeSet^empty`
`static **`empty`**(`length`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `ChangeSet``


Create an empty changeset of the given length.

#### `state.ChangeSet^fromJSON`
`static **`fromJSON`**(`json`: any) → `ChangeSet``


Create a changeset from its JSON representation (as produced by ``toJSON``.


#### `state.Annotation`
#### `class` Annotation`T>`


Annotations are tagged values that are used to add metadata to transactions in an extensible way. They should be used to model things that effect the entire transaction (such as its `time stamp` or information about its `origin`). For effects that happen *alongside* the other changes made by the transaction, `state effects` are more appropriate. #### `state.Annotation.type` `**`type`**: `AnnotationType`` The annotation type.

#### `state.Annotation.value`
`**`value`**: `T``


The value of this annotation.

#### `state.Annotation^define`
`static **`define`**() → `AnnotationType``


Define a new type of annotation.


#### `state.AnnotationType`
#### `class` AnnotationType`T>`


Marker that identifies a type of `annotation`. #### `state.AnnotationType.of` `**`of`**(`value`: `T`) → `Annotation`` Create an instance of this annotation.


#### `state.StateEffect`
#### `class` StateEffect`Value>`


State effects can be used to represent additional effects associated with a `transaction`. They are often useful to model changes to custom `state fields`, when those changes aren't implicit in document or selection changes. #### `state.StateEffect.value` `**`value`**: `Value`` The value of this effect.

#### `state.StateEffect.map`
`**`map`**(`mapping`: `ChangeDesc`) → `StateEffect` | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


Map this effect through a position mapping. Will return `undefined` when that ends up deleting the effect.

#### `state.StateEffect.is`
`**`is`**(`type`: `StateEffectType`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Tells you whether this effect object is of a given `type`.

#### `state.StateEffect^define`
`static **`define`**(`spec`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) = {}) → `StateEffectType``


Define a new effect type. The type parameter indicates the type of values that his effect holds. It should be a type that doesn't include `undefined`, since that is used in `mapping` to indicate that an effect is removed. #### `state.StateEffect^define^spec` `**`spec`**` #### `state.StateEffect^define^spec.map` `**`map`**?: fn(`value`: `Value`, `mapping`: `ChangeDesc`) → `Value` | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)` Provides a way to map an effect like this through a position mapping. When not given, the effects will simply not be mapped. When the function returns `undefined`, that means the mapping deletes the effect.


#### `state.StateEffect^mapEffects`
`static **`mapEffects`**(`effects`: readonly `StateEffect`[], `mapping`: `ChangeDesc`) → readonly `StateEffect`[]`


Map an array of effects through a change set.

#### `state.StateEffect^reconfigure`
`static **`reconfigure`**: `StateEffectType``


This effect can be used to reconfigure the root extensions of the editor. Doing this will discard any extensions `appended`, but does not reset the content of `reconfigured` compartments.

#### `state.StateEffect^appendConfig`
`static **`appendConfig`**: `StateEffectType``


Append extensions to the top-level configuration of the editor.


#### `state.StateEffectType`
#### `class` StateEffectType`Value>`


Representation of a type of state effect. Defined with ``StateEffect.define``. #### `state.StateEffectType.of` `**`of`**(`value`: `Value`) → `StateEffect`` Create a `state effect` instance of this type.


### Extending Editor State


The following are some types and mechanisms used when writing extensions for the editor state.


#### `state.StateCommand`
`type **`StateCommand`** = fn(`target`: {state: `EditorState`, dispatch: fn(`transaction`: `Transaction`)}) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Subtype of ``Command`` that doesn't require access to the actual editor view. Mostly useful to define commands that can be run and tested outside of a browser environment.


#### `state.Extension`
`type **`Extension`** = {extension: `Extension`} | readonly `Extension`[]`


Extension values can be `provided` when creating a state to attach various kinds of configuration and behavior information. They can either be built-in extension-providing objects, such as `state fields` or `facet providers`, or objects with an extension in its `extension` property. Extensions can be nested in arrays arbitrarily deep—they will be flattened when processed.


#### `state.StateField`
#### `class` StateField`Value>`


Fields can store additional information in an editor state, and keep it in sync with the rest of the state. #### `state.StateField.init` `**`init`**(`create`: fn(`state`: `EditorState`) → `Value`) → `Extension`` Returns an extension that enables this field and overrides the way it is initialized. Can be useful when you need to provide a non-default starting value for the field.

#### `state.StateField.extension`
`**`extension`**: `Extension``


State field instances can be used as ``Extension`` values to enable the field in a given state.

#### `state.StateField^define`
`static **`define`**(`config`: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) → `StateField``


Define a state field. #### `state.StateField^define^config` `**`config`**` #### `state.StateField^define^config.create` `**`create`**(`state`: `EditorState`) → `Value`` Creates the initial value for the field when a state is created.

#### `state.StateField^define^config.update`
`**`update`**(`value`: `Value`, `transaction`: `Transaction`) → `Value``


Compute a new value from the field's previous value and a `transaction`.

#### `state.StateField^define^config.compare`
`**`compare`**?: fn(`a`: `Value`, `b`: `Value`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Compare two values of the field, returning `true` when they are the same. This is used to avoid recomputing facets that depend on the field when its value did not change. Defaults to using `===`.

#### `state.StateField^define^config.provide`
`**`provide`**?: fn(`field`: `StateField`) → `Extension``


Provide extensions based on this field. The given function will be called once with the initialized field. It will usually want to call some facet's ``from`` method to create facet inputs from this field, but can also return other extensions that should be enabled when the field is present in a configuration.

#### `state.StateField^define^config.toJSON`
`**`toJSON`**?: fn(`value`: `Value`, `state`: `EditorState`) → any`


A function used to serialize this field's content to JSON. Only necessary when this field is included in the argument to ``EditorState.toJSON``.

#### `state.StateField^define^config.fromJSON`
`**`fromJSON`**?: fn(`json`: any, `state`: `EditorState`) → `Value``


A function that deserializes the JSON representation of this field's content.


#### `state.Facet`
#### `class` Facet`Input, Output = readonly Input[]>` `implements FacetReaderOutput>`


A facet is a labeled value that is associated with an editor state. It takes inputs from any number of extensions, and combines those into a single output value. Examples of uses of facets are the `tab size`, `editor attributes`, and `update listeners`. Note that `Facet` instances can be used anywhere where ``FacetReader`` is expected. #### `state.Facet.reader` `**`reader`**: `FacetReader`` Returns a facet reader for this facet, which can be used to `read` it but not to define values for it.

#### `state.Facet.of`
`**`of`**(`value`: `Input`) → `Extension``


Returns an extension that adds the given value to this facet.

#### `state.Facet.compute`
`**`compute`**(`deps`: readonly (`StateField` | "doc" | "selection" | `FacetReader`)[], `get`: fn(`state`: `EditorState`) → `Input`) → `Extension``


Create an extension that computes a value for the facet from a state. You must take care to declare the parts of the state that this value depends on, since your function is only called again for a new state when one of those parts changed. In cases where your value depends only on a single field, you'll want to use the ``from`` method instead.

#### `state.Facet.computeN`
`**`computeN`**(`deps`: readonly (`StateField` | "doc" | "selection" | `FacetReader`)[], `get`: fn(`state`: `EditorState`) → readonly `Input`[]) → `Extension``


Create an extension that computes zero or more values for this facet from a state.

#### `state.Facet.from`
`**`from`**(`field`: `StateField`) → `Extension```**`from`**(`field`: `StateField`, `get`: fn(`value`: `T`) → `Input`) → `Extension``


Shorthand method for registering a facet source with a state field as input. If the field's type corresponds to this facet's input type, the getter function can be omitted. If given, it will be used to retrieve the input from the field value.

#### `state.Facet^define`
`static **`define`**(`config`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) = {}) → `Facet``


Define a new facet. #### `state.Facet^define^config` `**`config`**` #### `state.Facet^define^config.combine` `**`combine`**?: fn(`value`: readonly `Input`[]) → `Output`` How to combine the input values into a single output value. When not given, the array of input values becomes the output. This function will immediately be called on creating the facet, with an empty array, to compute the facet's default value when no inputs are present.

#### `state.Facet^define^config.compare`
`**`compare`**?: fn(`a`: `Output`, `b`: `Output`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


How to compare output values to determine whether the value of the facet changed. Defaults to comparing by `===` or, if no `combine` function was given, comparing each element of the array with `===`.

#### `state.Facet^define^config.compareInput`
`**`compareInput`**?: fn(`a`: `Input`, `b`: `Input`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


How to compare input values to avoid recomputing the output value when no inputs changed. Defaults to comparing with `===`.

#### `state.Facet^define^config.static`
`**`static`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Forbids dynamic inputs to this facet.

#### `state.Facet^define^config.enables`
`**`enables`**?: `Extension` | fn(`self`: `Facet`) → `Extension``


If given, these extension(s) (or the result of calling the given function with the facet) will be added to any state where this facet is provided. (Note that, while a facet's default value can be read from a state even if the facet wasn't present in the state at all, these extensions won't be added in that situation.)


#### `state.FacetReader`
#### `type` FacetReader`Output>`


A facet reader can be used to fetch the value of a facet, through ``EditorState.facet`` or as a dependency in ``Facet.compute``, but not to define new values for the facet. #### `state.FacetReader.tag` `**`tag`**: `Output`` Dummy tag that makes sure TypeScript doesn't consider all object types as conforming to this type. Not actually present on the object.


#### `state.Prec`
`**`Prec`**: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)`


By default extensions are registered in the order they are found in the flattened form of nested array that was provided. Individual extension values can be assigned a precedence to override this. Extensions that do not have a precedence set get the precedence of the nearest parent with a precedence, or ``default`` if there is no such parent. The final ordering of extensions is determined by first sorting by precedence and then by order within each precedence. #### `state.Prec.highest` `**`highest`**(`ext`: `Extension`) → `Extension`` The highest precedence level, for extensions that should end up near the start of the precedence ordering.

#### `state.Prec.high`
`**`high`**(`ext`: `Extension`) → `Extension``


A higher-than-default precedence, for extensions that should come before those with default precedence.

#### `state.Prec.default`
`**`default`**(`ext`: `Extension`) → `Extension``


The default precedence, which is also used for extensions without an explicit precedence.

#### `state.Prec.low`
`**`low`**(`ext`: `Extension`) → `Extension``


A lower-than-default precedence.

#### `state.Prec.lowest`
`**`lowest`**(`ext`: `Extension`) → `Extension``


The lowest precedence level. Meant for things that should end up near the end of the extension order.


#### `state.Compartment`
#### `class` Compartment


Extension compartments can be used to make a configuration dynamic. By `wrapping` part of your configuration in a compartment, you can later `replace` that part through a transaction. #### `state.Compartment.of` `**`of`**(`ext`: `Extension`) → `Extension`` Create an instance of this compartment to add to your `state configuration`.

#### `state.Compartment.reconfigure`
`**`reconfigure`**(`content`: `Extension`) → `StateEffect``


Create an `effect` that reconfigures this compartment.

#### `state.Compartment.get`
`**`get`**(`state`: `EditorState`) → `Extension` | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


Get the current content of the compartment in the state, or `undefined` if it isn't present.


### Range Sets


Range sets provide a data structure that can hold a collection of tagged, possibly overlapping `ranges` in such a way that they can efficiently be `mapped` though document changes. They are used for storing things like `decorations` or `gutter markers`.


#### `state.RangeValue`
#### `abstract class` RangeValue


Each range is associated with a value, which must inherit from this class. #### `state.RangeValue.eq` `**`eq`**(`other`: `RangeValue`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` Compare this value with another value. Used when comparing rangesets. The default implementation compares by identity. Unless you are only creating a fixed number of unique instances of your value type, it is a good idea to implement this properly.

#### `state.RangeValue.startSide`
`**`startSide`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The bias value at the start of the range. Determines how the range is positioned relative to other ranges starting at this position. Defaults to 0.

#### `state.RangeValue.endSide`
`**`endSide`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The bias value at the end of the range. Defaults to 0.

#### `state.RangeValue.mapMode`
`**`mapMode`**: `MapMode``


The mode with which the location of the range should be mapped when its `from` and `to` are the same, to decide whether a change deletes the range. Defaults to `MapMode.TrackDel`.

#### `state.RangeValue.point`
`**`point`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Determines whether this value marks a point range. Regular ranges affect the part of the document they cover, and are meaningless when empty. Point ranges have a meaning on their own. When non-empty, a point range is treated as atomic and shadows any ranges contained in it.

#### `state.RangeValue.range`
`**`range`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = from) → `Range``


Create a `range` with this value.


#### `state.Range`
#### `class` Range`T extends RangeValue>`


A range associates a value with a range of positions. #### `state.Range.from` `**`from`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The range's start position.

#### `state.Range.to`
`**`to`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Its end position.

#### `state.Range.value`
`**`value`**: `T``


The value associated with this range.


#### `state.RangeSet`
#### `class` RangeSet`T extends RangeValue>`


A range set stores a collection of `ranges` in a way that makes them efficient to `map` and `update`. This is an immutable data structure. #### `state.RangeSet.size` `**`size`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The number of ranges in the set.

#### `state.RangeSet.update`
`**`update`**(`updateSpec`: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) → `RangeSet``


Update the range set, optionally adding new ranges or filtering out existing ones. (Note: The type parameter is just there as a kludge to work around TypeScript variance issues that prevented `RangeSet` from being a subtype of `RangeSet` when `X` is a subtype of `Y`.) #### `state.RangeSet.update^updateSpec` `**`updateSpec`**` #### `state.RangeSet.update^updateSpec.add` `**`add`**?: readonly `Range`[]` An array of ranges to add. If given, this should be sorted by `from` position and `startSide` unless ``sort`` is given as `true`.

#### `state.RangeSet.update^updateSpec.sort`
`**`sort`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Indicates whether the library should sort the ranges in `add`. Defaults to `false`.

#### `state.RangeSet.update^updateSpec.filter`
`**`filter`**?: fn(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `value`: `U`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Filter the ranges already in the set. Only those for which this function returns `true` are kept.

#### `state.RangeSet.update^updateSpec.filterFrom`
`**`filterFrom`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Can be used to limit the range on which the filter is applied. Filtering only a small range, as opposed to the entire set, can make updates cheaper.

#### `state.RangeSet.update^updateSpec.filterTo`
`**`filterTo`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The end position to apply the filter to.


#### `state.RangeSet.map`
`**`map`**(`changes`: `ChangeDesc`) → `RangeSet``


Map this range set through a set of changes, return the new set.

#### `state.RangeSet.between`
`**`between`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `f`: fn(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `value`: `T`) → [false](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined))`


Iterate over the ranges that touch the region `from` to `to`, calling `f` for each. There is no guarantee that the ranges will be reported in any specific order. When the callback returns `false`, iteration stops.

#### `state.RangeSet.iter`
`**`iter`**(`from`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = 0) → `RangeCursor``


Iterate over the ranges in this set, in order, including all ranges that end at or after `from`.

#### `state.RangeSet^iter`
`static **`iter`**(`sets`: readonly `RangeSet`[], `from`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = 0) → `RangeCursor``


Iterate over the ranges in a collection of sets, in order, starting from `from`.

#### `state.RangeSet^compare`
`static **`compare`**(`oldSets`: readonly `RangeSet`[], `newSets`: readonly `RangeSet`[], textDiff: `ChangeDesc`, `comparator`: `RangeComparator`, minPointSize?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = -1)`


Iterate over two groups of sets, calling methods on `comparator` to notify it of possible differences. #### `state.RangeSet^compare^textDiff` `**`textDiff`**` This indicates how the underlying data changed between these ranges, and is needed to synchronize the iteration.

#### `state.RangeSet^compare^minPointSize`
`**`minPointSize`**`


Can be used to ignore all non-point ranges, and points below the given size. When -1, all ranges are compared.


#### `state.RangeSet^eq`
`static **`eq`**(`oldSets`: readonly `RangeSet`[], `newSets`: readonly `RangeSet`[], `from`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = 0, `to`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Compare the contents of two groups of range sets, returning true if they are equivalent in the given range.

#### `state.RangeSet^spans`
`static **`spans`**(`sets`: readonly `RangeSet`[], `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `iterator`: `SpanIterator`, minPointSize?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = -1) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Iterate over a group of range sets at the same time, notifying the iterator about the ranges covering every given piece of content. Returns the open count (see ``SpanIterator.span``) at the end of the iteration. #### `state.RangeSet^spans^minPointSize` `**`minPointSize`**` When given and greater than -1, only points of at least this size are taken into account.


#### `state.RangeSet^of`
`static **`of`**(`ranges`: readonly `Range`[] | `Range`, `sort`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = false) → `RangeSet``


Create a range set for the given range or array of ranges. By default, this expects the ranges to be *sorted* (by start position and, if two start at the same position, `value.startSide`). You can pass `true` as second argument to cause the method to sort them.

#### `state.RangeSet^join`
`static **`join`**(`sets`: readonly `RangeSet`[]) → `RangeSet``


Join an array of range sets into a single set.

#### `state.RangeSet^empty`
`static **`empty`**: `RangeSet``


The empty set of ranges.


#### `state.RangeCursor`
#### `interface` RangeCursor`T>`


A range cursor is an object that moves to the next range every time you call `next` on it. Note that, unlike ES6 iterators, these start out pointing at the first element, so you should call `next` only after reading the first range (if any). #### `state.RangeCursor.next` `**`next`**()` Move the iterator forward.

#### `state.RangeCursor.goto`
`**`goto`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))`


Jump the cursor to the given position.

#### `state.RangeCursor.value`
`**`value`**: `T` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


The next range's value. Holds `null` when the cursor has reached its end.

#### `state.RangeCursor.from`
`**`from`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The next range's start position.

#### `state.RangeCursor.to`
`**`to`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The next end position.

#### `state.RangeCursor.rank`
`**`rank`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The position of the set that this range comes from in the array of sets being iterated over.


#### `state.RangeSetBuilder`
#### `class` RangeSetBuilder`T extends RangeValue>`


A range set builder is a data structure that helps build up a `range set` directly, without first allocating an array of ``Range`` objects. #### `state.RangeSetBuilder.constructor` `new **`RangeSetBuilder`**()` Create an empty builder.

#### `state.RangeSetBuilder.add`
`**`add`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `value`: `T`)`


Add a range. Ranges should be added in sorted (by `from` and `value.startSide`) order.

#### `state.RangeSetBuilder.finish`
`**`finish`**() → `RangeSet``


Finish the range set. Returns the new set. The builder can't be used anymore after this has been called.


#### `state.RangeComparator`
#### `interface` RangeComparator`T extends RangeValue>`


Collection of methods used when comparing range sets. #### `state.RangeComparator.compareRange` `**`compareRange`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `activeA`: `T`[], `activeB`: `T`[])` Notifies the comparator that a range (in positions in the new document) has the given sets of values associated with it, which are different in the old (A) and new (B) sets.

#### `state.RangeComparator.comparePoint`
`**`comparePoint`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `pointA`: `T` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null), `pointB`: `T` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null))`


Notification for a changed (or inserted, or deleted) point range.

#### `state.RangeComparator.boundChange`
`**`boundChange`**?: fn(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))`


Notification for a changed boundary between ranges. For example, if the same span is covered by two partial ranges before and one bigger range after, this is called at the point where the ranges used to be split.


#### `state.SpanIterator`
#### `interface` SpanIterator`T extends RangeValue>`


Methods used when iterating over the spans created by a set of ranges. The entire iterated range will be covered with either `span` or `point` calls. #### `state.SpanIterator.span` `**`span`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `active`: readonly `T`[], `openStart`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))` Called for any ranges not covered by point decorations. `active` holds the values that the range is marked with (and may be empty). `openStart` indicates how many of those ranges are open (continued) at the start of the span.

#### `state.SpanIterator.point`
`**`point`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `value`: `T`, `active`: readonly `T`[], `openStart`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `index`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))`


Called when going over a point decoration. The active range decorations that cover the point and have a higher precedence are provided in `active`. The open count in `openStart` counts the number of those ranges that started before the point and. If the point started before the iterated range, `openStart` will be `active.length + 1` to signal this.


### Utilities


#### `state.combineConfig`
`**`combineConfig`**(`configs`: readonly [Partial](https://www.typescriptlang.org/docs/handbook/utility-types.html#partialtype)[], `defaults`: [Partial](https://www.typescriptlang.org/docs/handbook/utility-types.html#partialtype), `combine`?: {[`P` in keyof `Config`]: fn(`first`: `Config`[`P`], `second`: `Config`[`P`]) → `Config`[`P`]} = {}) → `Config``


Utility function for combining behaviors to fill in a config object from an array of provided configs. `defaults` should hold default values for all optional fields in `Config`. The function will, by default, error when a field gets two values that aren't `===`-equal, but you can provide combine functions per field to do something else.