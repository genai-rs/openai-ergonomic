# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.29.1](https://github.com/genai-rs/openai-ergonomic/compare/v0.29.0...v0.29.1) - 2026-12-21

### Other

- *(deps)* Update pre-1.0 Rust updates
- *(deps)* Update Rust crate serde_json to ^1.0.157

## [0.29.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.28.0...v0.29.0) - 2026-12-20

### Fixed

- [**breaking**] adapt to openai-client-base 0.39

### Other

- *(deps)* Update Rust crate openai-client-base to ^0.39.0
- *(deps)* bump serde_json to 1.0.157 (RUSTSEC-2026-0649/0650/0659), replace yanked crates
- *(deps)* Update Rust crate sha2 to ^0.11.2
- *(deps)* Update pre-1.0 Rust updates
- *(deps)* Update rust patch updates
- release version 0.28.0

## [0.28.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.27.0...v0.28.0) - 2026-11-20

### Added

- [**breaking**] remove the Assistants API

### Fixed

- *(examples)* send the vision_chat images as base64 data URLs
- list every property in required in strict structured-output schemas

## [0.27.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.26.1...v0.27.0) - 2026-11-20

### Added

- [**breaking**] openai-client-base 0.37.0, the client split into smaller crates

## [0.26.1](https://github.com/genai-rs/openai-ergonomic/compare/v0.26.0...v0.26.1) - 2026-11-19

### Fixed

- default model gpt-5.4-mini instead of the retired gpt-4

## [0.26.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.25.1...v0.26.0) - 2026-11-19

### Added

- [**breaking**] openai-client-base 0.36.1, where moderations answer with a union

## [0.25.1](https://github.com/genai-rs/openai-ergonomic/compare/v0.25.0...v0.25.1) - 2026-11-19

### Added

- *(otel)* emit gen_ai.provider.name, drop opentelemetry-semantic-conventions

### Other

- the GenAI semantic conventions change ships in 0.25.1
- *(deps)* hmac 0.13, sha2 0.11, gloo-timers 0.4

## [0.25.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.24.2...v0.25.0) - 2026-11-18

### Added

- [**breaking**] openai-client-base 0.35, where Unix timestamps are jiff::Timestamps

## [0.24.2](https://github.com/genai-rs/openai-ergonomic/compare/v0.24.1...v0.24.2) - 2026-11-18

### Other

- openai-mock-server from crates.io in Cargo.lock
- run the Responses, file download and streaming tests against openai-mock-server
- release with the shared release-plz workflow

## [0.24.1](https://github.com/genai-rs/openai-ergonomic/compare/v0.24.0...v0.24.1) - 2026-11-14

### Added

- json_call and json_event_call, with the interceptors and the response headers

## [0.24.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.23.0...v0.24.0) - 2026-11-14

### Added

- agent loop on both APIs (Round 5, slice 3)

### Fixed

- *(agent_loop)* leave failures before the body to the client's HTTP retries

### Other

- compare empty collections with assert_eq (clippy assert_is_empty)

## [0.23.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.22.0...v0.23.0) - 2026-11-14

### Added

- tool framework on both APIs (Round 5, slice 2)

## [0.22.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.21.0...v0.22.0) - 2026-11-14

### Added

- [**breaking**] Responses API client, chat builder rename, non_exhaustive Error

### Fixed

- *(tests)* make the smoke tests a real test target
- *(vector_stores)* send the search filters

### Other

- drop the AI-attribution ban
- audit every markdown page against 0.21

## [0.21.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.20.0...v0.21.0) - 2026-11-14

### Added

- interceptor state need not be Send or Sync on WebAssembly
- [**breaking**] openai-client-base 0.33 and timvw-rust-runtime 0.4

### Other

- short README landing page, guides under docs/

## [0.20.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.19.0...v0.20.0) - 2026-11-13

### Added

- build for WebAssembly (wasm32-unknown-unknown)
- [**breaking**] openai-client-base 0.32 on runtime 0.3: Upload file parameters, no bridge
- large uploads through the Uploads API, and media saved by stream
- verify OpenAI webhook signatures and decode their events (feature webhook)
- [**breaking**] provider presets and pluggable AuthProvider on timvw-rust-runtime 0.3
- [**breaking**] openai-client-base 0.31 / runtime 0.2: SecretString key, insufficient_quota not retried, 0.20.0

### Fixed

- examples set the API key as a SecretString

### Other

- depend on the openai-client-base API groups the client calls, not "full"
- README sections for providers, authentication, webhooks and large files; 0.20 upgrade notes
- [**breaking**] replace async-trait with native async traits

## [0.19.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.18.0...v0.19.0) - 2026-11-13

