# CLAUDE.md - MiniSim

This file provides guidance for Claude Code when working with the MiniSim codebase.

## Project Overview

MiniSim is a lightweight, native macOS menu bar utility for launching iOS simulators and Android emulators. It is written in Swift and AppKit, runs as a menu bar accessory app (no dock icon), and supports both virtual and physical devices.

## Build Commands

```bash
# Debug build
xcodebuild -scheme MiniSim -configuration Debug build

# Release build
xcodebuild -scheme MiniSim -configuration Release build

# Clean build
xcodebuild -scheme MiniSim clean build

# CI-style build (skips plugin/macro validation)
xcodebuild -scheme MiniSim -destination 'platform=macOS' \
  -skipPackagePluginValidation -skipMacroValidation build
```

Requires **Xcode 16**. The project uses an Xcode project file (`MiniSim.xcodeproj`), not a standalone `Package.swift`.

## Testing

```bash
# Run all tests
xcodebuild test -scheme MiniSim -destination 'platform=macOS'

# Run a single test class
xcodebuild test -scheme MiniSim -destination 'platform=macOS' \
  -only-testing:MiniSimTests/DeviceParserTests

# Run a single test method
xcodebuild test -scheme MiniSim -destination 'platform=macOS' \
  -only-testing:MiniSimTests/DeviceParserTests/testIOSSimulatorParser
```

Test files are in `MiniSimTests/` and mirror the source structure. Tests use `@testable import MiniSim` with XCTest. Dependencies are mocked via protocols and stub classes (see `MiniSimTests/Mocks/ShellStub.swift`).

## Linting

SwiftLint is integrated as an SPM build plugin. Configuration is in `.swiftlint.yml`.

```bash
swiftlint          # Check for lint issues
swiftlint --fix    # Auto-fix issues
```

CI runs SwiftLint on Ubuntu via the `norio-nomura/action-swiftlint@3.2.1` GitHub Action.

### Key SwiftLint Rules

**Enforced (opt-in enabled):**
- `sorted_imports` - imports must be alphabetically ordered
- `implicit_return` - omit `return` in single-expression closures
- `trailing_closure` - use trailing closure syntax
- `shorthand_optional_binding` - use `if let x` instead of `if let x = x`
- `vertical_whitespace_closing_braces` / `vertical_whitespace_opening_braces` - no blank lines adjacent to braces
- `weak_delegate` - delegates must be weak
- `direct_return` - return values directly when possible
- `modifier_order` - consistent modifier ordering

**Disabled:**
- `nesting` - nested types are intentionally used (MVVM ViewModels)

**Identifier exceptions:** `id` and `ID` are allowed as identifier names.

## Project Structure

```
MiniSim/
├── main.swift                  # App entry point (NSApplication accessory)
├── AppDelegate.swift           # App lifecycle, keyboard shortcut (Opt+Shift+E)
├── MiniSim.swift               # StatusBarController - main menu bar logic
├── Menu.swift                  # NSMenu construction
├── Onboarding.swift            # First-run onboarding flow
├── AccessibilityElement.swift  # Accessibility API for focusing windows
├── Model/                      # Data models
│   ├── Device.swift            #   Core device model (Hashable, Codable)
│   ├── Platform.swift          #   Enum: .ios, .android
│   ├── DeviceType.swift        #   Enum: .physical, .virtual
│   ├── Command.swift           #   Custom command model
│   └── ...
├── Service/                    # Business logic layer
│   ├── DeviceService.swift     #   Device operations coordinator
│   ├── DeviceDiscoveryService.swift  # Protocol for device discovery
│   ├── IOSDeviceDiscovery.swift      # iOS simulator/device discovery
│   ├── AndroidDeviceDiscovery.swift  # Android emulator/device discovery
│   ├── DeviceParser.swift      #   Parses device list output (JSON/text)
│   ├── Shell.swift             #   Shell command execution (ShellProtocol)
│   ├── ADB.swift               #   Android Debug Bridge integration
│   ├── ActionFactory.swift     #   Factory for platform-specific actions
│   ├── ActionExecutor.swift    #   Executes device actions
│   ├── CustomCommandService.swift    # User-defined command management
│   ├── CustomErrors/           #   Error types (DeviceError, etc.)
│   └── Terminal/               #   Terminal app integration
├── Views/                      # SwiftUI views (MVVM)
│   ├── Preferences.swift       #   Settings window
│   ├── Devices.swift           #   Device list management
│   ├── About.swift             #   About screen
│   ├── CustomCommands/         #   Custom commands CRUD UI
│   ├── ParametersTable/        #   Launch parameter configuration
│   └── Onboarding/             #   Multi-step onboarding views
├── MenuItems/                  # NSMenu item implementations
├── Components/                 # Reusable UI components
├── Extensions/                 # Swift extensions (one per file)
│   ├── String+match.swift
│   ├── Collection+get.swift
│   ├── NSMenuItem+ConvenienceInit.swift
│   ├── Thread+Asserts.swift
│   └── ...
└── AppleScript Commands/       # AppleScript integration
```

