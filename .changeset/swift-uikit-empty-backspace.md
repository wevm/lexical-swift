---
'lexical-swift': patch
---

Fixed the iOS software keyboard's delete key at the start of a `LexicalUITextView` deleting forward instead of dispatching Backspace (`deleteContentBackward`), which also made it reach an empty editor with `allowsDeleteWhenEmpty`.
