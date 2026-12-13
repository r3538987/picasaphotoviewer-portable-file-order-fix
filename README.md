# Picasa Photo Viewer filename-order patch

A tiny patch that makes **Picasa Photo Viewer browse images by filename ascending, ignoring ASCII letter case, when Windows Explorer's image order is unavailable**.

When an image is opened from a third-party file manager such as Directory Opus, Picasa can fall back to modification-date ordering. This patch sorts those images by name and keeps mixed-case prefixes like `IS…` and `iS…` together. When Picasa finds a matching Explorer view, it follows that view's displayed order.

![sample](res/example.png)

The repository contains version-specific patch files and documentation. You supply the original Picasa executable and a patching tool.

Both supported versions were tested from Directory Opus in fallback mode and with an Explorer view sorted by name descending.

## Supported executables

| Property | Picasa 3.1 | Picasa 3.9 |
| --- | --- | --- |
| File | `PicasaPhotoViewer.exe` | `PicasaPhotoViewer.exe` |
| Version | **3.1.70.73** | **3.9.141.259** |
| Architecture | **32-bit x86** | **32-bit x86** |
| Size | **4,367,936 bytes** | **4,806,984 bytes** |
| Original CRC32 | `DF5903EF` | `C6AE910F` |

Original SHA-256:

| Version | Original SHA-256 |
| --- | --- |
| 3.1.70.73 | `c56683a64139c73148ca7e30972b567c6212e550a6273b9e48bd80b4bebf98e5` |
| 3.9.141.259 | `d7cdc29430e0887115f09736fccc82fba79c115dc49150695ab7be0ae97ff371` |

Choose the patch for your exact executable build. BPS checks the source checksum and rejects incompatible files.

## Apply the patch

1. Download the portable Windows version of [Floating IPS (Flips)](https://github.com/Sir-Walrus/Flips/releases/tag/v198).
2. Open Flips, click **Apply Patch**, and select the BPS patch for your version from the table below.
3. Choose **All Files (*.*)** in the input dialog and select your original, unpatched `PicasaPhotoViewer.exe`. If you used the earlier filename-order patch, start from your original EXE again.
4. Save the output into a copy of your portable Picasa folder. Keep `runtime\slingshot\respack.yt` at that relative path beside the executable.
5. Configure your file manager to launch the patched executable.

Close existing Picasa viewer sessions before testing. To test fallback ordering, also close Explorer windows displaying the same image folder. Picasa can discover a matching Explorer view even when another file manager launches it.

Keep the original executable for rollback. Editing the executable invalidates any previously valid embedded signature.

## BPS downloads

| Version | BPS patch |
| --- | --- |
| 3.1.70.73 | [Download (174 bytes)](patches/PicasaPhotoViewer-3.1.70.73-case-insensitive-filename-order.bps) |
| 3.9.141.259 | [Download (93 bytes)](patches/PicasaPhotoViewer-3.9.141.259-case-insensitive-filename-order.bps) |

BPS checks the source EXE, output EXE, and patch file using CRC32. Flips can apply the patches on its own.

## What changes

The patches keep the Explorer-position check first. When positions are equal, they skip the timestamp comparison and compare the paths byte by byte, treating ASCII `A–Z` as `a–z`. Version 3.1 updates both the append check and the binary-search comparator. Version 3.9 updates the comparator shared by both insertion paths.

Non-ASCII characters still use bytewise order, so `É` and `é` compare differently. Digits sort lexically, so `10.jpg` comes before `2.jpg`.

Expected patched SHA-256:

| Version | Patched SHA-256 |
| --- | --- |
| 3.1.70.73 | `785a56a17be46b7441aa955bc097c7a33ad9494f3ace1a742cbcac389e7f9880` |
| 3.9.141.259 | `fd8e30f9b83ce48fd5c5b329b795c784f3b81f2a9aa1edf58d4dc90988f8c669` |

See [manifest.json](patches/manifest.json) for patch hashes, changed bytes, and compatibility information.

The patches were derived from Ghidra disassembly and decompiled code. Each patch is specific to its executable version identified above.
