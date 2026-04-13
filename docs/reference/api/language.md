# @codemirror/language

## @codemirror/language


#### `language.languageDataProp`
`**`languageDataProp`**: [NodeProp](https://lezer.codemirror.net/docs/ref/#common.NodeProp)>>`


Node prop stored in a parser's top syntax node to provide the facet that stores language-specific data for that language.


#### `language.Language`
#### `class` Language


A language object manages parsing and per-language `metadata`. Parse data is managed as a [Lezer](https://lezer.codemirror.net) tree. The class can be used directly, via the ``LRLanguage`` subclass for [Lezer](https://lezer.codemirror.net/) LR parsers, or via the ``StreamLanguage`` subclass for stream parsers. #### `language.Language.constructor` `new **`Language`**(`data`: `Facet`>, `parser`: [Parser](https://lezer.codemirror.net/docs/ref/#common.Parser), `extraExtensions`?: `Extension`[] = [], `name`?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) = "")` Construct a language object. If you need to invoke this directly, first define a data facet with ``defineLanguageFacet``, and then configure your parser to `attach` it to the language's outer syntax node.

#### `language.Language.extension`
`**`extension`**: `Extension``


The extension value to install this as the document language.

#### `language.Language.parser`
`**`parser`**: [Parser](https://lezer.codemirror.net/docs/ref/#common.Parser)`


The parser object. Can be useful when using this as a [nested parser](https://lezer.codemirror.net/docs/ref#common.Parser).

#### `language.Language.data`
`**`data`**: `Facet`>`


The `language data` facet used for this language.

#### `language.Language.name`
`**`name`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


A language name.

#### `language.Language.isActiveAt`
`**`isActiveAt`**(`state`: `EditorState`, `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `side`?: -1 | 0 | 1 = -1) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Query whether this language is active at the given position.

#### `language.Language.findRegions`
`**`findRegions`**(`state`: `EditorState`) → {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}[]`


Find the document regions that were parsed using this language. The returned regions will *include* any nested languages rooted in this language, when those exist.

#### `language.Language.allowsNesting`
`**`allowsNesting`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Indicates whether this language allows nested languages. The default implementation returns true.


#### `language.defineLanguageFacet`
`**`defineLanguageFacet`**(`baseData`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) → `Facet`>`


Helper function to define a facet (to be added to the top syntax node(s) for a language via ``languageDataProp``), that will be used to associate language data with the language. You probably only need this when subclassing ``Language``.


#### `language.Sublanguage`
#### `interface` Sublanguage


Some languages need to return different `language data` for some parts of their tree. Sublanguages, registered by adding a `node prop` to the language's top syntax node, provide a mechanism to do this. (Note that when using nested parsing, where nested syntax is parsed by a different parser and has its own top node type, you don't need a sublanguage.) #### `language.Sublanguage.type` `**`type`**?: "replace" | "extend"` Determines whether the data provided by this sublanguage should completely replace the regular data or be added to it (with higher-precedence). The default is `"extend"`.

#### `language.Sublanguage.test`
`**`test`**(`node`: [SyntaxNode](https://lezer.codemirror.net/docs/ref/#common.SyntaxNode), `state`: `EditorState`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


A predicate that returns whether the node at the queried position is part of the sublanguage.

#### `language.Sublanguage.facet`
`**`facet`**: `Facet`>`


The language data facet that holds the sublanguage's data. You'll want to use ``defineLanguageFacet`` to create this.


#### `language.sublanguageProp`
`**`sublanguageProp`**: [NodeProp](https://lezer.codemirror.net/docs/ref/#common.NodeProp)`


Syntax node prop used to register sublanguages. Should be added to the top level node type for the language.


#### `language.language`
`**`language`**: `Facet``


The facet used to associate a language with an editor state. Used by `Language` object's `extension` property (so you don't need to manually wrap your languages in this). Can be used to access the current language on a state.


#### `language.LRLanguage`
#### `class` LRLanguage `extends Language`


A subclass of ``Language`` for use with Lezer [LR parsers](https://lezer.codemirror.net/docs/ref#lr.LRParser) parsers. #### `language.LRLanguage.configure` `**`configure`**(`options`: [ParserConfig](https://lezer.codemirror.net/docs/ref/#lr.ParserConfig), `name`?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → `LRLanguage`` Create a new instance of this language with a reconfigured version of its parser and optionally a new name.

#### `language.LRLanguage^define`
`static **`define`**(`spec`: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) → `LRLanguage``


Define a language from a parser. #### `language.LRLanguage^define^spec` `**`spec`**` #### `language.LRLanguage^define^spec.name` `**`name`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` The `name` of the language.

#### `language.LRLanguage^define^spec.parser`
`**`parser`**: [LRParser](https://lezer.codemirror.net/docs/ref/#lr.LRParser)`


The parser to use. Should already have added editor-relevant node props (and optionally things like dialect and top rule) configured.

#### `language.LRLanguage^define^spec.languageData`
`**`languageData`**?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)`


`Language data` to register for this language.


#### `language.ParseContext`
#### `class` ParseContext


A parse context provided to parsers working on the editor content. #### `language.ParseContext.state` `**`state`**: `EditorState`` The current editor state.

#### `language.ParseContext.fragments`
`**`fragments`**: readonly [TreeFragment](https://lezer.codemirror.net/docs/ref/#common.TreeFragment)[]`


Tree fragments that can be reused by incremental re-parses.

#### `language.ParseContext.viewport`
`**`viewport`**: {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}`


The current editor viewport (or some overapproximation thereof). Intended to be used for opportunistically avoiding work (in which case ``skipUntilInView`` should be called to make sure the parser is restarted when the skipped region becomes visible).

#### `language.ParseContext.skipUntilInView`
`**`skipUntilInView`**(`from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))`


Notify the parse scheduler that the given region was skipped because it wasn't in view, and the parse should be restarted when it comes into view.

#### `language.ParseContext^getSkippingParser`
`static **`getSkippingParser`**(`until`?: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)) → [Parser](https://lezer.codemirror.net/docs/ref/#common.Parser)`


Returns a parser intended to be used as placeholder when asynchronously loading a nested parser. It'll skip its input and mark it as not-really-parsed, so that the next update will parse it again. When `until` is given, a reparse will be scheduled when that promise resolves.

#### `language.ParseContext^get`
`static **`get`**() → `ParseContext` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Get the context for the current parse, or `null` if no editor parse is in progress.


#### `language.syntaxTree`
`**`syntaxTree`**(`state`: `EditorState`) → [Tree](https://lezer.codemirror.net/docs/ref/#common.Tree)`


Get the syntax tree for a state, which is the current (possibly incomplete) parse tree of the active `language`, or the empty tree if there is no language available.


#### `language.ensureSyntaxTree`
`**`ensureSyntaxTree`**(`state`: `EditorState`, `upto`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `timeout`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = 50) → [Tree](https://lezer.codemirror.net/docs/ref/#common.Tree) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Try to get a parse tree that spans at least up to `upto`. The method will do at most `timeout` milliseconds of work to parse up to that point if the tree isn't already available.


#### `language.syntaxTreeAvailable`
`**`syntaxTreeAvailable`**(`state`: `EditorState`, `upto`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = state.doc.length) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Queries whether there is a full syntax tree available up to the given document position. If there isn't, the background parse process *might* still be working and update the tree further, but there is no guarantee of that—the parser will `stop working` when it has spent a certain amount of time or has moved beyond the visible viewport. Always returns false if no language has been enabled.


#### `language.forceParsing`
`**`forceParsing`**(`view`: `EditorView`, `upto`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = view.viewport.to, `timeout`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = 100) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Move parsing forward, and update the editor state afterwards to reflect the new tree. Will work for at most `timeout` milliseconds. Returns true if the parser managed get to the given position in that time.


#### `language.syntaxParserRunning`
`**`syntaxParserRunning`**(`view`: `EditorView`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Tells you whether the language parser is planning to do more parsing work (in a `requestIdleCallback` pseudo-thread) or has stopped running, either because it parsed the entire document, because it spent too much time and was cut off, or because there is no language parser enabled.


#### `language.LanguageSupport`
#### `class` LanguageSupport


This class bundles a `language` with an optional set of supporting extensions. Language packages are encouraged to export a function that optionally takes a configuration object and returns a `LanguageSupport` instance, as the main way for client code to use the package. #### `language.LanguageSupport.constructor` `new **`LanguageSupport`**(`language`: `Language`, `support`?: `Extension` = [])` Create a language support object.

#### `language.LanguageSupport.extension`
`**`extension`**: `Extension``


An extension including both the language and its support extensions. (Allowing the object to be used as an extension value itself.)

#### `language.LanguageSupport.language`
`**`language`**: `Language``


The language object.

#### `language.LanguageSupport.support`
`**`support`**: `Extension``


An optional set of supporting extensions. When nesting a language in another language, the outer language is encouraged to include the supporting extensions for its inner languages in its own set of support extensions.


#### `language.LanguageDescription`
#### `class` LanguageDescription


Language descriptions are used to store metadata about languages and to dynamically load them. Their main role is finding the appropriate language for a filename or dynamically loading nested parsers. #### `language.LanguageDescription.name` `**`name`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` The name of this language.

#### `language.LanguageDescription.alias`
`**`alias`**: readonly [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[]`


Alternative names for the mode (lowercased, includes `this.name`).

#### `language.LanguageDescription.extensions`
`**`extensions`**: readonly [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[]`


File extensions associated with this language.

#### `language.LanguageDescription.filename`
`**`filename`**: [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


Optional filename pattern that should be associated with this language.

#### `language.LanguageDescription.support`
`**`support`**: `LanguageSupport` | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


If the language has been loaded, this will hold its value.

#### `language.LanguageDescription.load`
`**`load`**() → [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)`


Start loading the the language. Will return a promise that resolves to a ``LanguageSupport`` object when the language successfully loads.

#### `language.LanguageDescription^of`
`static **`of`**(`spec`: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) → `LanguageDescription``


Create a language description. #### `language.LanguageDescription^of^spec` `**`spec`**` #### `language.LanguageDescription^of^spec.name` `**`name`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` The language's name.

#### `language.LanguageDescription^of^spec.alias`
`**`alias`**?: readonly [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[]`


An optional array of alternative names.

#### `language.LanguageDescription^of^spec.extensions`
`**`extensions`**?: readonly [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[]`


An optional array of filename extensions associated with this language.

#### `language.LanguageDescription^of^spec.filename`
`**`filename`**?: [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)`


An optional filename pattern associated with this language.

#### `language.LanguageDescription^of^spec.load`
`**`load`**?: fn() → [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)`


A function that will asynchronously load the language.

#### `language.LanguageDescription^of^spec.support`
`**`support`**?: `LanguageSupport``


Alternatively to `load`, you can provide an already loaded support object. Either this or `load` should be provided.


#### `language.LanguageDescription^matchFilename`
`static **`matchFilename`**(`descs`: readonly `LanguageDescription`[], `filename`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → `LanguageDescription` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Look for a language in the given array of descriptions that matches the filename. Will first match ``filename`` patterns, and then `extensions`, and return the first language that matches.

#### `language.LanguageDescription^matchLanguageName`
`static **`matchLanguageName`**(`descs`: readonly `LanguageDescription`[], `name`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `fuzzy`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) = true) → `LanguageDescription` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Look for a language whose name or alias matches the the given name (case-insensitively). If `fuzzy` is true, and no direct matchs is found, this'll also search for a language whose name or alias occurs in the string (for names shorter than three characters, only when surrounded by non-word characters).


#### `language.DocInput`
#### `class` DocInput `implements Input`


Lezer-style [`Input`](https://lezer.codemirror.net/docs/ref#common.Input) object for a ``Text`` object. #### `language.DocInput.constructor` `new **`DocInput`**(`doc`: `Text`)` Create an input object for the given document.

#### `language.DocInput.doc`
`**`doc`**: `Text``


### Highlighting


#### `language.HighlightStyle`
#### `class` HighlightStyle `implements Highlighter`


A highlight style associates CSS styles with highlighting [tags](https://lezer.codemirror.net/docs/ref#highlight.Tag). #### `language.HighlightStyle.module` `**`module`**: [StyleModule](https://github.com/marijnh/style-mod#documentation) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)` A style module holding the CSS rules for this highlight style. When using [`highlightTree`](https://lezer.codemirror.net/docs/ref#highlight.highlightTree) outside of the editor, you may want to manually mount this module to show the highlighting.

#### `language.HighlightStyle.specs`
`**`specs`**: readonly `TagStyle`[]`


The tag styles used to create this highlight style.

#### `language.HighlightStyle^define`
`static **`define`**(`specs`: readonly `TagStyle`[], `options`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) → `HighlightStyle``


Create a highlighter style that associates the given styles to the given tags. The specs must be objects that hold a style tag or array of tags in their `tag` property, and either a single `class` property providing a static CSS class (for highlighter that rely on external styling), or a [`style-mod`](https://github.com/marijnh/style-mod#documentation)-style set of CSS properties (which define the styling for those tags). The CSS rules created for a highlighter will be emitted in the order of the spec's properties. That means that for elements that have multiple tags associated with them, styles defined further down in the list will have a higher CSS precedence than styles defined earlier. #### `language.HighlightStyle^define^options` `**`options`**` #### `language.HighlightStyle^define^options.scope` `**`scope`**?: `Language` | [NodeType](https://lezer.codemirror.net/docs/ref/#common.NodeType)` By default, highlighters apply to the entire document. You can scope them to a single language by providing the language object or a language's top node type here.

#### `language.HighlightStyle^define^options.all`
`**`all`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [StyleSpec](https://github.com/marijnh/style-mod#documentation)`


Add a style to *all* content. Probably only useful in combination with `scope`.

#### `language.HighlightStyle^define^options.themeType`
`**`themeType`**?: "dark" | "light"`


Specify that this highlight style should only be active then the theme is dark or light. By default, it is active regardless of theme.


#### `language.syntaxHighlighting`
`**`syntaxHighlighting`**(`highlighter`: [Highlighter](https://lezer.codemirror.net/docs/ref/#highlight.Highlighter), `options`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) → `Extension``


Wrap a highlighter in an editor extension that uses it to apply syntax highlighting to the editor content. When multiple (non-fallback) styles are provided, the styling applied is the union of the classes they emit. #### `language.syntaxHighlighting^options` `**`options`**` #### `language.syntaxHighlighting^options.fallback` `**`fallback`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` When enabled, this marks the highlighter as a fallback, which only takes effect if no other highlighters are registered.


#### `language.TagStyle`
#### `interface` TagStyle


The type of object used in ``HighlightStyle.define``. Assigns a style to one or more highlighting [tags](https://lezer.codemirror.net/docs/ref#highlight.Tag), which can either be a fixed class name (which must be defined elsewhere), or a set of CSS properties, for which the library will define an anonymous class. #### `language.TagStyle.tag` `**`tag`**: [Tag](https://lezer.codemirror.net/docs/ref/#highlight.Tag) | readonly [Tag](https://lezer.codemirror.net/docs/ref/#highlight.Tag)[]` The tag or tags to target.

#### `language.TagStyle.class`
`**`class`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


If given, this maps the tags to a fixed class name.

#### `language.TagStyle^string`
`**`[string]`**: any`


Any further properties (if `class` isn't given) will be interpreted as in style objects given to [style-mod](https://github.com/marijnh/style-mod#documentation). (The type here is `any` because of TypeScript limitations.)


#### `language.defaultHighlightStyle`
`**`defaultHighlightStyle`**: `HighlightStyle``


A default highlight style (works well with light themes).


#### `language.highlightingFor`
`**`highlightingFor`**(`state`: `EditorState`, `tags`: readonly [Tag](https://lezer.codemirror.net/docs/ref/#highlight.Tag)[], `scope`?: [NodeType](https://lezer.codemirror.net/docs/ref/#common.NodeType)) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Returns the CSS classes (if any) that the highlighters active in the state would assign to the given style [tags](https://lezer.codemirror.net/docs/ref#highlight.Tag) and (optional) language `scope`.


#### `language.bidiIsolates`
`**`bidiIsolates`**(`options`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) = {}) → `Extension``


Make sure nodes [marked](https://lezer.codemirror.net/docs/ref/#common.NodeProp%5Eisolate) as isolating for bidirectional text are rendered in a way that isolates them from the surrounding text. #### `language.bidiIsolates^options` `**`options`**` #### `language.bidiIsolates^options.alwaysIsolate` `**`alwaysIsolate`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` By default, isolating elements are only added when the editor direction isn't uniformly left-to-right, or if it is, on lines that contain right-to-left character. When true, disable this optimization and add them everywhere.


### Folding


These exports provide commands and other functionality related to code folding (temporarily hiding pieces of code).


#### `language.foldService`
`**`foldService`**: `Facet`fn(`state`: `EditorState`, `lineStart`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `lineEnd`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)} | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)>`


A facet that registers a code folding service. When called with the extent of a line, such a function should return a foldable range that starts on that line (but continues beyond it), if one can be found.


#### `language.foldNodeProp`
`**`foldNodeProp`**: [NodeProp](https://lezer.codemirror.net/docs/ref/#common.NodeProp)fn(`node`: [SyntaxNode](https://lezer.codemirror.net/docs/ref/#common.SyntaxNode), `state`: `EditorState`) → {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)} | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)>`


This node prop is used to associate folding information with syntax node types. Given a syntax node, it should check whether that tree is foldable and return the range that can be collapsed when it is.


#### `language.foldInside`
`**`foldInside`**(`node`: [SyntaxNode](https://lezer.codemirror.net/docs/ref/#common.SyntaxNode)) → {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)} | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


`Fold` function that folds everything but the first and the last child of a syntax node. Useful for nodes that start and end with delimiters.


#### `language.foldable`
`**`foldable`**(`state`: `EditorState`, `lineStart`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `lineEnd`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)} | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Check whether the given line is foldable. First asks any fold services registered through ``foldService``, and if none of them return a result, tries to query the `fold node prop` of syntax nodes that cover the end of the line.


#### `language.foldCode`
`**`foldCode`**: `Command``


Fold the lines that are selected, if possible.


#### `language.unfoldCode`
`**`unfoldCode`**: `Command``


Unfold folded ranges on selected lines.


#### `language.toggleFold`
`**`toggleFold`**: `Command``


Toggle folding at cursors. Unfolds if there is an existing fold starting in that line, tries to find a foldable range around it otherwise.


#### `language.foldAll`
`**`foldAll`**: `Command``


Fold all top-level foldable ranges. Note that, in most cases, folding information will depend on the `syntax tree`, and folding everything may not work reliably when the document hasn't been fully parsed (either because the editor state was only just initialized, or because the document is so big that the parser decided not to parse it entirely).


#### `language.unfoldAll`
`**`unfoldAll`**: `Command``


Unfold all folded code.


#### `language.foldKeymap`
`**`foldKeymap`**: readonly `KeyBinding`[]`


Default fold-related key bindings. - Ctrl-Shift-[ (Cmd-Alt-[ on macOS): ``foldCode``. - Ctrl-Shift-] (Cmd-Alt-] on macOS): ``unfoldCode``. - Ctrl-Alt-[: ``foldAll``. - Ctrl-Alt-]: ``unfoldAll``.


#### `language.codeFolding`
`**`codeFolding`**(`config`?: Object) → `Extension``


Create an extension that configures code folding. #### `language.codeFolding^config` `**`config`**` #### `language.codeFolding^config.placeholderDOM` `**`placeholderDOM`**?: fn(`view`: `EditorView`, `onclick`: fn(`event`: [Event](https://developer.mozilla.org/en-US/docs/DOM/event)), `prepared`: any) → [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)` A function that creates the DOM element used to indicate the position of folded code. The `onclick` argument is the default click event handler, which toggles folding on the line that holds the element, and should probably be added as an event handler to the returned element. If ``preparePlaceholder`` is given, its result will be passed as 3rd argument. Otherwise, this will be null. When this option isn't given, the `placeholderText` option will be used to create the placeholder element.

#### `language.codeFolding^config.placeholderText`
`**`placeholderText`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Text to use as placeholder for folded text. Defaults to `"…"`. Will be styled with the `"cm-foldPlaceholder"` class.

#### `language.codeFolding^config.preparePlaceholder`
`**`preparePlaceholder`**?: fn(`state`: `EditorState`, `range`: {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}) → any`


Given a range that is being folded, create a value that describes it, to be used by `placeholderDOM` to render a custom widget that, for example, indicates something about the folded range's size or type.


#### `language.foldGutter`
`**`foldGutter`**(`config`?: Object = {}) → `Extension``


Create an extension that registers a fold gutter, which shows a fold status indicator before foldable lines (which can be clicked to fold or unfold the line). #### `language.foldGutter^config` `**`config`**` #### `language.foldGutter^config.markerDOM` `**`markerDOM`**?: fn(`open`: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)` A function that creates the DOM element used to indicate a given line is folded or can be folded. When not given, the `openText`/`closeText` option will be used instead.

#### `language.foldGutter^config.openText`
`**`openText`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Text used to indicate that a given line can be folded. Defaults to `"⌄"`.

#### `language.foldGutter^config.closedText`
`**`closedText`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Text used to indicate that a given line is folded. Defaults to `"›"`.

#### `language.foldGutter^config.domEventHandlers`
`**`domEventHandlers`**?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)fn(`view`: `EditorView`, `line`: `BlockInfo`, `event`: [Event](https://developer.mozilla.org/en-US/docs/DOM/event)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>`


Supply event handlers for DOM events on this gutter.

#### `language.foldGutter^config.foldingChanged`
`**`foldingChanged`**?: fn(`update`: `ViewUpdate`) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When given, if this returns true for a given view update, recompute the fold markers.


The following functions provide more direct, low-level control over the fold state.


#### `language.foldedRanges`
`**`foldedRanges`**(`state`: `EditorState`) → `DecorationSet``


Get a `range set` containing the folded ranges in the given state.


#### `language.foldState`
`**`foldState`**: `StateField``


The state field that stores the folded ranges (as a `decoration set`). Can be passed to ``EditorState.toJSON`` and ``fromJSON`` to serialize the fold state.


#### `language.foldEffect`
`**`foldEffect`**: `StateEffectType``


State effect that can be attached to a transaction to fold the given range. (You probably only need this in exceptional circumstances—usually you'll just want to let ``foldCode`` and the `fold gutter` create the transactions.)


#### `language.unfoldEffect`
`**`unfoldEffect`**: `StateEffectType``


State effect that unfolds the given range (if it was folded).


### Indentation


#### `language.indentService`
`**`indentService`**: `Facet`fn(`context`: `IndentContext`, `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null) | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)>`


Facet that defines a way to provide a function that computes the appropriate indentation depth, as a column number (see ``indentString``), at the start of a given line. A return value of `null` indicates no indentation can be determined, and the line should inherit the indentation of the one above it. A return value of `undefined` defers to the next indent service.


#### `language.indentNodeProp`
`**`indentNodeProp`**: [NodeProp](https://lezer.codemirror.net/docs/ref/#common.NodeProp)`


A syntax tree node prop used to associate indentation strategies with node types. Such a strategy is a function from an indentation context to a column number (see also ``indentString``) or null, where null indicates that no definitive indentation can be determined.


#### `language.getIndentation`
`**`getIndentation`**(`context`: `IndentContext` | `EditorState`, `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Get the indentation, as a column number, at the given position. Will first consult any `indent services` that are registered, and if none of those return an indentation, this will check the syntax tree for the `indent node prop` and use that if found. Returns a number when an indentation could be determined, and null otherwise.


#### `language.indentRange`
`**`indentRange`**(`state`: `EditorState`, `from`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `to`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `ChangeSet``


Create a change set that auto-indents all lines touched by the given document range.


#### `language.indentUnit`
`**`indentUnit`**: `Facet``


Facet for overriding the unit by which indentation happens. Should be a string consisting entirely of the same whitespace character. When not set, this defaults to 2 spaces.


#### `language.getIndentUnit`
`**`getIndentUnit`**(`state`: `EditorState`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Return the *column width* of an indent unit in the state. Determined by the ``indentUnit`` facet, and ``tabSize`` when that contains tabs.


#### `language.indentString`
`**`indentString`**(`state`: `EditorState`, `cols`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Create an indentation string that covers columns 0 to `cols`. Will use tabs for as much of the columns as possible when the ``indentUnit`` facet contains tabs.


#### `language.IndentContext`
#### `class` IndentContext


Indentation contexts are used when calling `indentation services`. They provide helper utilities useful in indentation logic, and can selectively override the indentation reported for some lines. #### `language.IndentContext.constructor` `new **`IndentContext`**(`state`: `EditorState`, `options`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) = {})` Create an indent context. #### `language.IndentContext.constructor^options` `**`options`**` #### `language.IndentContext.constructor^options.overrideIndentation` `**`overrideIndentation`**?: fn(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` Override line indentations provided to the indentation helper function, which is useful when implementing region indentation, where indentation for later lines needs to refer to previous lines, which may have been reindented compared to the original start state. If given, this function should return -1 for lines (given by start position) that didn't change, and an updated indentation otherwise.

#### `language.IndentContext.constructor^options.simulateBreak`
`**`simulateBreak`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Make it look, to the indent logic, like a line break was added at the given position (which is mostly just useful for implementing something like ``insertNewlineAndIndent``).

#### `language.IndentContext.constructor^options.simulateDoubleBreak`
`**`simulateDoubleBreak`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


When `simulateBreak` is given, this can be used to make the simulated break behave like a double line break.


#### `language.IndentContext.unit`
`**`unit`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The indent unit (number of columns per indentation level).

#### `language.IndentContext.state`
`**`state`**: `EditorState``


The editor state.

#### `language.IndentContext.lineAt`
`**`lineAt`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `bias`?: -1 | 1 = 1) → {text: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}`


Get a description of the line at the given position, taking `simulated line breaks` into account. If there is such a break at `pos`, the `bias` argument determines whether the part of the line line before or after the break is used.

#### `language.IndentContext.textAfterPos`
`**`textAfterPos`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `bias`?: -1 | 1 = 1) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Get the text directly after `pos`, either the entire line or the next 100 characters, whichever is shorter.

#### `language.IndentContext.column`
`**`column`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `bias`?: -1 | 1 = 1) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Find the column for the given position.

#### `language.IndentContext.countColumn`
`**`countColumn`**(`line`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `pos`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) = line.length) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Find the column position (taking tabs into account) of the given position in the given string.

#### `language.IndentContext.lineIndent`
`**`lineIndent`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `bias`?: -1 | 1 = 1) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Find the indentation column of the line at the given point.

#### `language.IndentContext.simulatedBreak`
`**`simulatedBreak`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Returns the `simulated line break` for this context, if any.


#### `language.TreeIndentContext`
#### `class` TreeIndentContext `extends IndentContext`


Objects of this type provide context information and helper methods to indentation functions registered on syntax nodes. #### `language.TreeIndentContext.pos` `**`pos`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The position at which indentation is being computed.

#### `language.TreeIndentContext.node`
`**`node`**: [SyntaxNode](https://lezer.codemirror.net/docs/ref/#common.SyntaxNode)`


The syntax tree node to which the indentation strategy applies.

#### `language.TreeIndentContext.textAfter`
`**`textAfter`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Get the text directly after `this.pos`, either the entire line or the next 100 characters, whichever is shorter.

#### `language.TreeIndentContext.baseIndent`
`**`baseIndent`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Get the indentation at the reference line for `this.node`, which is the line on which it starts, unless there is a node that is *not* a parent of this node covering the start of that line. If so, the line at the start of that node is tried, again skipping on if it is covered by another such node.

#### `language.TreeIndentContext.baseIndentFor`
`**`baseIndentFor`**(`node`: [SyntaxNode](https://lezer.codemirror.net/docs/ref/#common.SyntaxNode)) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Get the indentation for the reference line of the given node (see ``baseIndent``).

#### `language.TreeIndentContext.continue`
`**`continue`**() → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Continue looking for indentations in the node's parent nodes, and return the result of that.


#### `language.delimitedIndent`
`**`delimitedIndent`**({closing: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), align?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean), units?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}) → fn(`context`: `TreeIndentContext`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


An indentation strategy for delimited (usually bracketed) nodes. Will, by default, indent one unit more than the parent's base indent unless the line starts with a closing token. When `align` is true and there are non-skipped nodes on the node's opening line, the content of the node will be aligned with the end of the opening node, like this: ```javascript foo(bar, baz) ```


#### `language.continuedIndent`
`**`continuedIndent`**({except?: [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp), units?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)} = {}) → fn(`context`: `TreeIndentContext`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Creates an indentation strategy that, by default, indents continued lines one unit more than the node's base indentation. You can provide `except` to prevent indentation of lines that match a pattern (for example `/^else\b/` in `if`/`else` constructs), and you can change the amount of units used with the `units` option.


#### `language.flatIndent`
`**`flatIndent`**(`context`: `TreeIndentContext`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


An indentation strategy that aligns a node's content to its base indentation.


#### `language.indentOnInput`
`**`indentOnInput`**() → `Extension``


Enables reindentation on input. When a language defines an `indentOnInput` field in its `language data`, which must hold a regular expression, the line at the cursor will be reindented whenever new text is typed and the input from the start of the line up to the cursor matches that regexp. To avoid unneccesary reindents, it is recommended to start the regexp with `^` (usually followed by `\s*`), and end it with `$`. For example, `/^\s*\}$/` will reindent when a closing brace is added at the start of a line.


### Bracket Matching


#### `language.bracketMatching`
`**`bracketMatching`**(`config`?: `Config` = {}) → `Extension``


Create an extension that enables bracket matching. Whenever the cursor is next to a bracket, that bracket and the one it matches are highlighted. Or, when no matching bracket is found, another highlighting style is used to indicate this.


#### `language.Config`
#### `interface` Config


#### `language.Config.afterCursor` `**`afterCursor`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` Whether the bracket matching should look at the character after the cursor when matching (if the one before isn't a bracket). Defaults to true.

#### `language.Config.brackets`
`**`brackets`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The bracket characters to match, as a string of pairs. Defaults to `"()[]{}"`. Note that these are only used as fallback when there is no [matching information](https://lezer.codemirror.net/docs/ref/#common.NodeProp%5EclosedBy) in the syntax tree.

#### `language.Config.maxScanDistance`
`**`maxScanDistance`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The maximum distance to scan for matching brackets. This is only relevant for brackets not encoded in the syntax tree. Defaults to 10 000.

#### `language.Config.renderMatch`
`**`renderMatch`**?: fn(`match`: `MatchResult`, `state`: `EditorState`) → readonly `Range`[]`


Can be used to configure the way in which brackets are decorated. The default behavior is to add the `cm-matchingBracket` class for matching pairs, and `cm-nonmatchingBracket` for mismatched pairs or single brackets.


#### `language.matchBrackets`
`**`matchBrackets`**(`state`: `EditorState`, `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `dir`: -1 | 1, `config`?: `Config` = {}) → `MatchResult` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Find the matching bracket for the token at `pos`, scanning direction `dir`. Only the `brackets` and `maxScanDistance` properties are used from `config`, if given. Returns null if no bracket was found at `pos`, or a match result otherwise.


#### `language.MatchResult`
#### `interface` MatchResult


The result returned from `matchBrackets`. #### `language.MatchResult.start` `**`start`**: {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}` The extent of the bracket token found.

#### `language.MatchResult.end`
`**`end`**?: {from: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), to: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)}`


The extent of the matched token, if any was found.

#### `language.MatchResult.matched`
`**`matched`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether the tokens match. This can be false even when `end` has a value, if that token doesn't match the opening token.


#### `language.bracketMatchingHandle`
`**`bracketMatchingHandle`**: [NodeProp](https://lezer.codemirror.net/docs/ref/#common.NodeProp)`


When larger syntax nodes, such as HTML tags, are marked as opening/closing, it can be a bit messy to treat the whole node as a matchable bracket. This node prop allows you to define, for such a node, a ‘handle’—the part of the node that is highlighted, and that the cursor must be on to activate highlighting in the first place.


### Stream Parser


Stream parsers provide a way to adapt language modes written in the CodeMirror 5 style (see [@codemirror/legacy-modes](https://github.com/codemirror/legacy-modes)) to the `Language` interface.


#### `language.StreamLanguage`
#### `class` StreamLanguage`State>` `extends Language`


A `language` class based on a CodeMirror 5-style `streaming parser`. #### `language.StreamLanguage^define` `static **`define`**(`spec`: `StreamParser`) → `StreamLanguage`` Define a stream language.


#### `language.StreamParser`
#### `interface` StreamParser`State>`


A stream parser parses or tokenizes content from start to end, emitting tokens as it goes over it. It keeps a mutable (but copyable) object with state, in which it can store information about the current context. #### `language.StreamParser.name` `**`name`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` A name for this language.

#### `language.StreamParser.startState`
`**`startState`**?: fn(`indentUnit`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → `State``


Produce a start state for the parser.

#### `language.StreamParser.token`
`**`token`**(`stream`: `StringStream`, `state`: `State`) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Read one token, advancing the stream past it, and returning a string indicating the token's style tag—either the name of one of the tags in [`tags`](https://lezer.codemirror.net/docs/ref#highlight.tags) or ``tokenTable``, or such a name suffixed by one or more tag [modifier](https://lezer.codemirror.net/docs/ref#highlight.Tag%5EdefineModifier) names, separated by periods. For example `"keyword"` or "`variableName.constant"`, or a space-separated set of such token types. It is okay to return a zero-length token, but only if that updates the state so that the next call will return a non-empty token again.

#### `language.StreamParser.blankLine`
`**`blankLine`**?: fn(`state`: `State`, `indentUnit`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))`


This notifies the parser of a blank line in the input. It can update its state here if it needs to.

#### `language.StreamParser.copyState`
`**`copyState`**?: fn(`state`: `State`) → `State``


Copy a given state. By default, a shallow object copy is done which also copies arrays held at the top level of the object.

#### `language.StreamParser.indent`
`**`indent`**?: fn(`state`: `State`, `textAfter`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `context`: `IndentContext`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Compute automatic indentation for the line that starts with the given state and text.

#### `language.StreamParser.languageData`
`**`languageData`**?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)`


Default `language data` to attach to this language.

#### `language.StreamParser.tokenTable`
`**`tokenTable`**?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)`


Extra tokens to use in this parser. When the tokenizer returns a token name that exists as a property in this object, the corresponding tags will be assigned to the token.

#### `language.StreamParser.mergeTokens`
`**`mergeTokens`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


By default, adjacent tokens of the same type are merged in the output tree. Set this to false to disable that.


#### `language.StringStream`
#### `class` StringStream


Encapsulates a single line of input. Given to stream syntax code, which uses it to tokenize the content. #### `language.StringStream.constructor` `new **`StringStream`**(`string`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `tabSize`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `indentUnit`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `overrideIndent`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))` Create a stream.

#### `language.StringStream.pos`
`**`pos`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The current position on the line.

#### `language.StringStream.start`
`**`start`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The start position of the current token.

#### `language.StringStream.string`
`**`string`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The line.

#### `language.StringStream.indentUnit`
`**`indentUnit`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The current indent unit size.

#### `language.StringStream.eol`
`**`eol`**() → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


True if we are at the end of the line.

#### `language.StringStream.sol`
`**`sol`**() → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


True if we are at the start of the line.

#### `language.StringStream.peek`
`**`peek`**() → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


Get the next code unit after the current position, or undefined if we're at the end of the line.

#### `language.StringStream.next`
`**`next`**() → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


Read the next code unit and advance `this.pos`.

#### `language.StringStream.eat`
`**`eat`**(`match`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) | fn(`ch`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


Match the next character against the given string, regular expression, or predicate. Consume and return it if it matches.

#### `language.StringStream.eatWhile`
`**`eatWhile`**(`match`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) | fn(`ch`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Continue matching characters that match the given string, regular expression, or predicate function. Return true if any characters were consumed.

#### `language.StringStream.eatSpace`
`**`eatSpace`**() → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Consume whitespace ahead of `this.pos`. Return true if any was found.

#### `language.StringStream.skipToEnd`
`**`skipToEnd`**()`


Move to the end of the line.

#### `language.StringStream.skipTo`
`**`skipTo`**(`ch`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)`


Move to directly before the given character, if found on the current line.

#### `language.StringStream.backUp`
`**`backUp`**(`n`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))`


Move back `n` characters.

#### `language.StringStream.column`
`**`column`**() → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Get the column position at `this.pos`.

#### `language.StringStream.indentation`
`**`indentation`**() → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Get the indentation column of the current line.

#### `language.StringStream.match`
`**`match`**(`pattern`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp), `consume`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean), `caseInsensitive`?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) → [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | [RegExpMatchArray](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/match#Return_value) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Match the input against the given string or regular expression (which should start with a `^`). Return true or the regexp match if it matches. Unless `consume` is set to `false`, this will move `this.pos` past the matched text. When matching a string `caseInsensitive` can be set to true to make the match case-insensitive.

#### `language.StringStream.current`
`**`current`**() → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Get the current token.