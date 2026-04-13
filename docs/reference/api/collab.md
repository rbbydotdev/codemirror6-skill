# @codemirror/collab

## @codemirror/collab

This package provides the scaffolding for basic operational-transform based collaborative editing. When it is enabled, the editor will accumulate `local changes`, which can be sent to a central service. When new changes are received from the service, they can be applied to the state with ``receiveUpdates``.


See the [collaborative editing example](../../examples/collab) for a more detailed description of the protocol.


#### `collab.collab`
`**`collab`**(`config`?: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) = {}) → `Extension``


Create an instance of the collaborative editing plugin. #### `collab.collab^config` `**`config`**` #### `collab.collab^config.startVersion` `**`startVersion`**?: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)` The starting document version. Defaults to 0.

#### `collab.collab^config.clientID`
`**`clientID`**?: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


This client's identifying `ID`. Will be a randomly generated string if not provided.

#### `collab.collab^config.sharedEffects`
`**`sharedEffects`**?: fn(`tr`: `Transaction`) → readonly `StateEffect`[]`


It is possible to share information other than document changes through this extension. If you provide this option, your function will be called on each transaction, and the effects it returns will be sent to the server, much like changes are. Such effects are automatically remapped when conflicting remote changes come in.


#### `collab.Update`
#### `interface` Update


An update is a set of changes and effects. #### `collab.Update.changes` `**`changes`**: `ChangeSet`` The changes made by this update.

#### `collab.Update.effects`
`**`effects`**?: readonly `StateEffect`[]`


The effects in this update. There'll only ever be effects here when you configure your collab extension with a ``sharedEffects`` option.

#### `collab.Update.clientID`
`**`clientID`**: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


The `ID` of the client who created this update.


#### `collab.receiveUpdates`
`**`receiveUpdates`**(`state`: `EditorState`, `updates`: readonly `Update`[]) → `Transaction``


Create a transaction that represents a set of new updates received from the authority. Applying this transaction moves the state forward to adjust to the authority's view of the document.


#### `collab.sendableUpdates`
`**`sendableUpdates`**(`state`: `EditorState`) → readonly (`Update` & {origin: `Transaction`})[]`


Returns the set of locally made updates that still have to be sent to the authority. The returned objects will also have an `origin` property that points at the transaction that created them. This may be useful if you want to send along metadata like timestamps. (But note that the updates may have been mapped in the meantime, whereas the transaction is just the original transaction that created them.)


#### `collab.rebaseUpdates`
`**`rebaseUpdates`**(`updates`: readonly `Update`[], `over`: readonly {changes: `ChangeDesc`, clientID: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)}[]) → readonly `Update`[]`


Rebase and deduplicate an array of client-submitted updates that came in with an out-of-date version number. `over` should hold the updates that were accepted since the given version (or at least their change descs and client IDs). Will return an array of updates that, firstly, has updates that were already accepted filtered out, and secondly, has been moved over the other changes so that they apply to the current document version.


#### `collab.getSyncedVersion`
`**`getSyncedVersion`**(`state`: `EditorState`) → [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)`


Get the version up to which the collab plugin has synced with the central authority.


#### `collab.getClientID`
`**`getClientID`**(`state`: `EditorState`) → [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)`


Get this editor's collaborative editing client ID.