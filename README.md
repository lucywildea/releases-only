# piirelay-releases

Binary-only release mirror for piirelay. Source code stays in the private repository.

## Install

Linux x86_64:

```bash
curl -sSL https://github.com/lucywildea/piirelay-releases/releases/latest/download/piirelay_linux_amd64 -o /tmp/piirelay-download && chmod +x /tmp/piirelay-download && sudo install -m 0755 /tmp/piirelay-download /usr/local/bin/piirelay && piirelay init
```

Linux arm64:

```bash
curl -sSL https://github.com/lucywildea/piirelay-releases/releases/latest/download/piirelay_linux_arm64 -o /tmp/piirelay-download && chmod +x /tmp/piirelay-download && sudo install -m 0755 /tmp/piirelay-download /usr/local/bin/piirelay && piirelay init
```

macOS Apple Silicon:

```bash
curl -sSL https://github.com/lucywildea/piirelay-releases/releases/latest/download/piirelay_darwin_arm64 -o /tmp/piirelay-download && chmod +x /tmp/piirelay-download && sudo install -m 0755 /tmp/piirelay-download /usr/local/bin/piirelay && piirelay init
```

macOS Intel:

```bash
curl -sSL https://github.com/lucywildea/piirelay-releases/releases/latest/download/piirelay_darwin_amd64 -o /tmp/piirelay-download && chmod +x /tmp/piirelay-download && sudo install -m 0755 /tmp/piirelay-download /usr/local/bin/piirelay && piirelay init
```

Each download has a matching `.sha256` asset. `piirelay init` writes the starter config on first install; skip it if the account already has `~/.config/piirelay/config.yaml`.
