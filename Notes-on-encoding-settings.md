#### GOP

`ffmpeg -c:v libvpx-vp9` would use kf_mode=audo and kf_max_dist=9999 (infinite) by default which means if you source is mostly static, you will have only one keyframe for the entire video.
* use `ffmpeg -loglevel debug` in encoding command to check the actual settings
* passing gop_size (-g) from ffmpeg: [libvpxenc.c](https://git.videolan.org/?p=ffmpeg.git;a=blob;f=libavcodec/libvpxenc.c;h=c2408a51742135ae466f18db79ebf7467a28efad;hb=02001ada5cdd1d8b884141134ceb5c8607fa05f7#l456)
* default values of kf_max_dist and kf_mode: [vp9_cx_iface.c](https://chromium.googlesource.com/webm/libvpx/+/c77b1f5acd09852aff1ba09d7f371728a60634d7/vp9/vp9_cx_iface.c#1486)
* [docs on vpxenc CLI tool](http://www.webmproject.org/docs/encoder-parameters/#4-key-frame-spacing)
* [slides on VP9](http://files.meetup.com/9842252/Overview-VP9.pdf), page 36

#### frame-parallel, tile-columns

Read [this thread](http://comments.gmane.org/gmane.comp.multimedia.webm.devel/1937). Summary: frame-parallel should be disabled since libvpx 1.4.0, tile-columns migth slightly affect output quality but it's the only mechanism to provide multithread encoding.

#### static-thresh, aq-mode

* static-thresh might help if your video is mostly static: [\[1\]](http://www.webmproject.org/docs/encoder-parameters/#8-video-conferencing), [\[2\]](https://chromium.googlesource.com/webm/libvpx/+/d36852b702e6726db57cabe19e47d9aaa18c3ecb)
* aq-mode might give an improvement in psychovisual quality for some content: [\[1\]](http://comments.gmane.org/gmane.comp.multimedia.webm.devel/2404), [\[2\]](http://www.webmproject.org/docs/webm-sdk/group__vp8__encoder.html#gga6deae3d561c838952552c3d3756322eca375af288e2d7fa169cbfef4ba586c1d2)

#### Defaults

These are the defaults when using ffmpeg with libvpx 1.4.0:
* g_threads=0
* quality=good (deadline=1000000)
* cpu-used=1 (-cpu-used = -speed)
* frame-parallel=1
* tile-columns=6
* auto-alt-ref=1
* lag-in-frames=15
* aq-mode=0
* kf_max_dist=9999 (-g)

Reference:
* FFmpeg: [libvpxen.c](https://git.videolan.org/?p=ffmpeg.git;a=blob;f=libavcodec/libvpxenc.c;h=c2408a51742135ae466f18db79ebf7467a28efad;hb=02001ada5cdd1d8b884141134ceb5c8607fa05f7#l876)
* libvpx: [\[1\]](https://chromium.googlesource.com/webm/libvpx/+/c77b1f5acd09852aff1ba09d7f371728a60634d7/vp9/vp9_cx_iface.c#48), [\[2\]](https://chromium.googlesource.com/webm/libvpx/+/c77b1f5acd09852aff1ba09d7f371728a60634d7/vp9/vp9_cx_iface.c#1440)

#### Other

* [Documentation on vpxenc CLI](http://www.webmproject.org/docs/encoder-parameters/)
* [Documentation on token-parts](http://www.webmproject.org/docs/encoder-parameters/#6-multi-threaded-encode-and-decode), set to log2(-slices) from FFmpeg, VP8 only