### Added

- [**breaking**] send through timvw-rust-runtime (tower), add bring-your-own-types calls

### Other

- bump to 0.19.0 for the breaking HTTP stack change, allow clippy::empty_enums in a test

## [0.18.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.17.0...v0.18.0) - 2026-11-12

### Added

- [**breaking**] upgrade to openai-client-base 0.29

## [0.17.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.16.0...v0.17.0) - 2026-11-10

### Added

- [**breaking**] upgrade to openai-client-base 0.28

### Other

- lock openai-client-base 0.28.0

## [0.16.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.15.0...v0.16.0) - 2026-11-10

### Added

- [**breaking**] upgrade to openai-client-base 0.27.0

### Other

- describe the openai-client-base 0.27 error changes in the README
- lock openai-client-base 0.27.0

## [0.15.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.14.1...v0.15.0) - 2026-11-07

### Added

- [**breaking**] upgrade to openai-client-base 0.26.0

## [0.14.1](https://github.com/genai-rs/openai-ergonomic/compare/v0.14.0...v0.14.1) - 2026-11-07

### Added

- send organization and project headers on every request and stream chat through the generated method

## [0.14.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.13.0...v0.14.0) - 2026-11-06

### Added

- [**breaking**] re-exported openai-client-base types come from 0.24
- parse chat streams with openai-client-base's sse::Events

### Other

- lock openai-client-base 0.24.0

## [0.13.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.12.0...v0.13.0) - 2026-11-06

### Added

- [**breaking**] upgrade to openai-client-base 0.23.0

## [0.12.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.11.0...v0.12.0) - 2026-11-05

### Added

- [**breaking**] upgrade to openai-client-base 0.22.0, a new API value decodes

### Fixed

- build image requests with the generated builder

### Other

- point README at the current 0.12 / client 0.22 release line

## [0.11.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.10.0...v0.11.0) - 2026-11-05

### Added

- [**breaking**] upgrade to openai-client-base 0.21.0, integers are i64

## [0.10.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.9.0...v0.10.0) - 2026-11-04

### Added

- [**breaking**] upgrade to openai-client-base 0.20.0

### Fixed

- [**breaking**] keep the requested reasoning effort

## [0.9.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.8.0...v0.9.0) - 2026-11-04

### Added

- [**breaking**] upgrade to openai-client-base 0.19.0

## [0.8.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.7.1...v0.8.0) - 2026-11-03

### Added

- [**breaking**] upgrade to openai-client-base 0.18.0
- [**breaking**] upgrade to openai-client-base 0.17.0

## [0.7.1](https://github.com/genai-rs/openai-ergonomic/compare/v0.7.0...v0.7.1) - 2026-10-28

### Other

- *(deps)* bump openai-client-base to 0.16.1
- adopt common lint baseline
- switch to shared genai-rs workflows
- split client.rs into per-API modules

## [0.7.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.6.0...v0.7.0) - 2026-10-27

### Added

- [**breaking**] remove bon and uuid deps, make OpenTelemetry an optional otel feature
- add streaming completion handles
- [**breaking**] prepare wrapper for openai-client-base 0.16

### Fixed

- depend on openai-client-base 0.16.0 from crates.io
- support image safety identifier
- harden streaming completion drain
- handle SSE CR and whitespace boundaries
- make streaming termination deterministic
- *(deps)* preserve semantic conventions compatibility contract

### Other

- refresh Cargo.lock after dependency pruning
- commit Cargo.lock for reproducible CI
- mention the otel feature in the Langfuse README section
- gate Langfuse README example on the otel feature
- remove unseeded cargo-vet step
- add cargo-semver-checks job
- compile-check ignored doctests (batch 4/4)
- compile-check ignored doctests (batch 3/4)
- compile-check ignored doctests (batch 2/4)
- gate Langfuse interceptor doctest on the otel feature
- compile-check ignored doctests (batch 1/4)
- enable renovate lockfile maintenance and docs.rs metadata
- *(renovate)* move security-update settings into vulnerabilityAlerts
- pin accepted OA11 base candidate
- release mock servers after wire assertions
- cover optional request field wire behavior
- distinguish released and development Langfuse deps
- align Langfuse versions after dependency update
- compile current quickstart and Langfuse setup
- avoid empty collection assertion lint
- format streaming tests
- exercise streaming production parser
- *(release)* gate package publication behind manual dispatch
- record accepted streaming completion contract
- propose streaming interceptor completion contract
- *(deps)* Update rust minor updates

### Changed

