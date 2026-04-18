# IronMoss-AI Homebrew Tap

Homebrew tap for [**ironmlx**](https://github.com/apepkuss/ironmlx) — a local LLM
inference engine for Apple Silicon, powered by [MLX](https://github.com/ml-explore/mlx).

## Requirements

- **Apple Silicon** (M1 / M2 / M3 / M4). Intel Macs are not supported.
- **macOS 13** (Ventura) or newer.
- [Homebrew](https://brew.sh) installed.

## Install

```bash
brew tap IronMoss-AI/ironmlx
brew install ironmlx
```

The formula ships a **pre-built binary**, so `brew install` completes in seconds — no local Rust or MLX compile.

## Upgrade

```bash
brew update
brew upgrade ironmlx
```

## Uninstall

```bash
brew uninstall ironmlx
brew untap IronMoss-AI/ironmlx   # optional, removes the tap itself
```

## What gets installed

| Path | Content |
|------|---------|
| `$(brew --prefix)/bin/ironmlx` | The backend server binary. Run `ironmlx --help` for flags. |

> The GUI menubar app (`IronMLX.app`) is **not** distributed via Homebrew.
> Download the DMG from the [main repo releases](https://github.com/apepkuss/ironmlx/releases) instead.

## Verify installation

```bash
which ironmlx
ironmlx --help
```

## Alternative: download the binary archive directly

If you prefer not to use Homebrew, every release on the main repo also publishes a tarball:

```bash
# Replace <tag> with the desired version, e.g. v0.1.0
curl -L -o ironmlx.tar.gz \
  https://github.com/apepkuss/ironmlx/releases/download/<tag>/ironmlx-<tag>-aarch64-apple-darwin.tar.gz
tar xzf ironmlx.tar.gz
```

See all releases: <https://github.com/apepkuss/ironmlx/releases>

## How the formula stays up to date

`Formula/ironmlx.rb` is **auto-generated** by the release CI of the main repo
(`apepkuss/ironmlx`) every time a `v*` tag is pushed. Do not edit it manually —
your change will be overwritten on the next release.

Source of truth: [`packaging/homebrew/ironmlx.rb`](https://github.com/apepkuss/ironmlx/blob/main/packaging/homebrew/ironmlx.rb) in the main repo.

## Links

- Main project: <https://github.com/apepkuss/ironmlx>
- Issue tracker: <https://github.com/apepkuss/ironmlx/issues>
- Releases: <https://github.com/apepkuss/ironmlx/releases>

## License

The tap repository itself is distributed under the same license as the main project (see [`LICENSE`](https://github.com/apepkuss/ironmlx/blob/main/LICENSE)).
