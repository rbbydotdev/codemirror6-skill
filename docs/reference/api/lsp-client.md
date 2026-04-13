# @codemirror/lsp-client

## @codemirror/lsp-client

### Client


#### `lsp-client.LSPClient`
#### `class` LSPClient


An LSP client manages a connection to a language server. It should be explicitly `connected` before use. #### `lsp-client.LSPClient.constructor` `new **`LSPClient`**(`config`?: `LSPClientConfig` = {})` Create a client object.

#### `lsp-client.LSPClient.workspace`
`**`workspace`**: `Workspace``


The client's `workspace`.

#### `lsp-client.LSPClient.serverCapabilities`
`**`serverCapabilities`**: [ServerCapabilities](https://microsoft.github.io/language-server-protocol/specifications/specification-current#serverCapabilities) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


The capabilities advertised by the server. Will be null when not connected or initialized.

#### `lsp-client.LSPClient.initializing`
`**`initializing`**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)`


A promise that resolves once the client connection is initialized. Will be replaced by a new promise object when you call `disconnect`.

#### `lsp-client.LSPClient.connected`
`**`connected`**: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)`


Whether this client is connected (has a transport).

#### `lsp-client.LSPClient.connect`
`**`connect`**(`transport`: `Transport`) → `LSPClient``


Connect this client to a server over the given transport. Will immediately start the initialization exchange with the server, and resolve `this.initializing` (which it also returns) when successful.

#### `lsp-client.LSPClient.disconnect`
`**`disconnect`**()`


Disconnect the client from the server.

#### `lsp-client.LSPClient.plugin`
`**`plugin`**(`fileURI`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `languageID`?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → `Extension``


Create a plugin for this client, to add to an editor configuration. This extension is necessary to use LSP-related functionality exported by this package. The returned extension will include the editor extensions included in this client's `configuration`. Creating an editor with this plugin will cause ``openFile`` to be called on the workspace. By default, the language ID given to the server for this file is derived from the editor's language configuration via ``Language.name``. You can pass in a specific ID as a third parameter.

#### `lsp-client.LSPClient.didOpen`
`**`didOpen`**(`file`: `WorkspaceFile`)`


Send a `textDocument/didOpen` notification to the server.

#### `lsp-client.LSPClient.didClose`
`**`didClose`**(`uri`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))`


Send a `textDocument/didClose` notification to the server.

#### `lsp-client.LSPClient.request`
`**`request`**(`method`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `params`: `Params`) → [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)`


Make a request to the server. Returns a promise that resolves to the response or rejects with a failure message. You'll probably want to use types from the `vscode-languageserver-protocol` package for the type parameters. The caller is responsible for `synchronizing` state before the request and correctly handling state drift caused by local changes that happend during the request.

#### `lsp-client.LSPClient.notification`
`**`notification`**(`method`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `params`: `Params`)`


Send a notification to the server.

#### `lsp-client.LSPClient.cancelRequest`
`**`cancelRequest`**(`params`: any)`


Cancel the in-progress request with the given parameter value (which is compared by identity).

#### `lsp-client.LSPClient.workspaceMapping`
`**`workspaceMapping`**() → `WorkspaceMapping``


Create a `workspace mapping` that tracks changes to files in this client's workspace, relative to the moment where it was created. Make sure you call ``destroy`` on the mapping when you're done with it.

#### `lsp-client.LSPClient.withMapping`
`**`withMapping`**(`f`: fn(`mapping`: `WorkspaceMapping`) → [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)) → [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)`


Run the given promise with a `workspace mapping` active. Automatically release the mapping when the promise resolves or rejects.

#### `lsp-client.LSPClient.sync`
`**`sync`**()`


Push any `pending changes` in the open files to the server. You'll want to call this before most types of requests, to make sure the server isn't working with outdated information.


#### `lsp-client.LSPClientConfig`
#### `type` LSPClientConfig


Configuration options that can be passed to the LSP client. #### `lsp-client.LSPClientConfig.rootUri` `**`rootUri`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` The project root URI passed to the server, when necessary.

#### `lsp-client.LSPClientConfig.workspace`
`**`workspace`**?: fn(`client`: `LSPClient`) → `Workspace``


An optional function to create a `workspace` object for the client to use. When not given, this will default to a simple workspace that only opens files that have an active editor, and only allows one editor per file.

#### `lsp-client.LSPClientConfig.timeout`
`**`timeout`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The amount of milliseconds after which requests are automatically timed out. Defaults to 3000.