- [**breaking**] remove the unused `bon` dependency and its `openai_ergonomic::bon` re-export; remove the unused `uuid` dependency
- OpenTelemetry/Langfuse integration (`langfuse_*` modules) is now behind the `otel` feature (enabled by default; disable with `default-features = false, features = ["rustls-tls"]`)
- narrow `tokio` features to `rt`, `macros`, `sync`, `time`
- [**breaking**] prepare wrapper 0.7.0 for `openai-client-base` 0.16.0; generated request options now preserve omitted, explicit `null`, and concrete values
- adapt builders and streaming helpers to the nested optional request fields while keeping unset builder options omitted
- document the generated request field and finish-reason migration

## [0.6.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.5.2...v0.6.0) - 2026-10-03

### Added

- [**breaking**] upgrade generated client to 0.15.0
- [**breaking**] integrate tool failures with the crate error type
- make function tools typed, stateful and explicit to dispatch
- add registry helper for tool call replay
- unify tool framework (genai-rs-24)

### Fixed

- preserve Rust 1.88 compatibility for uuid
- align Langfuse tracing with OpenTelemetry 0.32
- derive CI minimum Rust version from Cargo.toml
- preserve application errors and validate complete tool workflows
- validate examples on stable and use the declared MSRV
- adapt to breaking API changes in openai-client-base 0.12.0
- resolve clippy duration_suboptimal_units warning
- resolve clippy collapsible_match warning in tests
- update feature flags and code for reqwest 0.13 and other dep bumps

### Other

- satisfy Rust 1.99 Clippy assertions
- *(deps)* Update Rust crate thiserror to ^2.0.21
- *(deps)* Update Rust crate opentelemetry_sdk to ^0.32.1 [SECURITY]
- *(deps)* Update Rust crate rand to ^0.10.3
- *(deps)* Update Rust crate reqwest to ^0.13.5
- execute the complete offline chat replay example
- satisfy clippy for tool examples
- *(deps)* Update Rust crate futures to ^0.3.34
- *(deps)* Update rust patch updates
- *(deps)* Update Rust crate tokio-stream to ^0.1.19
- *(deps)* Update rust patch updates
- *(deps)* Update dependency rust to 1.97
- *(deps)* Update rust patch updates
- *(deps)* Update github-actions
- *(deps)* Update Rust crate uuid to ^1.23.4
- *(deps)* Update github-actions to 1.96
- *(deps)* Update rust patch updates to ^3.9.3
- *(deps)* Update rust patch updates
- *(deps)* Update github-actions to v7
- *(deps)* Update rust patch updates
- *(deps)* Update rust patch updates
- rename deprecated app-id to client-id in create-github-app-token
- *(deps)* Update actions/dependency-review-action action to v5
- *(deps)* Update rust patch updates
- *(deps)* Update rust minor updates
- automerge core dependency updates
- *(deps)* Update Rust crate rand to ^0.10.1
- *(deps)* Update codecov/codecov-action action to v6
- *(deps)* Update rust patch updates
- *(deps)* Update actions/create-github-app-token action to v3
- *(deps)* Update rust minor updates
- *(deps)* Update Rust crate futures to ^0.3.32
- *(deps)* Update rust minor updates

### Added

- add a typed async FunctionTool trait, fallible registry, and per-call dispatch with preserved identifiers
- add offline examples for typed inputs/outputs, dynamic JSON, async state, and chat replay
- document the tool framework and link from README/examples index

### Changed

- add Error::Tool and Error::Application variants for fallible dispatch and preserved domain errors; this is a breaking change for exhaustive Error matches and requires a minor release before 1.0

## [0.5.2](https://github.com/genai-rs/openai-ergonomic/compare/v0.5.1...v0.5.2) - 2026-02-08

### Other

- *(deps)* Update github-actions
- *(deps)* Update rust patch updates
- bump MSRV to 1.88

## [0.5.1](https://github.com/genai-rs/openai-ergonomic/compare/v0.5.0...v0.5.1) - 2025-11-17

### Added

- add conversation state api

### Fixed

- use proper streaming API in quickstart example (genai-rs-20)
- remove invalid previous_version variable from git_release_body

### Other

- *(deps)* Update Rust crate bytes to ^1.11.0
- *(deps)* Update rust patch updates
- silence new clippy lint (genai-rs-XX)
- unblock client-base upgrade (genai-rs-XX)
- upgrade openai-client-base dependency
- remove RENOVATE_ANALYSIS.md
- *(deps)* Update rust minor updates
- fix Renovate strategy and improve version clarity (genai-rs-14)
- Remove ConversationState API
- cache conversation state requests
- fix conversation state links

### Removed

- drop `ConversationState` and `ToolResult` in favour of direct `ChatCompletionBuilder` usage

## [0.5.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.4.0...v0.5.0) - 2025-10-14

