# FFmpeg for Windows x64

The [repacked ZIP](../ffmpeg.zip) contains ffmpeg.exe with SHA-256
`731855432c0555d076f616e4c40f70b633a485f0366e70a34266530867f08553`. These notes apply to this binary only.

The embedded version `N-124549-g1572784128-20260519` identifies this
[FFmpeg revision](https://github.com/FFmpeg/FFmpeg/tree/1572784128c18b9e50b1188e56fa42e3d1a763e8).
The [embedded configuration](configure.txt) includes `--enable-gpl` and
`--enable-version3`. The binary reports GPL version 3 or later.

- [FFmpeg licensing notes](LICENSE.md)
- [GPLv3](COPYING.GPLv3) and [GPLv2](COPYING.GPLv2)
- [LGPLv3](COPYING.LGPLv3) and [LGPLv2.1](COPYING.LGPLv2.1)

## Build evidence and limits

The executable timestamp of 2026-05-19 13:48:15 UTC falls within this
[Windows GPL build](https://github.com/BtbN/FFmpeg-Builds/actions/runs/26099225088/job/76762024528).
Its [build scripts](https://github.com/BtbN/FFmpeg-Builds/tree/7b5dc8c88b43af71a7284f7f8919d1e6b004ebc1/scripts.d)
identify the following candidate sources.

- [x265 notice](x265-COPYING) from [the pinned revision](https://api.bitbucket.org/2.0/repositories/multicoreware/x265_git/src/cfee9638c82b655c5887cedbdf1aa856f81b906a/COPYING). The binary contains the matching version `4.1+241-cfee9638`.
- [x264 notice](x264-COPYING) from [the pinned revision](https://code.videolan.org/videolan/x264/-/raw/0480cb05fa188d37ae87e8f4fd8f1aea3711f7ee/COPYING). The configuration enables x264. The exact x264 revision could not be confirmed from the executable.

The original build archive was unavailable for comparison. The timestamp and
version strings do not establish binary identity. Additional bundled components
and the complete corresponding sources still require verification.
