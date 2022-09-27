Current releases of `FFmpegKit` do not publish universal binaries. `v4.5.LTS` was the last release that published `macOS` universal binaries of all packages. You can import them into your project using instructions below. 

<br/>

**1.** Download a `macOS` universal binary package from [Releases](https://github.com/tanersener/ffmpeg-kit/releases) page and extract it.

- `macOS` universal binary packages are files ending with `macos-static-universal` postfix, e.g., `ffmpeg-kit-min-4.4.LTS-macos-static-universal.zip`

<br/>

**2.** Drag & drop extracted `ffmpeg-kit-macos-<package-name>-universal` folder to your project root in `Xcode`.

<img src="https://github.com/tanersener/ffmpeg-kit/blob/development/docs/assets/macos-universal/finder.png" width="328">
<p>
<br/>

**3.** If `ffmpeg-kit-macos-<package-name>-universal` folder is not copied to your project directory (outside `Xcode`), copy it manually.

<img src="https://github.com/tanersener/ffmpeg-kit/blob/development/docs/assets/macos-universal/project.png" width="328">
<p>
<br/>

**4.** Add `$(PROJECT_DIR)/ffmpeg-kit-macos-<package-name>-universal/include` to `Build Settings` -> `Header Search Paths`.

<br/>

**5.** Add `$(PROJECT_DIR)/ffmpeg-kit-macos-<package-name>-universal/lib` to `Build Settings` -> `Library Search Paths`.

<br/>

**6.** Import library headers without any prefix.

```
#import <FFmpegKit.h>
#import <FFprobeKit.h>
#import <FFmpegKitConfig.h>
```

<br/>

**7.** Add all shared/static libraries under `ffmpeg-kit-macos-<package-name>-universal/lib` to `Build Phases` -> `Link Binary With Libraries` section.

<img src="https://github.com/tanersener/ffmpeg-kit/blob/development/docs/assets/tvos-universal/library.png" width="492">
<p>
<br/>

**8.** Add `libbz2`, `libc++`, `libiconv`, `libz`, `AudioToolbox`, `AVKit`, `CoreAudio`, `CoreImage`, `CoreMedia`<sup>1</sup>, `OpenCL`, `VideoToolbox` and `Accelerate`<sup>2</sup> system libraries/frameworks to `Build Phases` -> `Link Binary With Libraries` section.

<sup>1</sup> - Required by `full` and `full-gpl` packages

<sup>2</sup> - Required when `rubberband` is enabled

<img src="https://github.com/tanersener/ffmpeg-kit/blob/development/docs/assets/macos-framework/system.png" width="362">