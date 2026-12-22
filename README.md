> **Archived.** Korai no longer uses Kore, and this repository is no longer updated. See [korai.one](https://korai.one/en).

# Kore — binary releases

Pre-built binaries of **Kore**, the inference engine used by the [Korai](https://korai.one) peer-to-peer inference network.

This repository holds **release binaries only**. Workers download them automatically; you normally never fetch them by hand.

Kore is a fork of [NInfer](https://github.com/Neroued/ninfer) by Neroued and contributors, used under the Apache License 2.0. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE); both files are also included inside every release tarball. "NInfer" names the upstream project only; this fork does not claim that name or any endorsement by its authors.

## Releases

| Version | Target | Contents |
|---|---|---|
| `kore-v0.1.1` | Linux x86_64, NVIDIA Blackwell (sm_120, RTX 5090), NVFP4 weights | `kore-serve`, `kore`, bundled libraries (`rpath $ORIGIN/lib`), `LICENSE`, `NOTICE` |

## Verify a download

```bash
sha256sum -c kore-linux-x86_64.tar.gz.sha256
```
