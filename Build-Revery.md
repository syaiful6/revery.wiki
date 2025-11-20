## MacOSx

Currently, this [Revery](https://github.com/syaiful6/revery) fork can only be compiled using Xcode 16.1. It fails to compile on newer versions like Xcode 16.4 because of a compatibility issue with the SKIA dependency and the newer version of Clang bundled with those Xcode releases.

If you want to build or contribute on macOS, you'll need to download an older version of Xcode. We recommend using version 16.1. You can get it from [Apple's Developer website](https://xcodereleases.com). Once downloaded, extract the file and place it in somewhere.

Then, you can switch to this older version of Xcode using the xcode-select command:

```bash
 sudo xcode-select -switch /path/to/Xcode16.1.app/Contents/Developer
```

After switching Xcode versions, you can proceed with the standard build process using esy. First, install the dependencies:

```bash
esy install
```

Then, build the project:

```bash
esy build
```