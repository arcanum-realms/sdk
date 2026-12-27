# Arcanum Realms SDK

Binary releases of the Arcanum Realms client SDKs. This repo holds binaries only; the source is not public.

## rune-client-cpp

The C++ client for Rune. Each release on the [Releases](../../releases) page (tag `rune-client-cpp-v<version>`) carries:

| Asset | Platform | Built with |
|---|---|---|
| `rune-client-cpp-<version>-linux-x86_64.tar.gz` | Linux x86_64, glibc 2.28+ (RHEL 8+, Debian 10+, Ubuntu 20.04+) | GCC 13; use GCC >= 13, or Clang >= 19 with libstdc++ >= 13 |
| `rune-client-cpp-<version>-windows-x86_64.zip` | Windows x86_64 | MSVC 2022 (toolset 14.4x), C++23, static libraries for the dynamic `/MD` runtime |
| `SHA256SUMS` | | checksums of both archives |

0.1.15 has no Windows archive; the last one is 0.1.9, which cannot connect to Rune 0.6.0 or newer.

CMake >= 3.24 is required.

### Install

1. Download the archive for your platform and `SHA256SUMS` from the release, and check it:
   `sha256sum -c SHA256SUMS --ignore-missing` (Windows: `Get-FileHash -Algorithm SHA256 <zip>` and compare).
2. Unpack it anywhere.
3. Point CMake at it and link the client:

```cmake
# cmake -DCMAKE_PREFIX_PATH=<unpacked dir> ...
find_package(RuneClient 0.1 REQUIRED)
target_link_libraries(app PRIVATE rune::client)
```

On Linux the runtime needs `libuuid`.

### TLS trust

On Linux the bundled OpenSSL looks for system CA certificates under `/etc/ssl`; on distributions that keep them
elsewhere (RHEL), pass the CA bundle explicitly. On Windows, system trust is the Windows certificate store and no
OpenSSL config file is ever loaded.

### Versions

Before 1.0, a minor version may break compatibility; `find_package(RuneClient 0.1)` accepts only 0.1.x.

### Licences

Arcanum Realms Community License 2.0. Third-party licences ship inside each archive.
