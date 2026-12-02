# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- The build script no longer adds the `usr/lib/swift/macosx` directory of the Xcode toolchain as an rpath. That directory does not contain the Swift runtime libraries ([doom-fish/screencapturekit-rs#171](https://github.com/doom-fish/screencapturekit-rs/issues/171)).
- The README tells how to build an `x86_64` binary for macOS 13.0. With the default `x86_64` target, macOS 10.12, the binary loads the Swift runtime through `@rpath` and stops at launch ([doom-fish/screencapturekit-rs#171](https://github.com/doom-fish/screencapturekit-rs/issues/171)).

## [0.5.0] - 2026-11-21

### Changed

- Speech synthesis delivers binary audio buffers and markers in order through a bounded queue.
- File output replaces a regular file only after synthesis succeeds. A failed write preserves the previous file.
- The callback check runs the example on the main thread with the active Cargo target.

## [0.4.2] - 2026-10-26

### Fixed

- Update the test assertions for Clippy 1.99 on hosted runners.

## [0.4.1] - 2026-10-26

### Fixed

- Build the Swift bridge with the default SwiftPM build engine and use its reported product directory.

## [0.4.0] - 2026-09-24

### Security

- `SpeechSynthesisEventStream` no longer leaks its sender, and the event
  handler from `set_event_handler` no longer hands Swift a borrowed
  pointer. Both contexts are reference-counted with doom-fish-utils'
  `CallbackContext`, so a delegate callback still running on the main
  thread when a stream or synthesizer is dropped cannot touch freed
  memory.

### Fixed

- A `SpeechSynthesisEventStream` ends once its `SpeechSynthesizer` is
  dropped: `next()` returns `None` after the buffered events. It used to
  stay open forever, so a consumer loop hung.
- Subscribing an event stream no longer replaces the synthesizer's
  delegate. A delegate hub forwards every event to the `set_event_handler`
  handler and to every stream, so they coexist, and dropping a stream
  removes only that stream.
- The buffer-collection and offline-write paths guard their shared state
  with a lock, stop accepting callbacks once the caller stops waiting, and
  the offline writer closes its audio file before returning the path.
- `SpeechSynthesisEventStream::subscribe` rejects a zero capacity with
  `AvSpeechError::InvalidArgument` instead of panicking.
- Marker constructors reject a text range whose end does not fit in an
  `NSRange`.
- The Swift bridge converts marker byte offsets and Personal Voice status
  values without trapping.
- The README stated macOS 10.14 support; the crate requires macOS 13.

### Changed

- **Breaking:** `TextRange::end` returns `Option<usize>`, `None` on
  overflow.
- **Breaking (raw FFI):** `avs_synthesizer_set_event_handler` and
  `avs_synthesis_event_subscribe` take context retain/release callbacks,
  and `avs_synthesis_event_subscribe` also takes a close callback.
- `doom-fish-utils` is a regular dependency (`>=0.4.1, <0.5`); the
  `async` feature no longer enables it, and the implicit
  `doom-fish-utils` feature is gone.
- `rust-version` is now 1.82 (was 1.76).

## [0.3.7] - 2026-06-06

- Fixed a dangling C-string pointer in the speech event callback and made
  the event trampoline panic-safe.

## [0.3.6] - 2026-05-20

- Clippy hygiene sweep: cleared all `-D warnings` lints across the crate. No public API change.

## [0.3.5] - 2026-05-20

- Widen `doom-fish-utils` dependency bound to `<0.4` so the 0.3.x SPSC-ring release resolves cleanly. No source changes.

## [0.3.4] - 2026-05-19

### Added

- Added `MidiPlayer` / `AVMIDIPlayer` wrappers for loading MIDI data or files, prerolling playback, transport control, and playback-rate / position inspection.
- Added `MidiChannelEvent` / `AVMIDIChannelEvent` wrappers for the shared channel-bearing MIDI event base class.
- Documented the deprecated `AVAudioSessionDelegate` surface as explicitly exempt in `COVERAGE_AUDIT.md`.

## [0.3.3] - 2026-05-18

- Added concise AVSpeechSynthesis doc comments across the public non-FFI API surface and raised public-item coverage above the release target.

## [0.3.2] - 2026-05-18

- Widen doom-fish-utils version bound to `<0.3` so 0.2.x resolves.

## [0.3.1] — 2024-12-19

### Fixed

- **Async API safety audit** — Added panic-safe wrapper to `event_callback` FFI callback to prevent unwinding into Swift code
- **Unsafe correctness** — Added SAFETY comments to all unsafe blocks in `async_api.rs` explaining pointer validity and lifetime guarantees
- **Doc link** — Fixed redundant explicit link target in `SpeechSynthesisEventStream` documentation

## [0.3.0] — 2024-05-17

### Added

- **Async API (Tier 2 Stream)** — New `async_api` module (gated behind `async` feature) providing executor-agnostic async event streams
  - `SpeechSynthesisEventStream` wraps delegate callbacks as a `BoundedAsyncStream<SpeechSynthesisEvent>`
  - `SpeechSynthesisEvent` enum covers all delegate events: `DidStart`, `DidFinish`, `DidPause`, `DidContinue`, `DidCancel`, `WillSpeakRange`, `WillSpeakMarker`
  - Example: `examples/08_async_events.rs` demonstrates event listening with `pollster::block_on`
  - Tests: `tests/async_stream_tests.rs` covers subscribe/unsubscribe, event flow, buffering, and state checks
- New `async` Cargo feature flag; new optional dependency on `doom-fish-utils`
- New dev-dependency: `pollster = "0.3"` for examples

### Changed

- Bumped minor version (0.2 → 0.3) for new public module and feature

## [0.2.0] - 2026-05-16

### Added

- Completed the AVSpeech safe wrapper surface across seven logical areas: synthesizer, utterance, voice, buffer callbacks, markers, provider models, and personal voice authorization.
- Added attributed-string and SSML `SpeechUtterance` construction plus assistive-technology preference coverage.
- Added `SpeechSynthesisVoice` audio-file settings, Alex identifier lookup, and voice trait inspection.
- Added `SpeechSynthesizer::write_utterance_with_buffer_callback` and `write_utterance_with_callbacks` for offline buffer collection.
- Added `SpeechSynthesisMarker` constructors for generic, word, sentence, paragraph, phoneme, and bookmark markers.
- Added `SpeechSynthesisProviderVoice` and `SpeechSynthesisProviderRequest` wrappers for provider-side AVSpeech models.
- Added personal-voice authorization helpers and `available_personal_voices()`.
- Added seven numbered examples and one test file per logical area.
- Added `COVERAGE.md` with the SDK-by-SDK audit and deferred extension-only / macOS-unavailable rows.

## [0.1.0] - 2026-05-16

### Added

- `SpeechSynthesizer` wrapper for `AVSpeechSynthesizer` with speaking state inspection plus pause/stop/continue controls.
- `SpeechUtterance` builder covering text, voice, rate, pitch multiplier, volume, and pre/post utterance delays.
- `SpeechSynthesisVoice` enumeration and lookup helpers for `speechVoices()`, `currentLanguageCode()`, `voiceWithLanguage:`, and `voiceWithIdentifier:`.
- `SpeechEvent` delegate coverage for utterance lifecycle callbacks, `willSpeakRangeOfSpeechString`, and macOS 14+ `willSpeakMarker` events.
- `SpeechSynthesisMarker` and `SpeechSynthesisMarkerMark` for word/sentence/phoneme metadata.
- `write_utterance_to_file` for offline synthesis to an audio file with collected synthesis markers.
- End-to-end smoke example `examples/02_framework_smoke.rs`.
