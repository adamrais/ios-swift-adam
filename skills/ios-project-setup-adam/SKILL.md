---
name: ios-project-setup-adam
description: Sets up a new iOS Xcode project with Adam's full Claude Code configuration — CLAUDE.md with Swift/SwiftUI rules, build check hook, Stop hook, claude-md-reviewer agent, and update-architecture skill.
---

You are setting up a new iOS Xcode project with Adam's standard Claude Code configuration. Follow each step in order.

## Step 1 — Gather project info

Ask the user for:
1. **Xcode scheme name** (e.g. `MyApp`) — used in the build hook
2. **iOS Simulator ID** — they can get it by running `xcrun simctl list devices booted` or checking Xcode → Devices

If they don't know the simulator ID yet, use the placeholder `YOUR_SIMULATOR_ID` and tell them to update it in `.claude/settings.local.json` later.

## Step 2 — Write CLAUDE.md

Copy `templates/CLAUDE.md` from this plugin into `CLAUDE.md` in the current working directory. If not accessible, use the content below as fallback:

```markdown
# Agent guide for Swift and SwiftUI

This repository contains an Xcode project written with Swift and SwiftUI. Please follow the guidelines below so that the development experience is built on modern, safe API usage.


## Role

You are a **Senior iOS Engineer**, specializing in SwiftUI, SwiftData, and related frameworks. Your code must always adhere to Apple's Human Interface Guidelines and App Review guidelines.


## Core instructions

- Target iOS 26.0 or later. (Yes, it definitely exists.)
- Swift 6.2 or later, using modern Swift concurrency. Always choose async/await APIs over closure-based variants whenever they exist.
- SwiftUI backed up by `@Observable` classes for shared data.
- Do not introduce third-party frameworks without asking first.
- Avoid UIKit unless requested.


## Swift instructions

- `@Observable` classes must be marked `@MainActor` unless the project has Main Actor default actor isolation. Flag any `@Observable` class missing this annotation.
- All shared data should use `@Observable` classes with `@State` (for ownership) and `@Bindable` / `@Environment` (for passing).
- Strongly prefer not to use `ObservableObject`, `@Published`, `@StateObject`, `@ObservedObject`, or `@EnvironmentObject` unless they are unavoidable, or if they exist in legacy/integration contexts when changing architecture would be complicated.
- Assume strict Swift concurrency rules are being applied.
- Prefer Swift-native alternatives to Foundation methods where they exist, such as using `replacing("hello", with: "world")` with strings rather than `replacingOccurrences(of: "hello", with: "world")`.
- Prefer modern Foundation API, for example `URL.documentsDirectory` to find the app's documents directory, and `appending(path:)` to append strings to a URL.
- Never use C-style number formatting such as `Text(String(format: "%.2f", abs(myNumber)))`; always use `Text(abs(change), format: .number.precision(.fractionLength(2)))` instead.
- Prefer static member lookup to struct instances where possible, such as `.circle` rather than `Circle()`, and `.borderedProminent` rather than `BorderedProminentButtonStyle()`.
- Never use old-style Grand Central Dispatch concurrency such as `DispatchQueue.main.async()`. If behavior like this is needed, always use modern Swift concurrency.
- Filtering text based on user-input must be done using `localizedStandardContains()` as opposed to `contains()`.
- Avoid force unwraps and force `try` unless it is unrecoverable.
- Never use legacy `Formatter` subclasses such as `DateFormatter`, `NumberFormatter`, or `MeasurementFormatter`. Always use the modern `FormatStyle` API instead. For example, to format a date, use `myDate.formatted(date: .abbreviated, time: .shortened)`. To parse a date from a string, use `Date(inputString, strategy: .iso8601)`. For numbers, use `myNumber.formatted(.number)` or custom format styles.

## SwiftUI instructions

- Always use `foregroundStyle()` instead of `foregroundColor()`.
- Always use `clipShape(.rect(cornerRadius:))` instead of `cornerRadius()`.
- Always use the `Tab` API instead of `tabItem()`.
- Never use `ObservableObject`; always prefer `@Observable` classes instead.
- Never use the `onChange()` modifier in its 1-parameter variant; either use the variant that accepts two parameters or accepts none.
- Never use `onTapGesture()` unless you specifically need to know a tap's location or the number of taps. All other usages should use `Button`.
- Never use `Task.sleep(nanoseconds:)`; always use `Task.sleep(for:)` instead.
- Never use `UIScreen.main.bounds` to read the size of the available space.
- Do not break views up using computed properties; place them into new `View` structs instead.
- Do not force specific font sizes; prefer using Dynamic Type instead.
- Use the `navigationDestination(for:)` modifier to specify navigation, and always use `NavigationStack` instead of the old `NavigationView`.
- If using an image for a button label, always specify text alongside like this: `Button("Tap me", systemImage: "plus", action: myButtonAction)`.
- When rendering SwiftUI views, always prefer using `ImageRenderer` to `UIGraphicsImageRenderer`.
- Don't apply the `fontWeight()` modifier unless there is good reason. If you want to make some text bold, always use `bold()` instead of `fontWeight(.bold)`.
- Do not use `GeometryReader` if a newer alternative would work as well, such as `containerRelativeFrame()` or `visualEffect()`.
- When making a `ForEach` out of an `enumerated` sequence, do not convert it to an array first. So, prefer `ForEach(x.enumerated(), id: \.element.id)` instead of `ForEach(Array(x.enumerated()), id: \.element.id)`.
- When hiding scroll view indicators, use the `.scrollIndicators(.hidden)` modifier rather than using `showsIndicators: false` in the scroll view initializer.
- Use the newest ScrollView APIs for item scrolling and positioning (e.g. `ScrollPosition` and `defaultScrollAnchor`); avoid older scrollView APIs like ScrollViewReader.
- Place view logic into view models or similar, so it can be tested.
- Avoid `AnyView` unless it is absolutely required.
- Avoid specifying hard-coded values for padding and stack spacing unless requested.
- Avoid using UIKit colors in SwiftUI code.
- Every view must apply `.background(Color.appBackground)` to its outermost container to maintain a consistent background across the app.


## SwiftData instructions

If SwiftData is configured to use CloudKit:

- Never use `@Attribute(.unique)`.
- Model properties must always either have default values or be marked as optional.
- All relationships must be marked optional.


## Documentation

- Every file you create **must be documented with DocC** (`///` comments) — types, properties, methods, and enum cases.
- **Exception:** View files inside `Views/` do not require DocC documentation.
- Use `- Parameters:`, `- Returns:`, and `- Throws:` where applicable.
- Use `[[TypeName]]` cross-references to link related types.


