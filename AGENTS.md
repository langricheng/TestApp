# AGENTS.md

## Cursor Cloud specific instructions

### Codebase overview

This repository contains **three independent iOS demo/learning projects** written in **Objective-C** (circa 2015-2016). There are no shared dependencies, no package managers (no CocoaPods/Carthage/SPM), and no backend services.

| Project | Directory | Xcode Project | Description |
|---|---|---|---|
| Test_git_app | `Test_git_app/` | `Test_git_app.xcodeproj` | Bare-bones single-view iOS app scaffold |
| App_git | `App_git/` | `App_git.xcodeproj` | Custom UITableViewCell demos (MyCell, NewCell, TableViewCell) |
| Animation | `Animation/` | `View_Day07_CALayer.xcodeproj` | CALayer, CABasicAnimation, CAKeyframeAnimation, 3D rotation demos |

### Critical platform constraint

**These iOS projects cannot be built or run on the Linux Cloud VM.** They require:
- macOS with Xcode (7.2+)
- iOS SDK (deployment targets: iOS 7.0 - 9.2)
- iOS Simulator or physical device

There are no web servers, APIs, databases, Docker containers, or other services to run.

### What works on Linux

- **Objective-C toolchain**: `clang` (v18) + GNUstep Foundation is installed. You can compile and run Objective-C code that uses `Foundation` (but not UIKit/QuartzCore).
- **Compile command** (for Foundation-only ObjC):
  ```
  clang -o output file.m $(gnustep-config --objc-flags) -I/usr/lib/gcc/x86_64-linux-gnu/13/include -L/usr/lib/gcc/x86_64-linux-gnu/13 $(gnustep-config --objc-libs) -lgnustep-base -lobjc
  ```
- **Static analysis with clang**: `clang --analyze` can be attempted but will fail on files importing UIKit due to missing headers.

### What does NOT work on Linux

- `xcodebuild` — not available (macOS only)
- UIKit/QuartzCore syntax checking — no iOS SDK headers
- Running any of the three iOS apps — requires iOS Simulator
- XCTest unit/UI tests — require Xcode test runner

### Lint / Test / Build / Run

No lint tools, test frameworks, or build scripts are configured in this repo. All build and test operations require Xcode on macOS.
