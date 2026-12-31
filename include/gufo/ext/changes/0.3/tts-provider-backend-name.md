# Provider-named TTS execution backend

`gufo/ext/tts.hpp` (`src/ext/tts.hpp`) adds virtual
`TtsRunner::BackendName()` (default `native-hip`) so a provider can report its
execution backend, rather than a dispatch qualification.

The TTS service uses this name for its backend metadata and
`X-Gufo-TTS-Backend`. Existing providers retain the `native-hip` label after
rebuilding. Binary compatibility is not promised.
