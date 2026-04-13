# @codemirror/codemirror

## codemirror

This package depends on most of the core library packages and exports extension bundles to help set up a simple editor in a few lines of code.


#### `codemirror.basicSetup`
`**`basicSetup`**: `Extension``


This is an extension value that just pulls together a number of extensions that you might want in a basic editor. It is meant as a convenient helper to quickly set up CodeMirror without installing and importing a lot of separate packages. Specifically, it includes... - `the default keymap` - `line numbers` - `special character highlighting` - `the undo history` and `history keymap` - `a fold gutter` and `fold keymap` - `custom selection drawing` - `drop cursor` - `multiple selections` - `reindentation on input` - `the default highlight style` (as fallback) - `bracket matching` - `bracket closing` and `close brackets keymap` - `autocompletion` and `completion keymap` - `rectangular selection` and `crosshair cursor` - `active line highlighting` - `active line gutter highlighting` - `selection match highlighting` - `search` - `linting` (You'll probably want to add some language package to your setup too.) This extension does not allow customization. The idea is that, once you decide you want to configure your editor more precisely, you take this package's source (which is just a bunch of imports and an array literal), copy it into your own code, and adjust it as desired.


#### `codemirror.minimalSetup`
`**`minimalSetup`**: `Extension``


A minimal set of extensions to create a functional editor. Only includes `the default keymap`, `undo history` and `history keymap` `special character highlighting`, `custom selection drawing`, and `default highlight style`.


**re-export `**`EditorView`**`**