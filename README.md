# macOS Wine Builds

![Downloads count](https://img.shields.io/github/downloads/phonzammi/macOS_Wine_builds/total.svg)


## Important Notice 🚨

These are unofficial Wine builds for macOS that include custom patches and modifications.

**Please do not report issues encountered while using these packages to the official [WineHQ Bugzilla](https://bugs.winehq.org/).**

These builds are not officially supported by the Wine project. If you encounter any bugs or problems, please report them in this repository instead.


## Featured Enhancements

These builds include various patches, fixes, and improvements to Wine for macOS.

### CrossOver 26.3 Patches

These builds incorporate selected patches and changes from CrossOver 26.3, rebased onto upstream Wine.

Some CrossOver-specific hacks, workarounds, and modifications have been intentionally excluded, primarily when they target specific CrossOver or Linux applications and environments or are otherwise unsuitable for these builds.

For a detailed list of excluded changes, see [CrossOver 26.3 – Changes Not Carried Over During Upstream Rebase](crossover-26.3-excluded-changes.md).

### Enhanced Wine Launcher/Wrapper

The Wine launcher includes additional functionality and environment configuration options.

In addition to exporting the Wine binary location, it also exports the `$WINE_ROOT` environment variable, pointing to the Wine runtime directory:

`Wine * Patched.app/Contents/Resources/wine`

The launcher also supports an optional `environment.sh` configuration file located at:

`Wine * Patched.app/Contents/Resources/environment.sh`

This file allows users to define additional environment variables that will be exported when launching Wine.

If `environment.sh` is not present, the launcher simply uses its default environment.

See [Environment Variables](environment-variables.md) for details on the default environment configuration.


## Installation

1. Download your desired package from the [Releases](https://github.com/phonzammi/macOS_Wine_builds/releases) page.
2. Extract the downloaded archive.
3. Move the extracted `Wine * Patched.app` bundle to your `/Applications` folder.
4. You're all set! You can now use it just like an official WineHQ macOS build.


## Dependencies

- [MacPorts](https://www.macports.org/)
- Libraries built locally

### Build dependencies
- bison
- flex
- gettext
- pkgconfig
- llvm-mingw
- Xcode
- GStreamer development
- DBus
- FreeType
- GnuTLS
- GSSAPI / Kerberos
- libinotify
- libpcap
- SDL2
- libusb

### Runtime dependencies
- FreeType
- GStreamer runtime
- GnuTLS
- GSSAPI / Kerberos
- DBus
- libinotify
- libpcap
- SDL2
- libusb


## Configure Options
```
--build=x86_64-apple-darwin \
--enable-archs=i386,x86_64 \
--disable-tests \
--without-alsa \
--without-capi \
--with-coreaudio \
--with-cups \
--with-ffmpeg \
--with-freetype \
--with-gettext \
--without-gettextpo \
--without-gphoto \
--with-gnutls \
--with-gstreamer \
--with-inotify \
--with-mingw=/path/to/llvm-mingw/bin/clang \
--without-netapi \
--with-opencl \
--without-opengl \
--without-oss \
--with-pcap \
--with-pcsclite \
--with-pthread \
--without-pulse \
--without-sane \
--with-sdl \
--without-udev \
--without-v4l2 \
--without-va \
--with-vulkan \
--without-wayland \
--without-x
```


## Gecko & Mono

`wine-gecko` and `wine-mono` are included in these packages as shared installations, avoiding per-prefix `.msi` installations and reducing Wine prefix size.

> [!CAUTION]
> My Antivirus says it's a VIRUS!!!\
> You need to contact your Antivirus/Anti-malware vendor to report these as false positives.\
> This started once wine moved to using *Mingw-gcc* to compile PE binaries.
> 
> __See the following examples:__
> - [CrossOver 19 and antivirus programs](https://www.codeweavers.com/support/forums/general/?t=27;msg=222870)
> - [Windows Defender detects Occamy.c trojan in steam proton 5.0 folder](https://github.com/ValveSoftware/Proton/issues/3593)
