# UD Browser

UD Browser is an independent browser built from the Mozilla Firefox source code.

The project keeps Firefox's browser engine, privacy protections, extension support,
standards support, and normal browsing features while adding UD Browser branding
and project-specific functionality.

## Building

This repository uses the standard Firefox `mach` build system.

For a local Linux release build:

1. Install the prerequisites described in the
   [Firefox Linux build guide](https://source.firefox.dev/docs/setup/linux_build.html).
2. Use the repository's UD Browser configuration:

   ```sh
   MOZCONFIG="$PWD/.mozconfig-ud" ./mach bootstrap --application-choice=browser
   MOZCONFIG="$PWD/.mozconfig-ud" ./mach build
   MOZCONFIG="$PWD/.mozconfig-ud" ./mach package
   ```

GitHub Actions provides a Linux build workflow that uploads the packaged browser
and an AppImage as workflow artifacts.

## Source and licensing

UD Browser is based on Firefox. Firefox source files retain their original
copyright notices and licenses. The Mozilla Public License 2.0 applies to
covered files; see [LICENSE](LICENSE) and the license notices in individual
source files.

This project is independent and is not an official Mozilla product.
