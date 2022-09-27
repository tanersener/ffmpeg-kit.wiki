The following table shows how `MobileFFmpeg` API methods can be migrated to `FFmpegKit`. 

Please note that `FFmpegKit` provides additional methods for the same `MobileFFmpeg` function.

<h3>1. FFmpeg</h3>

|        | FFmpegKit | FFmpegKitConfig | Session |
| :----: | :----: | :----: | :----: |
| execute | execute | ffmpegExecute |  |
| executeAsync | executeAsync | asyncFFmpegExecute | |
| cancel | cancel | | cancel |
| listExecutions | listSessions | getSessions<br/>getSession<br/>getSessionsByState |  |

<h3>2. FFprobe</h3>

|        | FFprobeKit | FFmpegKitConfig |
| :----: | :----: | :----: |
| execute | execute | ffprobeExecute |
| executeAsync | executeAsync | asyncFFprobeExecute |
| getMediaInformation | getMediaInformation<br/>getMediaInformationAsync | getMediaInformationExecute<br/>asyncGetMediaInformationExecute |
| getMediaInformationFromCommand | <sup>getMediaInformationFromCommand<br/>getMediaInformationFromCommandAsync</sup> | |

<h3>3. Config</h3>

|        | FFmpegKitConfig | Session | FFmpegSession |
| :----: | :----: | :----: | :----: |
| enableRedirection | enableRedirection |  |  |
| disableRedirection | disableRedirection |  |  |
| getLogLevel | getLogLevel |  |  |
| setLogLevel | setLogLevel |  |  |
| enableLogCallback | enableLogCallback |  |  |
| enableStatisticsCallback | enableStatisticsCallback |  |  |
| getLastReceivedStatistics | getLastSession<br/>getLastCompletedSession |  | getLastReceivedStatistics<br/>getStatistics<br/>getAllStatistics |
| resetStatistics |  |  |  |
| setFontconfigConfigurationPath | setFontconfigConfigurationPath |  |  |
| setFontDirectory | setFontDirectory<br/>setFontDirectoryList |  |  |
| getPackageName |  |  |  |
| getExternalLibraries |  |  |  |
| registerNewFFmpegPipe | registerNewFFmpegPipe |  |  |
| closeFFmpegPipe | closeFFmpegPipe |  |  |
| getSupportedCameraIds | getSupportedCameraIds |  |  |
| getFFmpegVersion | getFFmpegVersion |  |  |
| getVersion | getVersion |  |  |
| isLTSBuild | isLTSBuild |  |  |
| getBuildDate | getBuildDate |  |  |
| getLastReturnCode | getLastSession<br/>getLastCompletedSession | getReturnCode |  |
| getLastCommandOutput | getLastSession<br/>getLastCompletedSession | getOutput<br/>getLogs<br/>getAllLogsAsString |  |
| printLastCommandOutput |  |  |  |
| setEnvironmentVariable | setEnvironmentVariable |  |  |
| ignoreSignal | ignoreSignal |  |  |