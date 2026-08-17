# tonylchang/tap

Personal Homebrew tap.

## janus-mcp

[Secure Kubernetes MCP server](https://janus-mcp.ns47.com): redacted
diagnostics, human-approved writes, credentials never leave the process.

```bash
brew install tonylchang/tap/janus-mcp
```

The formula builds from the PyPI sdist with every Python dependency pinned to
the versions in the release's `uv.lock` (sdist URLs + sha256). CI builds the
formula from source and runs `brew test` on macOS and Linux on every change.

### Updating the formula for a new release

1. Point `url`/`sha256` at the new sdist (see `https://pypi.org/pypi/janus-mcp-server/json`).
2. Regenerate the resource stanzas from the release's `uv.lock`
   (`uv export --frozen --no-dev --no-emit-project --no-hashes`, then each
   package's sdist URL + sha256 from PyPI; exclude `certifi`, `colorama`,
   `pywin32`).
3. CI must be green before pushing a formula bump to `main`.
