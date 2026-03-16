# AGENTS.md

## Repository overview

This repository (`TestApp`) contains three small native iOS (Objective-C) Xcode demo/learning projects:

| Project | Directory | Description |
|---|---|---|
| `App_git` | `App_git/` | Minimal iOS app with custom `UITableViewCell` subclasses (`TableViewCell`, `NewCell`, `MyCell`) |
| `Animation` | `Animation/` | Core Animation demo (`CALayer`, `CABasicAnimation`, `CAKeyframeAnimation`, `CAAnimationGroup`) |
| `Test_git_app` | `Test_git_app/` | Minimal iOS app scaffold (empty `ViewController`) |

- **Language**: Objective-C
- **Platform**: iOS (UIKit)
- **Build system**: Xcode (`.xcodeproj`)
- **Dependencies**: None (no CocoaPods, Carthage, or SPM)
- **Tests**: XCTest (Xcode-only)

## Cursor Cloud specific instructions

### Critical limitation: macOS + Xcode required

These are native iOS apps that **cannot be built, run, or tested on Linux**. All three projects depend on `UIKit/UIKit.h` (iOS SDK) and `XCTest/XCTest.h`, which are only available in the Xcode toolchain on macOS.

- **Build**: Requires `xcodebuild` on macOS with an iOS SDK installed.
- **Run**: Requires iOS Simulator (ships with Xcode) or a physical iOS device.
- **Test**: XCTest-based unit and UI tests require Xcode's test runner.

### What works on Linux (Cloud Agent)

- **GNUstep** is installed (`gnustep-devel`) providing basic Objective-C Foundation headers and the `clang` compiler with `-fobjc` support.
- You can validate Objective-C **syntax** for Foundation-only code, but any file importing `UIKit` or `XCTest` will fail to compile.
- Xcode project files (`project.pbxproj`) can be read and validated structurally (they are plain text plist files).

### Development workflow notes

- No package manager dependencies to install — the projects have zero third-party libraries.
- No linter, formatter, or CI pipeline is configured in this repository.
- The `.gitignore` is Xcode-standard (ignores `build/`, `DerivedData/`, `xcuserdata/`, etc.).
- `MySecondProduct/` is an empty directory with no content.