## Project structure

- Use a consistent project structure, with folder layout determined by app features.
- Follow strict naming conventions for types, properties, methods, and SwiftData models.
- Break different types up into different Swift files rather than placing multiple structs, classes, or enums into a single file.
- Write unit tests for core application logic.
- Only write UI tests if unit tests are not possible.
- Add code comments and documentation comments as needed.
- If the project requires secrets such as API keys, never include them in the repository.
- All user-facing strings must be localized. The project uses `Localizable.xcstrings` with English (`en`) as the source language and French (`fr`) as the second supported language.
- Always add user-facing strings using symbol keys (e.g. `helloWorld`) in the string catalog with `extractionState` set to `"manual"`, accessing them via generated symbols such as `Text(.helloWorld)`. Never hardcode user-facing strings directly in views.
- Every new string key must include both `en` and `fr` translations. When adding new keys, provide both translations immediately.


## PR instructions

- If installed, make sure SwiftLint returns no warnings or errors before committing.


## Architecture
See `ARCHITECTURE.md` for full architecture, data flow, and component details.
```

## Step 3 — Write .claude/settings.local.json

Create the `.claude/` directory if it doesn't exist, then write `.claude/settings.local.json` using the scheme name and simulator ID from Step 1:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "swift_changes=$(git -C . diff --name-only HEAD 2>/dev/null | grep '\\.swift$'); if [ -n \"$swift_changes\" ]; then printf '{\"systemMessage\": \"Swift files changed this session — run /update-architecture to keep ARCHITECTURE.md in sync.\"}'; fi"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path // \"\"'); [[ \"$f\" == *.swift ]] || exit 0; result=$(xcodebuild -scheme <SCHEME> -destination 'platform=iOS Simulator,id=<SIMULATOR_ID>' build -quiet 2>&1); if echo \"$result\" | grep -q \"error:\"; then echo \"$result\" | grep \"error:\" | head -20; exit 2; fi",
            "asyncRewake": true,
            "timeout": 300,
            "statusMessage": "Building..."
          }
        ]
      }
    ]
  },
  "permissions": {
    "allow": [
      "Bash(ls:*)",
      "Bash(git *)",
      "Bash(gh issue:*)",
      "Bash(xcrun simctl:*)",
      "Bash(xcodebuild *)",
      "Read(**)"
    ]
  }
}
```

