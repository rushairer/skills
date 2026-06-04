---
name: ios-xcui-screenshot-tests
description: Write correct XCUIAutomation screenshot tests with accessibility identifiers, iPad/iPhone layout adaptation, launch-argument bypass, and failure-safe assertions. Use when an iOS project needs UI tests that capture App Store screenshots across all device classes and locales.
metadata:
  short-description: Write correct iOS UI screenshot tests
---

# iOS XCUI Screenshot Tests

## Overview

Use this skill when an iOS app needs XCUIAutomation-based screenshot capture tests that work reliably on both iPhone and iPad, across all supported locales.

This skill covers the exact failure modes that break screenshot pipelines: hardcoded localized strings, iPad TabView layout differences, onboarding flow interference, and silent test failures.

## Workflow

### 1. Add accessibility identifiers to every testable UI element

Before writing any test, ensure the source views expose stable identifiers:

```swift
// SwiftUI
Button("Add Item") { }
    .accessibilityIdentifier("addItem")

// Tab
Tab("Items", systemImage: "tray") { }
    .accessibilityIdentifier("tab-items")
```

Rules:

- never use localized display text as the lookup key
- identifiers must be stable across locale changes
- prefix convention: `tab-` for tabs, `btn-` for buttons, `field-` for text fields

### 2. Handle iPad vs iPhone TabView layout differences

SwiftUI `TabView` renders differently by device class:

- **iPhone**: bottom tab bar — `app.tabBars.buttons.element(boundBy: index)` works
- **iPad**: top horizontal text bar — `app.tabBars` does NOT match the element tree

**Critical**: iPadOS `_UIFloatingTabBarItemCell` creates duplicate elements for the same accessibility identifier. Calling `app.buttons["id"]` on iPad throws `Multiple matching elements found`.

Always use a device-adaptive helper:

```swift
func tapTab(identifier: String, index: Int, app: XCUIApplication) {
    if UIDevice.current.userInterfaceIdiom == .pad {
        app.buttons.matching(identifier: identifier).firstMatch.tap()
    } else {
        app.tabBars.buttons.element(boundBy: index).tap()
    }
}
```

Never use `app.buttons["identifier"]` directly on iPad — always `matching(identifier:).firstMatch`.

### 3. Use launch arguments to bypass non-screenshot UI

If the app has onboarding, login, or setup flows:

```swift
// In app entry point
if CommandLine.arguments.contains("--screenshot-mode") {
    // skip onboarding, show main content directly
}
```

In the test:

```swift
let app = XCUIApplication()
app.launchArguments.append("--screenshot-mode")
app.launch()
```

Never try to dismiss onboarding by matching button labels — it breaks per locale.

### 4. Set `continueAfterFailure = false`

```swift
override func setUpWithError() throws {
    continueAfterFailure = false
}
```

For screenshot tests, a failed assertion means the screenshot is wrong. Letting the test continue produces misleading captures.

### 5. Navigate to the correct screen before capturing

Use the accessibility identifiers from step 1 to navigate:

```swift
func navigateToScreen(app: XCUIApplication) {
    tapTab(identifier: "tab-items", index: 1, app: app)
    app.buttons["addItem"].tap()
    // wait for content to load
    XCTAssertTrue(app.staticTexts["itemTitle"].waitForExistence(timeout: 5))
}
```

Always wait for content before taking a screenshot — `waitForExistence(timeout:)` prevents blank captures.

### 6. Take the screenshot

```swift
let screenshot = XCUIScreen.main.screenshot()
let attachment = XCTAttachment(screenshot: screenshot)
attachment.name = "ItemsScreen"
attachment.lifetime = .keepAlways
add(attachment)
```

### 7. Organize tests one screen per test function

```
testScreenshot_01_HomeScreen()
testScreenshot_02_ItemsList()
testScreenshot_03_ItemDetail()
```

Numbered prefixes control screenshot ordering in Fastlane deliver. One screen per test isolates failures.

## Reusable Helpers

Device-adaptive tab tap:

```swift
func tapTab(identifier: String, index: Int, app: XCUIApplication) {
    if UIDevice.current.userInterfaceIdiom == .pad {
        app.buttons.matching(identifier: identifier).firstMatch.tap()
    } else {
        app.tabBars.buttons.element(boundBy: index).tap()
    }
}
```

Wait and capture:

```swift
func waitAndCapture(element: XCUIElement, name: String) {
    XCTAssertTrue(element.waitForExistence(timeout: 5), "\(name) did not appear")
    let screenshot = XCUIScreen.main.screenshot()
    let attachment = XCTAttachment(screenshot: screenshot)
    attachment.name = name
    attachment.lifetime = .keepAlways
    add(attachment)
}
```

## Read These References When Needed

- For iPad TabView element tree details: `references/ipad-tabview-element-tree.md`
