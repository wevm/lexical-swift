---
'lexical-swift': patch
---

Fixed `LexicalUITextView` putting the iOS keyboard's unaccepted inline prediction into the editor's state, and leaving the keyboard's Shift state and predictions stale after text changed outside the keyboard, such as an app clearing the composer after sending.