#### `lsp-client.LSPClientConfig.sanitizeHTML`
`**`sanitizeHTML`**?: fn(`html`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


LSP servers can send Markdown code, which the client must render and display as HTML. Markdown can contain arbitrary HTML and is thus a potential channel for cross-site scripting attacks, if someone is able to compromise your LSP server or your connection to it. You can pass an HTML sanitizer here to strip out suspicious HTML structure.

#### `lsp-client.LSPClientConfig.highlightLanguage`
`**`highlightLanguage`**?: fn(`name`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → `Language` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


By default, the Markdown renderer will only be able to highlght code embedded in the Markdown text when its language tag matches the name of the language used by the editor. You can provide a function here that returns a CodeMirror language object for a given language tag to support more languages.

#### `lsp-client.LSPClientConfig.notificationHandlers`
`**`notificationHandlers`**?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)`


By default, the client will only handle the server notifications `window/logMessage` (logging warnings and errors to the console) and `window/showMessage`. You can pass additional handlers here. They will be tried before the built-in handlers, and override those when they return true.

#### `lsp-client.LSPClientConfig.unhandledNotification`
`**`unhandledNotification`**?: fn(`client`: `LSPClient`, `method`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `params`: any)`


When no handler is found for a notification, it will be passed to this function, if given.

#### `lsp-client.LSPClientConfig.extensions`
`**`extensions`**?: readonly (`Extension` | `LSPClientExtension`)[]`


Provide a set of extensions, which may be plain CodeMirror extensions, or objects containing additional client capabilities or notification handlers. Any CodeMirror extensions provided here will be included in the extension returned by ``LSPPlugin.create``.


#### `lsp-client.LSPClientExtension`
#### `type` LSPClientExtension


Objects of this type can be included in the ``extensions`` option to `LSPClient` to modularly configure client capabilities or notification handlers. #### `lsp-client.LSPClientExtension.clientCapabilities` `**`clientCapabilities`**?: [Record](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeystype)` Extra [client capabilities](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#clientCapabilities) to send to the server when initializing. The object provided here will be merged with the capabilities the client provides by default.

#### `lsp-client.LSPClientExtension.notificationHandlers`
`**`notificationHandlers`**?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)`


Additional `notification handlers`. These will be tried after notification handlers defined directly in the config object, and then in order of appearance in the ``extensions`` array.

#### `lsp-client.LSPClientExtension.editorExtension`
`**`editorExtension`**?: `Extension``


An optional CodeMirror extension to include.


#### `lsp-client.Transport`
#### `type` Transport


An object of this type should be used to wrap whatever transport layer you use to talk to your language server. Messages should contain only the JSON messages, no LSP headers. #### `lsp-client.Transport.send` `**`send`**(`message`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))` Send a message to the server. Should throw if the connection is broken somehow.

#### `lsp-client.Transport.subscribe`
`**`subscribe`**(`handler`: fn(`value`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)))`


Register a handler for messages coming from the server.

#### `lsp-client.Transport.unsubscribe`
`**`unsubscribe`**(`handler`: fn(`value`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)))`


Unregister a handler registered with `subscribe`.


#### `lsp-client.LSPPlugin`
#### `class` LSPPlugin


A plugin that connects a given editor to a language server client. #### `lsp-client.LSPPlugin.client` `**`client`**: `LSPClient`` The client connection.

#### `lsp-client.LSPPlugin.uri`
`**`uri`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The URI of this file.

#### `lsp-client.LSPPlugin.view`
`**`view`**: `EditorView``


The editor view that this plugin belongs to.

#### `lsp-client.LSPPlugin.docToHTML`
`**`docToHTML`**(`value`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [MarkupContent](https://microsoft.github.io/language-server-protocol/specifications/specification-current#markupContent), `defaultKind`?: [MarkupKind](https://microsoft.github.io/language-server-protocol/specifications/specification-current#markupKind) = "plaintext") → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Render a doc string from the server to HTML.

#### `lsp-client.LSPPlugin.toPosition`
`**`toPosition`**(`pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `doc`?: `Text` = this.view.state.doc) → [Position](https://microsoft.github.io/language-server-protocol/specifications/specification-current#position)`


Convert a CodeMirror document offset into an LSP `{line, character}` object. Defaults to using the view's current document, but can be given another one.

#### `lsp-client.LSPPlugin.fromPosition`
`**`fromPosition`**(`pos`: [Position](https://microsoft.github.io/language-server-protocol/specifications/specification-current#position), `doc`?: `Text` = this.view.state.doc) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Convert an LSP `{line, character}` object to a CodeMirror document offset.

#### `lsp-client.LSPPlugin.reportError`
`**`reportError`**(`message`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `err`: any)`


Display an error in this plugin's editor.

#### `lsp-client.LSPPlugin.syncedDoc`
`**`syncedDoc`**: `Text``


The version of the document that was synchronized to the server.

#### `lsp-client.LSPPlugin.unsyncedChanges`
`**`unsyncedChanges`**: `ChangeSet``


The changes accumulated in this editor that have not been sent to the server yet.

#### `lsp-client.LSPPlugin.clear`
`**`clear`**()`


Reset the `unsynced changes`. Should probably only be called by a `workspace`.

#### `lsp-client.LSPPlugin^get`
`static **`get`**(`view`: `EditorView`) → `LSPPlugin` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Get the LSP plugin associated with an editor, if any.

#### `lsp-client.LSPPlugin^create`
`static **`create`**(`client`: `LSPClient`, `fileURI`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `languageID`?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → `Extension``


Deprecated. Use ``LSPClient.plugin`` instead.


#### `lsp-client.WorkspaceMapping`
#### `class` WorkspaceMapping


A workspace mapping is used to track changes made to open documents, so that positions returned by a request can be interpreted in terms of the current, potentially changed document. #### `lsp-client.WorkspaceMapping.getMapping` `**`getMapping`**(`uri`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → `ChangeDesc` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)` Get the changes made to the document with the given URI since the mapping was created. Returns null for documents that aren't open.

#### `lsp-client.WorkspaceMapping.mapPos`
`**`mapPos`**(`uri`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `assoc`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)``**`mapPos`**(`uri`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `pos`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `assoc`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `mode`: `MapMode`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Map a position in the given file forward to the current document state.

#### `lsp-client.WorkspaceMapping.mapPosition`
`**`mapPosition`**(`uri`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `pos`: [Position](https://microsoft.github.io/language-server-protocol/specifications/specification-current#position), `assoc`?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)``**`mapPosition`**(`uri`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `pos`: [Position](https://microsoft.github.io/language-server-protocol/specifications/specification-current#position), `assoc`: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), `mode`: `MapMode`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Convert an LSP-style position referring to a document at the time the mapping was created to an offset in the current document.

#### `lsp-client.WorkspaceMapping.destroy`
`**`destroy`**()`


Disconnect this mapping from the client so that it will no longer be notified of new changes. You must make sure to call this on every mapping you create, except when you use ``withMapping``, which will automatically schedule a disconnect when the given promise resolves or aborts.


### Workspaces


#### `lsp-client.Workspace`
#### `abstract class` Workspace


Implementing your own workspace class can provide more control over the way files are loaded and managed when interacting with the language server. See ``LSPClientConfig.workspace``. #### `lsp-client.Workspace.constructor` `new **`Workspace`**(`client`: `LSPClient`)` The constructor, as called by the client when creating a workspace.

#### `lsp-client.Workspace.files`
`abstract **`files`**: `WorkspaceFile`[]`


The files currently open in the workspace.

#### `lsp-client.Workspace.client`
`**`client`**: `LSPClient``


The LSP client associated with this workspace.

#### `lsp-client.Workspace.getFile`
`**`getFile`**(`uri`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → `WorkspaceFile` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Find the open file with the given URI, if it exists. The default implementation just looks it up in `this.files`.

#### `lsp-client.Workspace.syncFiles`
`abstract **`syncFiles`**() → readonly {file: `WorkspaceFile`, prevDoc: `Text`, changes: `ChangeSet`}[]`


Check all open files for changes (usually from editors, but they may also come from other sources). When a file is changed, return a record that describes the changes, and update the file's ``version`` and ``doc`` properties to reflect the new version.

#### `lsp-client.Workspace.requestFile`
`**`requestFile`**(`uri`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)`


Called to request that the workspace open a file. The default implementation simply returns the file if it is open, null otherwise.

#### `lsp-client.Workspace.openFile`
`abstract **`openFile`**(`uri`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `languageId`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `view`: `EditorView`)`


Called when an editor is created for a file. The implementation should track the file in ``this.files`` and, if it wasn't open already, call ``LSPClient.didOpen``.

#### `lsp-client.Workspace.closeFile`
`abstract **`closeFile`**(`uri`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `view`: `EditorView`)`


Called when an editor holding this file is destroyed or reconfigured to no longer hold it. The implementation should track this and, when it closes the file, make sure to call ``LSPClient.didClose``.

#### `lsp-client.Workspace.connected`
`**`connected`**()`


Called when the client for this workspace is connected. The default implementation calls ``LSPClient.didOpen`` on all open files.

#### `lsp-client.Workspace.disconnected`
`**`disconnected`**()`


Called when the client for this workspace is disconnected. The default implementation does nothing.

#### `lsp-client.Workspace.updateFile`
`**`updateFile`**(`uri`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `update`: `TransactionSpec`)`


Called when a server-initiated change to a file is applied. The default implementation simply dispatches the update to the file's view, if the file is open and has a view.

#### `lsp-client.Workspace.displayFile`
`**`displayFile`**(`uri`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)`


When the client needs to put a file other than the one loaded in the current editor in front of the user, for example in ``jumpToDefinition``, it will call this function. It should make sure to create or find an editor with the file and make it visible to the user, or return null if this isn't possible.


#### `lsp-client.WorkspaceFile`
#### `interface` WorkspaceFile


A file that is open in a workspace. #### `lsp-client.WorkspaceFile.uri` `**`uri`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)` The file's unique URI.

#### `lsp-client.WorkspaceFile.languageId`
`**`languageId`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The LSP language ID for the file's content.

#### `lsp-client.WorkspaceFile.version`
`**`version`**: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


The current version of the file.

#### `lsp-client.WorkspaceFile.doc`
`**`doc`**: `Text``


The document corresponding to `this.version`. Will not reflect changes made after that version was synchronized. Will be updated, along with `version`, by ``syncFiles``.

#### `lsp-client.WorkspaceFile.getView`
`**`getView`**(`main`?: `EditorView`) → `EditorView` | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/null)`


Get an active editor view for this file, if there is one. For workspaces that support multiple views on a file, `main` indicates a preferred view.


### Extensions


#### `lsp-client.languageServerExtensions`
`**`languageServerExtensions`**() → readonly (`Extension` | `LSPClientExtension`)[]`


This function bundles all the extensions defined in this package, in a way that can be passed to the ``extensions`` option to `LSPClient`.


#### `lsp-client.languageServerSupport`
`**`languageServerSupport`**(`client`: `LSPClient`, `uri`: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), `languageID`?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) → `Extension``


Returns an extension that enables the `LSP plugin` as well as LSP based autocompletion, hover tooltips, and signature help, along with the keymaps for reformatting, renaming symbols, jumping to definition, and finding references. This function is deprecated. Prefer to directly use ``LSPPlugin.create`` and either add the extensions you need directly, or configure them in the client via ``languageServerExtensions``.


#### `lsp-client.serverCompletion`
`**`serverCompletion`**(`config`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) = {}) → `Extension``


Register the `language server completion source` as an autocompletion source. #### `lsp-client.serverCompletion^config` `**`config`**` #### `lsp-client.serverCompletion^config.override` `**`override`**?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)` By default, the completion source that asks the language server for completions is added as a regular source, in addition to any other sources. Set this to true to make it replace all completion sources.

#### `lsp-client.serverCompletion^config.validFor`
`**`validFor`**?: [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)`


Set a custom ``validFor`` expression to use in the completion results. By default, the library uses an expression that accepts word characters, optionally prefixed by any non-word prefixes found in the results.


#### `lsp-client.serverCompletionSource`
`**`serverCompletionSource`**: `CompletionSource``


A completion source that requests completions from a language server.


#### `lsp-client.serverDiagnostics`
`**`serverDiagnostics`**() → `LSPClientExtension``


#### `lsp-client.hoverTooltips`
`**`hoverTooltips`**(`config`?: {hoverTime?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)} = {}) → `Extension``


Create an extension that queries the language server for hover tooltips when the user hovers over the code with their pointer, and displays a tooltip when the server provides one.


#### `lsp-client.formatDocument`
`**`formatDocument`**: `Command``


This command asks the language server to reformat the document, and then applies the changes it returns.


#### `lsp-client.formatKeymap`
`**`formatKeymap`**: readonly `KeyBinding`[]`


A keymap that binds Shift-Alt-f to ``formatDocument``.


#### `lsp-client.renameSymbol`
`**`renameSymbol`**: `Command``


This command will, if the cursor is over a word, prompt the user for a new name for that symbol, and ask the language server to perform a rename of that symbol. Note that this may affect files other than the one loaded into this view. See the ``Workspace.updateFile`` method.


#### `lsp-client.renameKeymap`
`**`renameKeymap`**: readonly `KeyBinding`[]`


A keymap that binds F2 to ``renameSymbol``.


#### `lsp-client.signatureHelp`
`**`signatureHelp`**(`config`?: {keymap?: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)} = {}) → `Extension``


Returns an extension that enables signature help. Will bind the keys in ``signatureKeymap`` unless `keymap` is set to `false`.


#### `lsp-client.showSignatureHelp`
`**`showSignatureHelp`**: `Command``


Explicitly prompt the server to provide signature help at the cursor.


#### `lsp-client.nextSignature`
`**`nextSignature`**: `Command``


If there is an active signature tooltip with multiple signatures, move to the next one.


#### `lsp-client.prevSignature`
`**`prevSignature`**: `Command``


If there is an active signature tooltip with multiple signatures, move to the previous signature.


#### `lsp-client.signatureKeymap`
`**`signatureKeymap`**: readonly `KeyBinding`[]`


A keymap that binds - Ctrl-Shift-Space (Cmd-Shift-Space on macOS) to ``showSignatureHelp`` - Ctrl-Shift-ArrowUp (Cmd-Shift-ArrowUp on macOS) to ``prevSignature`` - Ctrl-Shift-ArrowDown (Cmd-Shift-ArrowDown on macOS) to ``nextSignature`` Note that these keys are automatically bound by ``signatureHelp`` unless you pass it `keymap: false`.


#### `lsp-client.jumpToDefinition`
`**`jumpToDefinition`**: `Command``


Jump to the definition of the symbol at the cursor. To support cross-file jumps, you'll need to implement ``Workspace.displayFile``.


#### `lsp-client.jumpToDeclaration`
`**`jumpToDeclaration`**: `Command``


Jump to the declaration of the symbol at the cursor.


#### `lsp-client.jumpToTypeDefinition`
`**`jumpToTypeDefinition`**: `Command``


Jump to the type definition of the symbol at the cursor.


#### `lsp-client.jumpToImplementation`
`**`jumpToImplementation`**: `Command``


Jump to the implementation of the symbol at the cursor.


#### `lsp-client.jumpToDefinitionKeymap`
`**`jumpToDefinitionKeymap`**: readonly `KeyBinding`[]`


Binds F12 to ``jumpToDefinition``.


#### `lsp-client.findReferences`
`**`findReferences`**: `Command``


Ask the server to locate all references to the symbol at the cursor. When the server can provide such references, show them as a list in a panel.


#### `lsp-client.closeReferencePanel`
`**`closeReferencePanel`**: `Command``


Close the reference panel, if it is open.


#### `lsp-client.findReferencesKeymap`
`**`findReferencesKeymap`**: readonly `KeyBinding`[]`


Binds Shift-F12 to ``findReferences`` and Escape to ``closeReferencePanel``.