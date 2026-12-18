# Lumina

A simple SwiftUI LLM chat app that talks to OpenAI-compatible endpoints. Mostly an example project for learning the APIs.

- Build: `xcodebuild -project Lumina.xcodeproj -scheme Lumina -configuration Debug build`
- Test: `xcodebuild -project Lumina.xcodeproj -scheme Lumina -configuration Debug test` (add `-only-testing LuminaTests/LuminaTests/testName` for one test).
- Tests use Swift Testing, not XCTest.
- API keys live in the Keychain (`Lumina/Data/KeychainService.swift`); `env.swift` is gitignored and must never be committed.