## Architecture Patterns

### MVVM for SwiftUI Views

ViewModels are nested inside the view type's extension:

```swift
extension CustomCommands {
  class ViewModel: ObservableObject {
    @Published var commands: [Command] = []
    @Published var showForm = false
  }
}
```

### Protocol-Based Dependency Injection

Services use protocols for testability. Protocol names end with `Protocol`:

```swift
protocol ShellProtocol {
  static func run(_ command: String, arguments: [String]) throws -> String
}

protocol ADBProtocol {
  static var shell: ShellProtocol.Type { get set }
  static func getAdbPath() throws -> String
}
```

### Factory Pattern

Platform-specific behavior uses factories:

```swift
class AndroidActionFactory: ActionFactory {
  static func createAction(for tag: SubMenuItems.Tags, device: Device, itemName: String) -> any Action {
    switch tag {
    case .copyName: return CopyNameAction(device: device)
    // ...
    }
  }
}
```

### Error Handling

Custom errors are enums conforming to `Error` and `LocalizedError`, grouped in `Service/CustomErrors/`:

```swift
enum DeviceError: Error, Equatable {
  case deviceNotFound
  case xcodeError
  case unexpected(code: Int)
}

extension DeviceError: LocalizedError {
  public var errorDescription: String? { ... }
}
```

## Code Style Conventions

### Naming
- **Types:** `PascalCase` (`DeviceService`, `ActionFactory`)
- **Variables/Functions:** `camelCase`
- **Enums:** `PascalCase` type, `camelCase` cases
- **Protocols:** Suffix with `Protocol` for DI interfaces (`ShellProtocol`, `ADBProtocol`)
- **Extensions:** File named `TypeName+Feature.swift`, one purpose per file

### Imports
- Sort alphabetically (enforced by SwiftLint)
- Group Foundation/AppKit first, then third-party

```swift
import AppKit
import Foundation
import ShellOut
```

### Types
- `struct` for data models, `class` for stateful services
- `final class` when inheritance is not needed
- Nested types are allowed (SwiftLint `nesting` rule disabled)

### Threading
- Use `Thread.assertBackgroundThread()` for background-only operations
- Main thread assertions via `Thread+Asserts.swift`

### Documentation
- JSDoc-style comments for public APIs
- Focus on "why" not "what" for complex logic

## Dependencies (SPM)

| Package | Purpose |
|---------|---------|
| KeyboardShortcuts | Global keyboard shortcut support |
| LaunchAtLogin | Login item management |
| Sparkle | Auto-update framework |
| ShellOut | Shell command execution |
| CodeEditor | Code editor component in preferences |
| SymbolPicker | SF Symbol picker UI |
| Settings | macOS preferences window |
| AcknowList | Acknowledgements/licenses view |
| SwiftLint | Linting (build plugin) |

## CI/CD

GitHub Actions workflow (`.github/workflows/ci.yml`) runs on pushes and PRs to `main`:

1. **lint** (Ubuntu) - SwiftLint check
2. **build** (macOS, Xcode 16) - Compiles with `build-for-testing`, caches DerivedData
3. **test** (macOS, Xcode 16) - Runs `test-without-building`, depends on build step

## Testing Conventions

- Test classes use `XCTestCase`
- Mocking: Override static methods in nested test classes or use `ShellStub`
- Inject mocks via protocol-typed static properties (e.g., `ADB.shell = shellStub`)
- Test file naming: `<SourceFileName>Tests.swift`
- Test class naming: `<SourceClass>Tests`

```swift
class ADBTests: XCTestCase {
  var shellStub: ShellStub!

  override func setUp() {
    shellStub = ShellStub()
    ADB.shell = shellStub
  }
}
```

## PR Guidelines

Pull requests follow the template in `.github/PULL_REQUEST_TEMPLATE.md` with three sections:
- **Summary** - motivation and what problem is solved
- **Changelog** - meaningful description of changes
- **Test Plan** - evidence the code works (screenshots/videos)
