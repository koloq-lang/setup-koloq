# setup-koloq

A GitHub Action that installs the [Koloq](https://koloq.org) toolchain (`koloq`, `kqc`, `kqvm`, ... and the standard library) on Linux, macOS and Windows runners.

```yaml
steps:
  - uses: actions/checkout@v5
  - uses: koloq-lang/setup-koloq@v1
    with:
      version: b33        # a release tag of koloq-lang/koloq, or "latest" (the default)
  - run: koloq run hello.kq
```

## Inputs

| Name      | Default        | Meaning |
|-----------|----------------|---------|
| `version` | `latest`       | A release tag of [koloq-lang/koloq](https://github.com/koloq-lang/koloq/releases) (`b33`), or `latest` for the newest release, pre-releases included. |
| `token`   | `github.token` | Token used to look up the newest release when `version` is `latest`. |

## Outputs

| Name      | Meaning |
|-----------|---------|
| `version` | The release tag installed (`b33`). |
| `path`    | The toolchain's directory (holds `bin/` and `lib/`). |

## What it does

1. Downloads the kit of the release for the runner: `koloq-<version>-<os>-<arch>.tar.gz` on Linux and macOS, `.zip` on Windows.
2. Downloads `SHA256SUMS` and checks the archive against it; a mismatch fails the step.
3. If `minisign` is on the runner, also checks the signature `SHA256SUMS.minisig` with the project's public key `RWSHMc9rvj+LH5rGcdDZRQ53MsV97xxkrsXQzGW2TH+dWEMhiut5alYF`.
4. Extracts the kit, adds its `bin/` to `PATH` and runs `koloq --version`.

**Without `minisign` on the runner, only the SHA-256 is checked**: the signature of `SHA256SUMS` is not verified, and the step only logs that it was skipped. The SHA-256 protects against a damaged download, not against a tampered release. To get the signature check, install `minisign` in a step before this action.

Supported runners: Linux x64 and arm64, macOS (universal), Windows x64 and arm64.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