### Added

- add interceptor support to streaming
- add InterceptedStream wrapper for streaming observability
- add streaming support for Responses API
- implement chat completion streaming with SSE
- add comprehensive multi-turn tool calling example and fix issues

### Fixed

- remove redundant release workflow and fix .gitignore
- add delay before shutdown in langfuse_streaming example
- apply rustfmt formatting

### Other

- update documentation for streaming and Langfuse integration
- fix send_chat_stream example in doc comment
- *(deps)* Update Rust crate openai-client-base to 0.7

## [0.4.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.3.0...v0.4.0) - 2025-10-12

### Added

- add id() method to ToolCallExt trait
- add support for multi-turn tool calling

### Fixed

- add missing backticks in doc comments

### Other

- upgrade openai-client-base to 0.5
- *(deps)* Update Rust crate rand to 0.9
- *(deps)* Update github-actions to v5
- *(deps)* remove unused dependencies and configure cargo-udeps
- add Renovate and project configuration files

## [0.3.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.2.0...v0.3.0) - 2025-10-10

### Added

- add comprehensive Azure OpenAI API test
- add Azure OpenAI support

### Fixed

- resolve clippy warnings in azure_comprehensive example
- complete Azure OpenAI middleware implementation
- resolve clippy and formatting issues after emoji removal

### Other

- add Azure OpenAI support documentation to README
- remove emojis from code, scripts, and tests
- remove emojis from documentation

## [0.2.0](https://github.com/genai-rs/openai-ergonomic/compare/v0.1.0...v0.2.0) - 2025-10-09

### Added

- add reqwest-middleware support for HTTP client customization
- add context management to Langfuse interceptor
- add Langfuse integration for LLM observability
- leverage OpenTelemetry semantic conventions for operation names
- add interceptor hooks to 14 key API methods
- integrate interceptor hooks into API methods
- add interceptor/middleware infrastructure
- complete all Phase 1 & 2 API implementations
- Initial project scaffolding with Cargo.toml configuration
- Basic library structure with error handling foundation
- Comprehensive CI/CD pipeline with GitHub Actions
- Security auditing and dependency scanning workflows
- Automated release management with release-plz
- License compliance and supply chain security checks

### Fixed

- apply cargo fmt
- update reqwest-middleware to 0.4 to resolve version conflicts
- resolve clippy and format issues in example
- update langfuse_interceptor doctest for ClientBuilder API
- resolve CI failures from builder pattern refactoring
- set span status to error for proper Langfuse error flagging
- resolve clippy doc warnings in examples
- fix clippy
- make codecov checks informational only
- resolve clippy::future_not_send warnings properly
- resolve clippy documentation lints
- apply cargo fmt
- resolve final format! clippy lints
- resolve remaining clippy lints
- resolve all clippy lints for CI
- resolve clippy and formatting issues
- address formatting and clippy warnings
- resolve all clippy warnings and formatting issues
- update release-plz workflow to use GitHub App token

### Other

- [**breaking**] remove timeout_seconds from Config (breaking change)
- make cargo-deny checks informational only
- update all documentation to use ClientBuilder with .build()
- update examples to use ClientBuilder with .build()
- eliminate RwLock from Client using builder pattern
- simplify interceptor API by unifying with_interceptor methods
- use published opentelemetry-langfuse 0.6.0
- eliminate global state from Langfuse integration
- make interceptor system generic over state type
- separate OpenTelemetry setup from interceptor
- use metadata-based span tracking to eliminate user wrapper requirement
- update Langfuse examples to use span_storage pattern
- simplify LangfuseInterceptor to use task-local span storage
- restructure docs
- more cleanup of docs
- remove unused docs
- apply interceptor hooks to ALL API methods
- Fix clippy warnings
- Add tests and fix formatting for custom HTTP client feature
- Add support for custom HTTP client configuration
- fix rustdoc warnings for generic type parameters
- add API coverage tracking and examples index
- update openai-client-base to 0.4
- Disable required PR reviews in branch protection
- remove decorative README emoji
- migrate workflow instructions to ***REMOVED*** terminology

### Security

- Implemented cargo-audit for vulnerability scanning
- Added cargo-deny for dependency policy enforcement
- Configured GitHub dependency review for pull requests

## [0.1.0] - TBD

### Added
- Initial release placeholder
- Project foundation and tooling setup

---

## Template for New Releases

```markdown
## [X.Y.Z] - YYYY-MM-DD

### Added
- New features

### Changed
- Changes in existing functionality

### Deprecated
- Soon-to-be removed features

### Removed
- Now removed features

### Fixed
- Bug fixes

### Security
- Vulnerability fixes
```