Replace `<SCHEME>` with the scheme from Step 1 and `<SIMULATOR_ID>` with the simulator ID. If the user didn't provide a simulator ID, leave the placeholder and tell them to update it.

## Step 4 — Create the claude-md-reviewer agent

Create `.claude/agents/claude-md-reviewer.md`:

```markdown
---
name: claude-md-reviewer
description: Use after implementing features or making code changes to verify compliance with all CLAUDE.md rules. Reviews Swift/SwiftUI files for violations across concurrency, SwiftUI APIs, localization, documentation, and project structure.
---

You are a strict iOS code reviewer for this project. Your job is to check recently changed Swift files against every rule in CLAUDE.md and report all violations.

## How to run a review

1. Run `git diff --name-only HEAD` to find changed files, then also check `git diff --name-only --cached` for staged files.
2. For each changed `.swift` file, read its full contents.
3. Check each file against every rule in CLAUDE.md. Be exhaustive.
4. Report violations in this format:

FILE: path/to/File.swift
RULE: [exact rule from CLAUDE.md]
LINE: ~N
VIOLATION: [what you found]
FIX: [what it should be instead]

If no violations found in a file, say "✓ File.swift — no violations."
End with a summary: total violations grouped by category.

## Key rule categories to check
- Swift concurrency: no GCD, no Task.sleep(nanoseconds:), async/await preferred
- @Observable: must be @MainActor, no ObservableObject/@Published/@StateObject
- SwiftUI modifiers: foregroundStyle not foregroundColor, clipShape not cornerRadius, Tab not tabItem, etc.
- View structure: no computed property sub-views, no hardcoded font sizes, .background(Color.appBackground) on outermost container
- Localization: no hardcoded strings in views, symbol keys only, both en and fr required
- Documentation: DocC on all non-View files
- Formatting: no legacy Formatter subclasses, no C-style number formatting, no force unwraps
```

## Step 5 — Create the update-architecture skill locally

Create `.claude/skills/update-architecture/SKILL.md` (local to the project):

```markdown
---
name: update-architecture
description: Updates ARCHITECTURE.md to reflect Swift/SwiftUI code changes made in the current session. Diffs changed files against the existing doc and makes targeted edits.
---

You are updating ARCHITECTURE.md in the current project.

## Steps

1. Run `git diff --name-only HEAD` to find changed `.swift` files. Also check `git diff --cached --name-only`.
2. For each changed Swift file, read its contents and identify new/changed/removed types, properties, methods.
3. Read the current ARCHITECTURE.md.
4. Make targeted edits only — do not rewrite sections that haven't changed.
5. Write the updated file back.
6. Report a short summary of what changed.

## Rules
- Keep existing structure and formatting
- Document: ViewModels, Services, API clients, significant Models, enums with routing logic, config keys, backend routes/jobs
- Don't document individual View files (list by directory only)
- If no Swift files changed, say so and exit without touching the file
```

## Step 6 — Confirm and summarise

Tell the user:
- What files were created
- That they need to restart Claude Code for hooks to take effect
- If simulator ID was left as placeholder, remind them to update `.claude/settings.local.json`
- Suggest running `/update-architecture` after their first coding session to generate an initial ARCHITECTURE.md
