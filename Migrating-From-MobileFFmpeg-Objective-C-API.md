The following table shows how `MobileFFmpeg` API methods can be migrated to `FFmpegKit`. 

Please note that `FFmpegKit` provides additional methods for the same `MobileFFmpeg` function.

<h3>1. MobileFFmpeg</h3>

|        | FFmpegKit | FFmpegKitConfig | Session |
| :----: | :----: | :----: | :----: |
| execute | execute | ffmpegExecute | |
| executeAsync | executeAsync | asyncFFmpegExecute | |
| executeWithArguments | executeWithArguments | ffmpegExecute | | 
| executeWithArgumentsAsync | executeWithArgumentsAsync | asyncFFmpegExecute | |
| cancel | cancel | | cancel |
| parseArguments | parseArguments | |
| argumentsToString | argumentsToString | |
| listExecutions | listSessions | getSessions<br/>getSession<br/>getSessionsByState |  |

<h3>2. MobileFFprobe</h3>

|        | FFprobeKit | FFmpegKitConfig |
| :----: | :----: | :----: |
| execute | execute<br/>executeAsync | ffprobeExecute |
| executeWithArguments | executeWithArguments<br/>executeWithArgumentsAsync | asyncFFprobeExecute |
| getMediaInformation | getMediaInformation<br/>getMediaInformationAsync | getMediaInformationExecute<br/>asyncGetMediaInformationExecute |
| getMediaInformationFromCommand | <sup>getMediaInformationFromCommand<br/>getMediaInformationFromCommandAsync</sup> | |

<h3>3. MobileFFmpegConfig</h3>

|        | FFmpegKitConfig | Session | FFmpegSession | Packages |
| :----: | :----: | :----: | :----: | :----: |
| enableRedirection | enableRedirection |  |  |
| disableRedirection | disableRedirection |  |  |
| getLogLevel | getLogLevel |  |  |
| setLogLevel | setLogLevel |  |  |
| logLevelToString | logLevelToString | |
| setLogDelegate | enableLogCallback |  |  |
| setStatisticsDelegate | enableStatisticsCallback |  |  |
| getLastReceivedStatistics | getLastSession<br/>getLastCompletedSession |  | getLastReceivedStatistics<br/>getStatistics<br/>getAllStatistics |
| resetStatistics |  |  |  |
| setFontconfigConfigurationPath | setFontconfigConfigurationPath |  |  |
| setFontDirectory | setFontDirectory<br/>setFontDirectoryList |  |  |
| getPackageName |  |  |  | getPackageName |
| getExternalLibraries |  |  |  | getExternalLibraries |
| registerNewFFmpegPipe | registerNewFFmpegPipe |  |  |
| closeFFmpegPipe | closeFFmpegPipe |  |  |
| getFFmpegVersion | getFFmpegVersion |  |  |
| getVersion | getVersion |  |  |
| getBuildDate | getBuildDate |  |  |
| getLastReturnCode | getLastSession<br/>getLastCompletedSession | getReturnCode |  |
| getLastCommandOutput | getLastSession<br/>getLastCompletedSession | getOutput<br/>getLogs<br/>getAllLogsAsString |  |
| ignoreSignal | ignoreSignal |  |  |