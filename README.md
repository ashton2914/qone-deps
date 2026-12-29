# qone-deps

Prebuilt native dependencies hosted as GitHub Release assets for **Q-One** CI builds (avoiding multi-hour from-source compilation on GitHub Actions runners).

## Artifacts

| Release Tag | Asset | Triplet / ABI |
| --- | --- | --- |
| `occt-8.0.1-win64` | `occt-x64-windows-release.zip` + `.sha256` | `x64-windows-release` (MSVC 14.x, dynamic CRT, Release-only) |

## Rebuilding

Run the **Build Windows OpenCASCADE** workflow manually via GitHub Actions (`workflow_dispatch`) or CLI:

```bash
gh workflow run build-occt-windows.yml --repo ashton2914/qone-deps -f release_tag=occt-8.0.1-win64
```

The archive contains `bin/`, `include/`, `lib/`, and `share/` from `vcpkg/installed/x64-windows-release` (OpenCASCADE plus its runtime/CMake dependencies such as `freetype`, `zlib`, `libpng`, `bzip2`, and `brotli`). A relocatability smoke test extracts the archive to a clean directory and builds a minimal CMake project with `find_package(OpenCASCADE REQUIRED)` without `vcpkg.cmake` before publishing.
