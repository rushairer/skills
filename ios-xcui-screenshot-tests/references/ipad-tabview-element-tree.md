# iPad TabView Element Tree

## The Problem

SwiftUI `TabView` renders a completely different UI element hierarchy on iPad vs iPhone.

### iPhone element tree

```
TabBar
  Button "Items" (identifier: "tab-items")
  Button "Settings" (identifier: "tab-settings")
```

Accessible via: `app.tabBars.buttons.element(boundBy: 0)`

### iPad element tree

iPadOS uses `_UIFloatingTabBarItemCell` which creates:

```
Button "Items" (identifier: "tab-items")   // from Tab label
Button "Items" (identifier: "tab-items")   // duplicate from floating cell
```

This means `app.buttons["tab-items"]` throws:

```
Multiple matching elements found
```

## The Fix

Always use `.matching(identifier:).firstMatch` on iPad:

```swift
app.buttons.matching(identifier: "tab-items").firstMatch.tap()
```

Never use the subscript shorthand on iPad:

```swift
// WRONG on iPad — throws if duplicates exist
app.buttons["tab-items"].tap()
```

## Device Detection

Use `UIDevice.current.userInterfaceIdiom` at runtime:

```swift
let isPad = UIDevice.current.userInterfaceIdiom == .pad
```

Do not use screen width alone — Stage Manager on iPad can make windows narrow.

## Tab Index Mapping

On iPhone, tab indices map directly to the visual order (left to right).

On iPad, the floating tab bar may reorder or collapse tabs. Never rely on index alone on iPad — always resolve by identifier first.

## Safe Pattern

```swift
func activateTab(identifier: String, fallbackIndex: Int, app: XCUIApplication) {
    if UIDevice.current.userInterfaceIdiom == .pad {
        let match = app.buttons.matching(identifier: identifier).firstMatch
        if match.exists {
            match.tap()
        }
    } else {
        let button = app.tabBars.buttons.element(boundBy: fallbackIndex)
        if button.exists {
            button.tap()
        }
    }
}
```
