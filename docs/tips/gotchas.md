# CodeMirror 6 Tips and Gotchas

Hard-won discoveries and non-obvious behaviors.

## Active Line Highlighting Needs Alpha Transparency

When styling `.cm-activeLine`, always use an alpha/transparent background, not a solid color. The active line decoration sits behind the selection layer. If you use a solid background color, it will obscure the text selection, making it invisible or hard to see when the user selects text on the active line.

**Bad** - solid color hides selection:
```typescript
EditorView.theme({
  ".cm-activeLine": {
    backgroundColor: "#2a2a3a"  // Solid color - selection invisible!
  }
})
```

**Good** - alpha lets selection show through:
```typescript
EditorView.theme({
  ".cm-activeLine": {
    backgroundColor: "rgba(255, 255, 255, 0.04)"  // Transparent - selection visible
  }
})
```

If you're deriving the active line color from a theme (e.g., VS Code themes provide `editor.lineHighlightBackground`), apply alpha to it:

```typescript
// Example: apply 4% opacity to the foreground color as fallback
const activeLineBg = withAlpha(
  themeColors["editor.lineHighlightBackground"] ?? foregroundColor,
  0.04
)

EditorView.theme({
  ".cm-activeLine": { backgroundColor: activeLineBg },
  ".cm-activeLineGutter": { backgroundColor: activeLineBg }
})
```

The same applies to `.cm-activeLineGutter` which should use the same alpha background to stay visually consistent.
