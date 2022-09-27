The following table shows how [react-native-ffmpeg](https://github.com/tanersener/react-native-ffmpeg) API methods can be migrated to `FFmpegKit`. 

Please note that `FFmpegKit` provides multiple methods for some of the `react-native-ffmpeg` functions.

<h3>1. RNFFmpeg</h3>

|        | FFmpegKit | FFmpegKitConfig | Session |
| :----: | :----: | :----: | :----: |
| execute | execute | ffmpegExecute |  |
| executeWithArguments | executeWithArguments | ffmpegExecute |  |
| executeAsync | executeAsync | asyncFFmpegExecute |  |
| executeAsyncWithArguments | executeWithArgumentsAsync | asyncFFmpegExecute |  |
| cancel | cancel |  |  |
| cancelExecution | cancel | | cancel |
| listExecutions | listSessions | getSessions<br/>getSession<br/>getSessionsByState |  |
| parseArguments |  | parseArguments |  |

<h3>2. RNFFprobe</h3>

|        | FFprobeKit | FFmpegKitConfig |
| :----: | :----: | :----: |
| execute |  execute | ffprobeExecute |
| executeWithArguments | executeWithArguments | ffprobeExecute |
| getMediaInformation | getMediaInformation | getMediaInformationExecute |

<h3>3. RNFFmpegConfig</h3>

|        | FFmpegKitConfig | Session | FFmpegSession | Packages |
| :----: | :----: | :----: | :----: | :----: |
| enableLogCallback | enableLogCallback |  |  |  |
| enableStatisticsCallback | enableStatisticsCallback |  |  |  |
| disableLogs | disableLogs |  |  |  |
| disableRedirection | disableRedirection |  |  |  |
| disableStatistics | disableStatistics |  |  |  |
| getExternalLibraries |  |  |  | getExternalLibraries |
| getFFmpegVersion | getFFmpegVersion |  |  |  |
| getLastCommandOutput | getLastSession<br/>getLastCompletedSession | getOutput<br/>getLogs<br/>getAllLogsAsString |  |  |
| getLastReceivedStatistics | getLastSession<br/>getLastCompletedSession |  | getLastReceivedStatistics<br/>getStatistics<br/>getAllStatistics |  |
| getLastReturnCode | getLastSession<br/>getLastCompletedSession | getReturnCode |  |  |
| getLogLevel | getLogLevel |  |  |  |
| getPackageName |  |  |  | getPackageName |
| getPlatform | getPlatform |  |  |  |
| registerNewFFmpegPipe | registerNewFFmpegPipe |  |  |  |
| resetStatistics |  |  |  |  |
| setEnvironmentVariable | setEnvironmentVariable |  |  |  |
| setFontconfigConfigurationPath | setFontconfigConfigurationPath |  |  |  |
| setFontDirectory | setFontDirectory<br/>setFontDirectoryList |  |  |  |
| setLogLevel | setLogLevel |  |  |  |
