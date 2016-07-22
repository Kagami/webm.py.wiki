#### GOP

~~`ffmpeg -c:v libvpx-vp9` uses kf_max_dist=9999 (infinite) and kf_mode=auto by default which means if your source is mostly static, you will have only one keyframe for the entire video (vpxenc CLI tool [uses max keyframe interval of 5 seconds](https://chromium.googlesource.com/webm/libvpx/+/c77b1f5acd09852aff1ba09d7f371728a60634d7/vpxenc.c#1294) by default).~~
* Use `ffmpeg -loglevel debug` in encoding command to check the actual settings
* Passing gop_size (-g) from ffmpeg: [libvpxenc.c](https://git.videolan.org/?p=ffmpeg.git;a=blob;f=libavcodec/libvpxenc.c;h=c2408a51742135ae466f18db79ebf7467a28efad;hb=02001ada5cdd1d8b884141134ceb5c8607fa05f7#l458)
* ~~Default values of kf_max_dist and kf_mode: [vp9_cx_iface.c](https://chromium.googlesource.com/webm/libvpx/+/c77b1f5acd09852aff1ba09d7f371728a60634d7/vp9/vp9_cx_iface.c#1486)~~
* [Docs on vpxenc CLI tool](http://www.webmproject.org/docs/encoder-parameters/#4-key-frame-spacing)
* [Slides on VP9](http://files.meetup.com/9842252/Overview-VP9.pdf), page 36

**UPDATE:** libvpx 1.6.0 now uses kf_max_dist=128 by default. See: [\[1\]](http://permalink.gmane.org/gmane.comp.multimedia.webm.devel/2587), [\[2\]](https://chromium.googlesource.com/webm/libvpx/+/14828e756f92175c1a3c097c1048c01bbfba43a9%5E!/)

#### frame-parallel, tile-columns

Read [this thread](http://comments.gmane.org/gmane.comp.multimedia.webm.devel/1937). Summary: `-frame-parallel` should be disabled since libvpx 1.4.0. Its multithreading capabilities were removed and has a worse impact on output quality than tile-columns, resulting in it becoming effectively decrepit. `-tile-columns` slightly affects output quality but it's the only mechanism in VP9 to provide multithread encoding and decoding.

#### threads

`-threads` [set to 0 by default](#defaults) with FFmpeg, and so encoder uses only single thread even with VP8/tile-columns in VP9 because it can't auto-detect the amount of threads on the system. You need to manually raise its value.

#### static-thresh, aq-mode

* `-static-thresh` might help if your video is mostly static: [\[1\]](http://www.webmproject.org/docs/encoder-parameters/#8-video-conferencing), [\[2\]](https://chromium.googlesource.com/webm/libvpx/+/d36852b702e6726db57cabe19e47d9aaa18c3ecb)
* `-aq-mode` might give an improvement in psychovisual quality for some content: [\[1\]](http://comments.gmane.org/gmane.comp.multimedia.webm.devel/2404), [\[2\]](http://www.webmproject.org/docs/webm-sdk/group__vp8__encoder.html#gga6deae3d561c838952552c3d3756322eca375af288e2d7fa169cbfef4ba586c1d2)

#### Profiles, transparency

* Current state of VP9 profiles in libvpx: [\[1\]](https://chromium.googlesource.com/webm/libvpx/+/5926e7c0e8b3822e50b0a85ff7d59bc75b7ac4ee), [\[2\]](https://chromium.googlesource.com/webm/libvpx/+/c77b1f5acd09852aff1ba09d7f371728a60634d7/vp9/common/vp9_enums.h#28); summary: no alpha, support for different chroma subsamplings, support for higher bit depths, but some players/devices/decoders may lack support e.g. Chrome-based browsers (Firefox 38 on Windows seems to be able to play higher chroma subsamplings with minimal errors; see also [bug 1215089](https://bugzilla.mozilla.org/show_bug.cgi?id=1215089))
* Current state of VP8 alpha: [\[1\]](https://ffmpeg.org/pipermail/ffmpeg-user/2014-January/019283.html), [\[2\]](http://wiki.webmproject.org/alpha-channel); summary: you can encode video with alpha channel with libvpx (`-pix_fmt +yuva420p`) but only Chrome can recognize it, other players/browsers will ignore it

#### Defaults

These are the defaults when using ffmpeg with libvpx-vp9 1.6.0:
* profile=0
* threads=0
* quality=good (deadline=1000000)
* cpu-used=1 (-cpu-used = -speed)
* frame-parallel=1
* tile-columns=6
* auto-alt-ref=1
* lag-in-frames=25
* aq-mode=0
* kf_max_dist=128 (-g)

References: FFmpeg: [libvpxenc.c](https://git.videolan.org/?p=ffmpeg.git;a=blob;f=libavcodec/libvpxenc.c;h=c2408a51742135ae466f18db79ebf7467a28efad;hb=02001ada5cdd1d8b884141134ceb5c8607fa05f7#l876), libvpx: [\[1\]](https://chromium.googlesource.com/webm/libvpx/+/v1.6.0/vp9/vp9_cx_iface.c#55), [\[2\]](https://chromium.googlesource.com/webm/libvpx/+/v1.6.0/vp9/vp9_cx_iface.c#1565).

#### Other

* [Documentation on vpxenc CLI](http://www.webmproject.org/docs/encoder-parameters/), examples of VP8 encoding parameters
* [Documentation on codec control options](http://www.webmproject.org/docs/webm-sdk/group__vp8__encoder.html#ga6deae3d561c838952552c3d3756322ec)
* [Documentation on token-parts](http://www.webmproject.org/docs/encoder-parameters/#6-multi-threaded-encode-and-decode), [set to log2(-slices)](https://git.videolan.org/?p=ffmpeg.git;a=blob;f=libavcodec/libvpxenc.c;h=c2408a51742135ae466f18db79ebf7467a28efad;hb=b410c69fb66688f3e7c8bb40aca201079b206bd9#l531) from FFmpeg, [0 by default](https://chromium.googlesource.com/webm/libvpx/+/c77b1f5acd09852aff1ba09d7f371728a60634d7/vp8/vp8_cx_iface.c#59) (VP8 only)