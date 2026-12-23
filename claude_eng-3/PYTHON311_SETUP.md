# Installing Python 3.11 for claude_eng-3

The three systems require Python 3.11 or newer. This machine runs Ubuntu 20.04 (focal) with Python 3.10.14.

## Status

- `sudo apt update` ran successfully. The deadsnakes PPA is enabled.
- `apt-cache policy python3.11` reports "Unable to locate package". apt has no Python 3.11 package on this mirror.

So apt won't install Python 3.11. Use `uv` instead, which downloads its own Python 3.11 build.

## Steps (run in your terminal, in order)

### 1. Install uv

```bash
python3 -m pip install --user uv
```

### 2. Download Python 3.11

```bash
~/.local/bin/uv python install 3.11
```

### 3. Find the binary

```bash
~/.local/bin/uv python find 3.11
```

This prints the path to a `python3.11` binary. Paste that path in the chat.

## Notes

- Step 2 downloads a Python build from the internet. If your workspace blocks downloads, tell me and we'll look at another option.
- The "archive.canonical.com timed out" and "not signed" messages from `apt update` are unrelated and can be ignored.
