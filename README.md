# CoreSwiftUI

Core Library for SwiftUI based development

## Multiline text on macOS

The package targets macOS 10.15 or later. Pass a binding so the editor and its parent share the same text.

```swift
import SwiftUI
import CoreSwiftUI

struct NotesView: View {
    @State private var notes = ""

    var body: some View {
        MultilineTextField(text: $notes, fontSize: 14, wordWrap: true)
    }
}
```
