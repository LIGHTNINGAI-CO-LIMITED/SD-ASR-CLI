# SD ASR CLI

`sd-asr-cli` is a Codex skill for installing, configuring, diagnosing, validating, packaging, and using the Shandian/MyVocal ASR command-line transcription workflow.

This repository contains the Codex skill only. It does not contain:

- MyVocal API Keys
- server `.env` files
- user transcription outputs
- raw audio files
- local virtual environments
- release-package binaries

## Use Cases

- Configure `sd-asr` without leaking MyVocal API Keys.
- Run `sd-asr doctor` and `sd-asr languages`.
- Transcribe single audio/video files.
- Transcribe multiple files or an input list.
- Diagnose common API, entitlement, timeout, and package issues.
- Validate release-package safety boundaries.

## Install/Use Path

```text
codex-skills/sd-asr-cli
```

## Security Rule

The full MyVocal API Key must never be printed, committed, logged, or included in reports. Use `sd-asr config set-key` for normal configuration. Treat `--key` as temporary only because it can enter shell history.
