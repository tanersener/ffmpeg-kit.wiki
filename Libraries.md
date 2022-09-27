The following table shows the types of the libraries created by `FFmpegKit` build scripts and published in the `FFmpegKit` releases.

Notes:
1. On `Apple` platforms, the primary bundle format is `xcframeworks`/`frameworks`. Library types listed below are used to create them
2. On `Linux`, `FFmpeg` is linked with two types of External Libraries. First, with static external libraries that are downloaded and built by `FFmpegKit` build scripts. And secondly, with shared external libraries that are installed manually on the host system. The table below shows only the former
3. Supplementary Libraries are libraries that are required to build External Libraries

<table role="table">
<thead>
<tr>
<th align="center"></th>
<th align="center" colspan="2">FFmpegKit</th>
<th align="center" colspan="2">FFmpeg</th>
<th align="center">External Libraries</th>
<th align="center">Supplementary Libraries</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Android</td>
<td align="center" colspan="2">shared (.so)</td>
<td align="center" colspan="2">shared (.so)</td>
<td align="center">static (.a)</td>
<td align="center">static (.a)</td>
</tr>
<tr>
<td align="center" rowspan="2">Apple<br>(iOS, macOS, tvOS)</td>
<td align="center">&gt;= v4.5.1</td>
<td align="center">shared (.dylib)</td>
<td align="center">&gt;= v4.5.1</td>
<td align="center">shared (.dylib)</td>
<td align="center" rowspan="2">static (.a)</td>
<td align="center" rowspan="2">static (.a)</td>
</tr>
<tr>
<td align="center">&lt; v4.5.1</td>
<td align="center">static (.a)</td>
<td align="center">&lt; v4.5.1</td>
<td align="center">static (.a)</td>
</tr>
<tr>
<td align="center">Linux</td>
<td align="center" colspan="2">shared (.so)</td>
<td align="center" colspan="2">shared (.so)</td>
<td align="center">static (.a)</td>
<td align="center">static (.a)</td>
</tr>
</tbody>
</table>

<br/>

Below you can see how they are linked.

<table role="table">
<thead>
<tr>
<th align="center"></th>
<th align="center" colspan="2">FFmpegKit</th>
<th align="center" colspan="2">FFmpeg</th>
<th align="center">External Libraries</th>
<th align="center">External Libraries On The Host</th>
<th align="center">Supplementary Libraries</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Android</td>
<td align="center" colspan="2">Dynamically linked to FFmpeg</td>
<td align="center" colspan="2">Statically linked to External Libraries</td>
<td align="center">Statically linked to Supplementary Libraries</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center" rowspan="2">Apple<br>(iOS, macOS, tvOS)</td>
<td align="center">&gt;= v4.5.1</td>
<td align="center">Dynamically linked to FFmpeg</td>
<td align="center">&gt;= v4.5.1</td>
<td align="center">Dynamically linked to External Libraries</td>
<td align="center" rowspan="2">Statically linked to Supplementary Libraries</td>
<td align="center" rowspan="2">-</td>
<td align="center" rowspan="2">-</td>
</tr>
<tr>
<td align="center" style="white-space:nowrap">&lt; v4.5.1</td>
<td align="center">Statically linked to FFmpeg</td>
<td align="center" style="white-space:nowrap">&lt; v4.5.1</td>
<td align="center">Statically linked to External Libraries</td>
</tr>
<tr>
<td align="center" rowspan="2">Linux</td>
<td align="center" colspan="2" rowspan="2">Dynamically linked to FFmpeg</td>
<td align="center" colspan="2">Statically linked to External Libraries</td>
<td align="center" rowspan="2">Statically linked to Supplementary Libraries</td>
<td align="center" rowspan="2">-</td>
<td align="center" rowspan="2">-</td>
</tr>
<tr>
<td align="center" colspan="2">Dynamically linked to External Libraries on the Host</td>
</tr>
</tbody>
</table>

<br>

And, the following table shows the library files included in `FFmpegKit` bundles.

Notice that when `FFmpeg` is built as shared libraries, External and Supplementary Libraries are not put inside the bundles. Because, on all platforms except Linux, they are statically linked and their object code is already inside the `FFmpeg` libraries. And, on Linux, the source code of libraries that are statically linked is already inside `FFmpeg` libraries. And the ones that are dynamically linked are installed manually. Thus, we do not include them in `FFmpegKit` bundles on `Linux`.

<table role="table">
<thead>
<tr>
<th align="center"></th>
<th align="center">FFmpegKit</th>
<th align="center">FFmpeg</th>
<th align="center" colspan="2">External Libraries</th>
<th align="center" colspan="2">Supplementary Libraries</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Android</td>
<td align="center">x</td>
<td align="center">x</td>
<td align="center" colspan="2">-</td>
<td align="center" colspan="2">-</td>
</tr>
<tr>
<td align="center" rowspan="2">Apple<br>(iOS, macOS, tvOS)</td>
<td align="center" rowspan="2">x</td>
<td align="center" rowspan="2">x</td>
<td align="center">&gt;= v4.5.1</td>
<td align="center">-</td>
<td align="center">&gt;= v4.5.1</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">&lt; v4.5.1</td>
<td align="center">x</td>
<td align="center">&lt; v4.5.1</td>
<td align="center">x</td>
</tr>
<tr>
<td align="center">Linux</td>
<td align="center">x</td>
<td align="center">x</td>
<td align="center" colspan="2">-</td>
<td align="center" colspan="2">-</td>
</tr>
</tbody>
</table>