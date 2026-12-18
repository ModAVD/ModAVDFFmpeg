# ModAVDFFmpeg

ModAVD 新引擎（Windows）静态链接的 FFmpeg 8.0 的对应源码。这一版 FFmpeg 按 GPL 编译（启用了 x264），这里提供它的源码。

源码放在 Release `v8.0` 的附件里：

- `ffmpeg-8.0.tar.xz`：ffmpeg.org 官方原包，原样未改。附官方签名 `ffmpeg-8.0.tar.xz.asc` 和签名公钥 `ffmpeg-devel.asc`。
- `ffmpeg-android-f01277b7.tar.gz`：AOSP `platform/external/ffmpeg` 提交 `f01277b7d77e104c56c2586380007fe839eed888` 的完整源码树。新引擎实际用的是这棵树，它在官方 8.0 上带了 Android 的改动和各平台的配置。
- 校验和见附件 `SHA256SUMS.txt`。

---

Corresponding source for FFmpeg 8.0, which the ModAVD new engine (Windows) links statically. This FFmpeg build is configured under the GPL (x264 enabled); this repository provides its source.

The source is attached to Release `v8.0`:

- `ffmpeg-8.0.tar.xz`: the official ffmpeg.org release archive, unmodified, with the official signature `ffmpeg-8.0.tar.xz.asc` and the signing key `ffmpeg-devel.asc`.
- `ffmpeg-android-f01277b7.tar.gz`: the full AOSP `platform/external/ffmpeg` tree at commit `f01277b7d77e104c56c2586380007fe839eed888`. This is the tree the new engine is built from; it carries Android's changes and per-platform configuration on top of 8.0.
- Checksums are in the attached `SHA256SUMS.txt`.
