The recommended method to install `ffmpeg-kit` in a `macOS` project is to use `Cocoapods`.
Adding `ffmpeg-kit` dependency to the project's `Podfile` and running `pod install` is enough to complete the installation.
`Cocoapods` will download necessary libraries and update the project files for you.

If `Cocoapods` is not available, or you don't want to use `Cocoapods` in your project, you can install `macOS` frameworks
using instructions below.

<br/>

**1.** Download a `macOS` framework package from [Releases](https://github.com/tanersener/ffmpeg-kit/releases) page.

- Note that `Main` releases publish `xcframework` packages and `LTS` releases publish `framework` packages

- `macOS` framework releases are files that include `-macos-` in their name, e.g., `ffmpeg-kit-min-4.4-macos-xcframework.zip`
<p>
<br/>

**2.** Extract the zip package to a temporary location and copy all frameworks (directories with `.xcframework` or `.framework` extension) into your project folder.

<img src="https://github.com/tanersener/ffmpeg-kit/blob/development/docs/assets/macos-framework/finder.png" width="492">
<p>
<br/>

**3.** Open your project in `Xcode` and drag & drop all frameworks from Finder's project folder into your project window inside `Xcode`.

<img src="https://github.com/tanersener/ffmpeg-kit/blob/development/docs/assets/ios-framework/project.png" width="280">

- Make sure that `Framework Search Path` for `PROJECT_DIR` is set to `recursive` in `Xcode`
- For `v4.5.1` and newer releases

    - Go to `Build Phases` -> `Embed Frameworks` and make sure that all `ffmpeg-kit` frameworks are listed there. Set destination to `Frameworks`, uncheck `Copy only when installing` and check `Code Sign On Copy` for all frameworks

    - Go to `Build Phases`, add a `Run Script` in the end and use this as shell source
        
        ```
        ${BUILT_PRODUCTS_DIR}/${FRAMEWORKS_FOLDER_PATH}/ffmpegkit.framework/Resources/strip-frameworks.sh
        ```

- For `v4.5` and older releases

    - Validate that `ffmpeg-kit` frameworks listed under `General` -> `Frameworks, Libraries and Embedded Content` are not marked as `Embed & Sign`. The correct setting for them is `Do Not Embed`
<p>
<br/>

**4.** Add `libbz2`, `libc++`, `libiconv`, `libz`, `AudioToolbox`, `AVKit`, `CoreAudio`, `CoreImage`, `CoreMedia`<sup>1</sup>, `OpenCL`, `VideoToolbox` and `Accelerate`<sup>2</sup> system libraries/frameworks to `Build Phases` -> `Link Binary With Libraries` section.

<sup>1</sup> - Required by `full` and `full-gpl` packages

<sup>2</sup> - Required when `rubberband` is enabled

<img src="https://github.com/tanersener/ffmpeg-kit/blob/development/docs/assets/macos-framework/system.png" width="362">