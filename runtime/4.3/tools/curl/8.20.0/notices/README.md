# curl 8.20.0 for Windows x64

The [repacked ZIP](../curl.zip) contains curl.exe with SHA-256
`7e0596c63d675d9089a3947783982037a2fe7993f0bb564bf668b52e2dd5aa9c`.

The table links to source archives verified against the [curl-for-win 8.20.0_2 build inputs](https://github.com/curl/curl-for-win/blob/6b0b0e5811f20f6c3940d850faa28c42940726e3/_versions.sh).
The local notice files retain the bytes from those archives.

The executable reports curl 8.20.0, LibreSSL 4.3.1, brotli 1.2.0, zstd 1.5.7,
libpsl 0.21.5, libssh2 1.11.1, nghttp2 1.69.0, ngtcp2 1.22.1 and nghttp3 1.15.0.
It reports zlib compatibility as `1.3.1.zlib-ng`. The zlib-ng version below
comes from the build inputs. The original Windows ZIP was unavailable for comparison,
so the exact packaging revision remains unconfirmed.

| Source archive | Notices | Source SHA-256 |
| --- | --- | --- |
| [brotli 1.2.0](https://github.com/google/brotli/archive/v1.2.0.tar.gz) | [LICENSE](brotli-LICENSE.txt) | `816c96e8e8f193b40151dad7e8ff37b1221d019dbcb9c35cd3fadbfe6477dfec` |
| [curl 8.20.0](https://curl.se/download/curl-8.20.0.tar.xz) | [COPYING](curl-COPYING.txt) | `63fe2dc148ba0ceae89922ef838f7e5c946272c2e78b7c59fab4b79d3ce2b896` |
| [libpsl 0.21.5](https://github.com/rockdaboot/libpsl/releases/download/0.21.5/libpsl-0.21.5.tar.gz) | [COPYING](libpsl-COPYING.txt), [LICENSE](libpsl-LICENSE.txt), [src/LICENSE.chromium](libpsl-src-LICENSE.chromium.txt) | `1dcc9ceae8b128f3c0b3f654decd0e1e891afc6ff81098f227ef260449dae208` |
| [libressl 4.3.1](https://ftp.openbsd.org/pub/OpenBSD/LibreSSL/libressl-4.3.1.tar.gz) | [COPYING](libressl-COPYING.txt) | `c2db42ace14e7d5419826fab35a742ec6e4d12725a051a51d0cea3c10ba0fa50` |
| [libssh2 1.11.1](https://libssh2.org/download/libssh2-1.11.1.tar.xz) | [COPYING](libssh2-COPYING.txt) | `9954cb54c4f548198a7cbebad248bdc87dd64bd26185708a294b2b50771e3769` |
| [nghttp2 1.69.0](https://github.com/nghttp2/nghttp2/releases/download/v1.69.0/nghttp2-1.69.0.tar.xz) | [COPYING](nghttp2-COPYING.txt) | `1fb324b6ec2c56f6bde0658f4139ffd8209fa9e77ce98fd7a5f63af8d0e508ad` |
| [nghttp3 1.15.0](https://github.com/ngtcp2/nghttp3/releases/download/v1.15.0/nghttp3-1.15.0.tar.xz) | [COPYING](nghttp3-COPYING.txt), [lib/sfparse/COPYING](nghttp3-lib-sfparse-COPYING.txt) | `6da0cd06b428d32a54c58137838505d9dc0371a900bb8070a46b29e1ceaf2e0f` |
| [ngtcp2 1.22.1](https://github.com/ngtcp2/ngtcp2/releases/download/v1.22.1/ngtcp2-1.22.1.tar.xz) | [COPYING](ngtcp2-COPYING.txt) | `dfd2c68bd64b89847c611425b9487105c46e8447b5c21e6aeb00642c8fbe2ca8` |
| [zlib-ng 2.3.3](https://github.com/zlib-ng/zlib-ng/archive/refs/tags/2.3.3.tar.gz) | [LICENSE.md](zlib-ng-LICENSE.md.txt) | `f9c65aa9c852eb8255b636fd9f07ce1c406f061ec19a2e7d508b318ca0c907d1` |
| [zstd 1.5.7](https://github.com/facebook/zstd/releases/download/v1.5.7/zstd-1.5.7.tar.gz) | [COPYING](zstd-COPYING.txt), [LICENSE](zstd-LICENSE.txt) | `eb33e51f49a15e023950cd7825ca74a4a2b43db8354825ac24fc1b7ee09e6fa3` |
