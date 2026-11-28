# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS/JS showcase page hosted both in `~/Projects/ram-vault/showcase/index.html` and wired into `~/Projects/mr-vh/projects/ram-vault/index.html`.

## Users

Sovereign developers, quant traders, AI agent operators, and Linux sysadmins who run local bots, CLI pipelines, or multi-agent rigs and need API keys/secrets injected into RAM without ever writing plaintext `.env` files to disk or leaking heap memory in crash core dumps.

## Product Purpose

RAM Vault (`ram-vault` / `rvault`) is a zero-disk-plaintext secrets manager TUI & CLI backed by `age` v1.3+ encryption and `ChaCha20-Poly1305` AEAD. The showcase page (`projects/ram-vault/index.html`) converts visiting developers and operators into buyers of the Pro/Commercial license during the Black Friday launch window.

## Positioning

Unlike cloud password managers (1Password/Bitwarden CLI) or plaintext `.env` files, RAM Vault decrypts exclusively over stdout pipes into locked RAM (`RLIMIT_CORE = (0, 0)`), performs atomic `0600` temp-file replacements, injects secrets directly into child process environments (`ram-vault exec -- cmd`), and auto-wipes copied secrets from Wayland/X11 clipboards after 20 seconds using SHA-256 verification so newer clipboard items are never clobbered.

## Operating Context

Used in Linux/macOS terminals (Wayland `wl-copy` / X11 `xclip`), headless servers, and local AI/trading rigs. Evaluated on technical proof: real Python/CLI architecture, verifiable threat-matrix math, interactive TUI simulation, and transparent Black Friday pricing ($3.99/mo vs $6.99/mo regular, or $19.00 Lifetime vs $39.99 regular).

## Capabilities and Constraints

- Dual cryptographic engine: `age` CLI (`scrypt` passphrase or `X25519` keypair) + pure-Python `Scrypt` + `ChaCha20-Poly1305` AEAD (`RAMVAULT_V1`).
- Process memory hardening: `resource.setrlimit(resource.RLIMIT_CORE, (0, 0))` prevents `systemd-coredump` from writing decrypted secrets to disk on crash.
- SHA-256 verified clipboard TTL auto-wipe (20s default).
- Interactive Rich TUI (`c` copy, `v` peek, `a` add/edit, `d` delete, `f` filter, `r` run with env, `i` `.env` importer, `q` wipe & lock) + scriptable CLI (`audit`, `list`, `get`, `set`, `exec`).
- Showcase constraint: Must open with an animated "Shhhhh! Secret!" abliterated/redacted intro graphic sequence and feature Black Friday pricing ($19.00 Lifetime / $3.99 Monthly vs $39.99 / $6.99 regular).

## Brand Commitments

- MRVH Ventures & Panic Responsibly™ sovereign systems engineering identity.
- Animated opening sequence with "Shhhhh! Secret!" classified/abliterated reveal aesthetic.
- Self-hosted display typography (`Ethnocentric`, `Paladins`, `Nasalization`, `Airstrike`) paired with crisp technical mono (`IBM Plex Mono`).

## Evidence on Hand

- Working Python package at `/home/panic/Projects/ram-vault` (`ram_vault/crypto.py`, `ram_vault/clipboard.py`, `ram_vault/tui.py`, `ram_vault/cli.py`, `ram_vault/gemini_web_original.py`).
- Passing test suite (`6 passed` in `tests/test_vault.py`) and passing live host audit (`ram-vault audit` with `age v1.3.2` + `wl-copy` + `RLIMIT_CORE=0`).
- Existing MRVH Ventures brand assets and fonts in `/home/panic/Projects/mr-vh/assets/`.

## Product Principles

1. Zero bytes of plaintext on disk — ever.
2. Prove security mechanics with verifiable OS/crypto primitives (`RLIMIT_CORE`, `ChaCha20-Poly1305`, `age`, SHA-256 TTL), never vague marketing claims.
3. Make the Lifetime Deal ($19.00 Black Friday vs $39.99 regular) an instant, no-brainer decision against subscription fatigue ($3.99/mo Black Friday vs $6.99/mo regular).
