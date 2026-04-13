# Reference Manual


CodeMirror is published as a set of NPM packages under the `@codemirror` scope. The core packages are listed in this reference guide.


Each package exposes [ECMAScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) and [CommonJS](https://flaviocopes.com/commonjs/) modules. You'll have to use some kind of [bundler](https://www.freecodecamp.org/news/javascript-modules-part-2-module-bundling-5020383cf306/) or [loader](https://github.com/marijnh/esmoduleserve) to run them in the browser.


The most important modules are ``state``, which contains the data structures that model the editor state, and ``view``, which provides the UI component for an editor.


A minimal editor might look like this:


```javascript
import {EditorView, keymap} from "@codemirror/view"
import {defaultKeymap} from "@codemirror/commands"

let myView = new EditorView({
  doc: "hello",
  extensions: [keymap.of(defaultKeymap)],
  parent: document.body
})
```


But such an editor is going to be rather primitive. To get functionality like `highlighting`, a `line number gutter`, or an `undo history`, you need to `add` more extensions to your editor.


To quickly get started, the `codemirror` package provides a bundle of extensions to set up a functioning editor.