All notable changes to this project will be documented in this file.

## [development](https://github.com/tanersener/ffmpeg-kit/tree/development)

## [React Native v4.5.2](https://github.com/tanersener/ffmpeg-kit/releases/tag/react.native.v4.5.2) - 25-05-2022
- Based on `FFmpegKit` native `v4.5.1` releases
- Includes `FFmpeg v4.5-dev-3393`
- API Changes
  - Implements `uninit()` method to clean up platform specific resources e.g. thread pools before application termination
- Fixes issues [#311](https://github.com/tanersener/ffmpeg-kit/issues/311) and [#397](https://github.com/tanersener/ffmpeg-kit/issues/397)

## [v4.5.1](https://github.com/tanersener/ffmpeg-kit/releases/tag/v4.5.1) - 30-12-2021
- Includes `FFmpeg v4.5-dev-3393`
- Switches to shared/dynamic libraries on Apple platforms (`ios`, `macos`, `tvos`)
  - Drops support for building static (.a) libraries
  - Drops support for building universal (fat) binaries
- Increases the minimum SDK version of LTS releases for Apple platforms
  - Minimum `iOS` SDK is set to `10`, previously `9.3`
  - Minimum `macOS` SDK is set to `10.12`, previously `10.11`
  - Minimum `tvOS` SDK is set to `10.0`, previously `9.2`
- API Changes
  - Replaces `ExecuteCallback` with session specific `CompleteCallback` types (`FFmpegSessionCompleteCallback`, `FFprobeSessionCompleteCallback`, `MediaInformationSessionCompleteCallback`)
  - Implements `execute()` methods on React Native and Flutter
  - `execute()` methods that accept `String[]` are renamed as `executeWithArguments()` on `Android`
  - `saf` protocol urls created by `FFmpegKit.getSafParameter` methods are no longer single-use. They can be re-used multiple times
  - New `FFmpegKit.getSafParameter` method that allows providing a custom open mode
  - Implements chapters in `MediaInformation` class
- Adds support for `zimg` library (enables `zscale` filter)
- Enables 10bit pixel formats in `x265`
- Uses the new versions of `fontconfig`, `freetype`, `fribidi`, `kvazaar`, `libvpx` and `x264`
- Fixes issues [#28](https://github.com/tanersener/ffmpeg-kit/issues/28), 
[#152](https://github.com/tanersener/ffmpeg-kit/issues/152), 
[#167](https://github.com/tanersener/ffmpeg-kit/issues/167), 
[#171](https://github.com/tanersener/ffmpeg-kit/issues/171), 
[#174](https://github.com/tanersener/ffmpeg-kit/issues/174), 
[#187](https://github.com/tanersener/ffmpeg-kit/issues/187), 
[#192](https://github.com/tanersener/ffmpeg-kit/issues/192), 
[#196](https://github.com/tanersener/ffmpeg-kit/issues/196), 
[#197](https://github.com/tanersener/ffmpeg-kit/issues/197),
[#199](https://github.com/tanersener/ffmpeg-kit/issues/199), 
[#205](https://github.com/tanersener/ffmpeg-kit/issues/205),
[#209](https://github.com/tanersener/ffmpeg-kit/issues/209), 
[#221](https://github.com/tanersener/ffmpeg-kit/issues/221), 
[#224](https://github.com/tanersener/ffmpeg-kit/issues/224) and 
[#241](https://github.com/tanersener/ffmpeg-kit/issues/241)
- `v4.5.1-1` is released on `Android` to address [#292](https://github.com/tanersener/ffmpeg-kit/issues/292) (on `01-01-2022`)
- `v4.5.1` is patched on `iOS`, `macOS` and `tvOS` to address [#316](https://github.com/tanersener/ffmpeg-kit/issues/316) (on `14-01-2022`)

## [v4.5](https://github.com/tanersener/ffmpeg-kit/releases/tag/v4.5) - 18-09-2021
- Includes `FFmpeg v4.5-dev-2008`
- Adds support for `React Native` (on `01-10-2021`)
- Adds support for `Flutter` (on `06-10-2021`)
- Implements `saf` and `fd` protocols on `Android` to address unhandled `Storage Access Framework (SAF)` use cases
- Drops `VideoToolbox` support from LTS releases of `iOS` since updated `VideoToolbox` implementation requires `iOS` SDK 11.0
- Embeds external library licenses in Android archives (.aar files)
- Uses the new versions of `dav1d`, `freetype`, `libogg`, `libvpx`, `libwebp`, `libxml2`, `snappy` and `x264`
- Fixes issues [#11](https://github.com/tanersener/ffmpeg-kit/issues/11), 
[#12](https://github.com/tanersener/ffmpeg-kit/issues/12), 
[#14](https://github.com/tanersener/ffmpeg-kit/issues/14), 
[#23](https://github.com/tanersener/ffmpeg-kit/issues/23), 
[#33](https://github.com/tanersener/ffmpeg-kit/issues/33), 
[#35](https://github.com/tanersener/ffmpeg-kit/issues/35), 
[#39](https://github.com/tanersener/ffmpeg-kit/issues/39), 
[#72](https://github.com/tanersener/ffmpeg-kit/issues/72), 
[#85](https://github.com/tanersener/ffmpeg-kit/issues/85), 
[#93](https://github.com/tanersener/ffmpeg-kit/issues/93), 
[#129](https://github.com/tanersener/ffmpeg-kit/issues/129), 
[#139](https://github.com/tanersener/ffmpeg-kit/issues/139) and 
[#144](https://github.com/tanersener/ffmpeg-kit/issues/144)

## [v4.4](https://github.com/tanersener/ffmpeg-kit/releases/tag/v4.4) - 03-03-2021
- Includes `FFmpeg v4.4-dev-3015`
- Introduces support for `macOS` platform
- Adds support for `arm64-mac-catalyst` and `arm64-simulator` architectures on `iOS`
- Adds support for `arm64-simulator` architecture on `tvOS`
- Implements the `Session` concept. Creates a new session for each command execution. A session can be used to access all information about the execution
- Replaces delegates with blocks on `Objective-C` API
- Supports concurrent execution of `FFprobe` commands
- Adds helper methods to transform `Storage Access Framework (SAF)` Uris into paths that can be used within `FFmpegKit`
- Stops using the deprecated `AsyncTask` classes on `Android`
- Adds session specific `log` and `statistics` callbacks
- Implements session history
- Supports global and session specific log redirection strategies
- Defines global `execute` callback for async operations
- Drops support for `wavpack` external library and adds support for `dav1d`
- Builds `libass` with `harfbuzz`
- Uses the new versions of `cpu_features`, `expat`, `fontconfig`, `fribidi`, `libass`, `libjpeg-turbo`, `libsndfile`, `libvpx`, `nettle` and `x264`
- Fixes `FFmpegKit` issues [#1](https://github.com/tanersener/ffmpeg-kit/issues/1),
[#2](https://github.com/tanersener/ffmpeg-kit/issues/2) and 
[#5](https://github.com/tanersener/ffmpeg-kit/issues/5)
- Fixes `MobileFFmpeg` issues [#499](https://github.com/tanersener/mobile-ffmpeg/issues/499),
[#516](https://github.com/tanersener/mobile-ffmpeg/issues/516),
[#520](https://github.com/tanersener/mobile-ffmpeg/issues/520),
[#597](https://github.com/tanersener/mobile-ffmpeg/issues/597),
[#618](https://github.com/tanersener/mobile-ffmpeg/issues/618),
[#634](https://github.com/tanersener/mobile-ffmpeg/issues/634),
[#637](https://github.com/tanersener/mobile-ffmpeg/issues/637),
[#671](https://github.com/tanersener/mobile-ffmpeg/issues/671) and 
[#674](https://github.com/tanersener/mobile-ffmpeg/issues/674)