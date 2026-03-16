# AGENTS.md

## Cursor Cloud specific instructions

### Codebase Overview

This repository contains **three independent iOS Objective-C Xcode projects** — small learning/demo apps with no external dependencies:

| Project | Directory | Description |
|---|---|---|
| App_git | `App_git/` | UITableView app with custom cells (MyCell, NewCell, TableViewCell) |
| Animation | `Animation/` | CALayer animation/transformation demos (AnimationViewController, RotationViewController) |
| Test_git_app | `Test_git_app/` | Bare Xcode template app (empty ViewController) |

### Critical Limitation: iOS-only codebase on Linux

These projects **cannot be built, run, or fully tested on this Linux cloud VM**. They require:
- **macOS** with **Xcode** (iOS SDK, UIKit framework)
- **iOS Simulator** or physical device for runtime testing
- **XCTest** framework for unit/UI tests (bundled with Xcode)

All `.m` source files import `UIKit/UIKit.h` or `XCTest/XCTest.h`, which are Apple-proprietary frameworks unavailable on Linux.

### What works on the Linux cloud VM

- **GNUstep + clang**: Installed for Objective-C Foundation-level compilation. Load the environment with `. /usr/share/GNUstep/Makefiles/GNUstep.sh`.
- **Clang compile flags**: `clang -I/usr/lib/gcc/x86_64-linux-gnu/13/include -L/usr/lib/gcc/x86_64-linux-gnu/13 $(gnustep-config --objc-flags) $(gnustep-config --objc-libs) -lgnustep-base -lobjc`
- **File validation**: Source files can be enumerated and checked for existence/size using Foundation (GNUstep) on Linux.
- **Syntax checking**: `clang -fsyntax-only` works for Foundation-only code but all project source files fail because they depend on UIKit/XCTest headers.

### No dependency management

There are no package managers (CocoaPods, Carthage, SPM), no `Podfile`, no `Cartfile`, no `Package.swift`, no build scripts, and no CI configuration. The projects use only Xcode `.xcodeproj` build files.

### No lint/test/build commands available on Linux

- **Lint**: No linter configured. `clang -fsyntax-only` is the best option but requires iOS SDK headers.
- **Tests**: All test targets use XCTest (Xcode-only). Test files are boilerplate stubs.
- **Build**: Requires `xcodebuild` on macOS. Not possible on Linux.
