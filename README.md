# conan-sources

Byte-identical source archives for Conan recipes whose original download URL is gone. Shared by [nesso](https://github.com/lorenzocaprari/nesso), [kestrel-nav](https://github.com/lorenzocaprari/kestrel-nav), and any other project that needs the same pinned sha256. Each archive matches the pin in the ConanCenter (or local) recipe that uses it.

Formerly named `nesso-vendor`; GitHub redirects the old URL.

Conan downloads them through its backup-sources fallback. When a source's original URL fails, Conan tries `<base><sha256>` and checks the sha256:

```ini
# global.conf
core.sources:download_urls=["origin", "https://github.com/lorenzocaprari/conan-sources/releases/download/conan-sources/"]
```

The files are assets of the [`conan-sources`](https://github.com/lorenzocaprari/conan-sources/releases/tag/conan-sources) release, named by sha256, each with the `<sha256>.json` metadata file Conan also fetches.

## Archives

| Archive | sha256 | Original URL | License |
| --- | --- | --- | --- |
| `onnxruntime-1.18.1.tar.gz` | `480ff5d2450ff18d02db48908c9c0c6a602993942cb47866b8effe32d0469a2c` | `https://github.com/microsoft/onnxruntime/archive/refs/tags/v1.18.1.tar.gz` | MIT, [licenses/onnxruntime-1.18.1-LICENSE](licenses/onnxruntime-1.18.1-LICENSE) |

### onnxruntime 1.18.1

`microsoft/onnxruntime` has returned 404 on GitHub since 18 Nov 2026, so the source archive that ConanCenter's `onnxruntime/1.18.1` recipe pins (conan-center-index `da3c4fa0`) cannot be downloaded.

This archive was not copied from an unknown mirror. It is rebuilt from [Software Heritage](https://www.softwareheritage.org/), which archived the repository before it went offline:

1. The source tree of tag `v1.18.1` (commit `387127404e6c1d84b3468c387d864877ed1c67fe`, tree `4d3be68b9a81291f481a53b0850d99fed5007205`) is fetched from the Software Heritage vault and its git tree hash is recomputed. It must equal `4d3be68b…`.
2. The commit object is rebuilt from Software Heritage's metadata, including its signature. Its hash must equal `387127404e6c…`.
3. `git archive` with external `gzip -cn`, the way GitHub serves tag archives, produces the tarball. Its sha256 must equal ConanCenter's pin, `480ff5d2450ff18d02db48908c9c0c6a602993942cb47866b8effe32d0469a2c`.

Rerun it yourself:

```bash
scripts/rebuild-onnxruntime-1.18.1 out/
sha256sum -c <(sed 's| | out/|' SHA256SUMS)
```

## License

The scripts and documentation in this repository are Apache-2.0 ([LICENSE](LICENSE)). Each archive keeps its upstream license, listed in the table and stored under [licenses/](licenses/).
