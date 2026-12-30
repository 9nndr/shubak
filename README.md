# Shubak

Run Windows programs on an Android phone: ARM64 natively, x64 and 32-bit x86 with Windows' own translator.

Shubak is a changed version of [PocketNT](https://github.com/everettjf/PocketNT) (GPL-3.0). The kernel, the drivers,
the shell and the app are the original project's work; this fork changes one thing and says so where the license asks:
**it installs any Windows image for Arm, of any version and edition**, not only the one Windows 11 the original accepts.

What is different here:

- **Setup takes any Windows for Arm.** An `.esd`, `.wim` or `.iso` file of any build and any edition: Windows 11 24H2,
  25H2, 26H2, Windows 10, Insider builds, Home, Pro, Enterprise. The original app knew one file per language, by its exact
  size and SHA-256, and refused everything else. This one reads the editions out of the image itself (`pntsetup list`) and
  installs the Professional edition if there is one, else the first Windows for Arm it finds. A file the app does not know
  cannot be checked byte for byte, so it is not: the editions inside it are the check.
- **A Windows for Intel or AMD is refused with the reason.** PocketNT's kernel is ARM64 code and loads ARM64 Windows'
  own DLLs; the translator for x64 and x86 programs (Prism) is part of Windows for Arm, not of this app. A phone cannot
  run an x64 Windows image, so Setup says that instead of installing something that will not start.
- The name, the application ID (`com.shubak.app`) and the icon are this version's own, as the license's additional terms
  require, and *Update* and *Report a problem* lead to this repository.
- Update checks are off: every build here is signed with a key made for that build, so a newer one cannot install over
  an older one. Download a new build and install it after removing the old one.

What has been tested: Windows 11 Pro 26H2 (build 26300) for Arm, English and Arabic, on a Pixel 10 Pro, by the original
project. Other versions are what this fork makes possible, not what it has proven. Expect a Windows that is older or
newer than 26H2 to start and to have parts that do not work yet: the kernel reads the system call numbers out of the
DLLs at start, so it is not tied to one build, but nothing else in it has been tried against another.

## Install

You need an arm64 phone or tablet with Android 10 or later, about 14 GB of free space, and a license for the Windows you
install. No computer, no root.

1. Download the APK from the [releases](https://github.com/9nndr/shubak/releases) and open it on the phone.
2. Choose the language of Windows, one of 19, and accept Microsoft's terms.
3. Tap *Download and install* to get Windows 11 Pro 26H2 for Arm from Microsoft's server (6.4 GB), or *Choose file* and
   give Setup any Windows image for Arm you already have.

Windows is not part of this app and is not in this repository: Setup downloads it from Microsoft, or reads the file you
give it. Microsoft's license terms apply to it.

## Documentation

- [Install](docs/install.md) and [use](docs/use.md)
- [The Windows image](docs/windows-image.md): where to get one, which files work, and what this fork accepts
- [Architecture](docs/architecture.md), [development](docs/development.md), [roadmap](docs/roadmap.md)
- [Programs that work](docs/programs.md), [hardware reporting](docs/hardware.md)
- [Changelog](CHANGELOG.md): the original project's, up to 0.3.3

## Building

`scripts/build_apk.sh` builds the APK with aapt2, javac, d8 and apksigner: the Android SDK with build-tools 36 and
platform 36, the NDK, and zig for the shell and the drivers. `.github/workflows/build.yml` does the same on GitHub, and
the APK is in the run's artifacts. It is signed with a debug key made in the run.

## License

[GPL-3.0](LICENSE), with [additional terms](ADDITIONAL-TERMS.md) for the original project's name and icon. This version
is published under its own name and icon and its own application ID, as those terms require, and the changes are
described above. Windows and the programs you run have their own licenses. Not affiliated with or endorsed by Microsoft
or Google.

Shubak is not affiliated with or endorsed by the PocketNT project; it is a fork of it, and thanks are due to its author.
