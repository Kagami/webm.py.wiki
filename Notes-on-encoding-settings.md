#### GOP

`ffmpeg -c:v libvpx-vp9` would use kf_mode=audo and kf_max_dist=9999 (infinite) by default which means if you source is mostly static, you will have only one keyframe for the entire video.
* use `ffmpeg -loglevel debug` in encoding command to check the actual settings
* passing gop_size (-g) from ffmpeg: [libvpxenc.c](https://git.videolan.org/?p=ffmpeg.git;a=blob;f=libavcodec/libvpxenc.c;h=c2408a51742135ae466f18db79ebf7467a28efad;hb=02001ada5cdd1d8b884141134ceb5c8607fa05f7#l456)
* default values of kf_max_dist and kf_mode: [vp9_cx_iface.c](https://chromium.googlesource.com/webm/libvpx/+/master/vp9/vp9_cx_iface.c#1486)
* [docs on vpxenc CLI tool](http://www.webmproject.org/docs/encoder-parameters/#4-key-frame-spacing)
* [slices on VP9](http://files.meetup.com/9842252/Overview-VP9.pdf), page 36

#### frame-parallel, tile-columns

Read [this thread](http://comments.gmane.org/gmane.comp.multimedia.webm.devel/1937). Summary: frame-parallel should be disabled since libvpx 1.4.0, tile-columns migth slightly affect output quality but it's the only mechanism to provide multithread encoding.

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

#### static-thresh, aq-mode

* [Documentaton on -static-thresh option](https://chromium.googlesource.com/webm/libvpx/+/d36852b702e6726db57cabe19e47d9aaa18c3ecb)
* [Documentation on -aq-mode option](http://comments.gmane.org/gmane.comp.multimedia.webm.devel/2404)

#### Other

* Defaults in FFmpeg: [libvpxen.c](https://git.videolan.org/?p=ffmpeg.git;a=blob;f=libavcodec/libvpxenc.c;h=c2408a51742135ae466f18db79ebf7467a28efad;hb=02001ada5cdd1d8b884141134ceb5c8607fa05f7#l876)
* Defaults in libvpx: [[1]](https://chromium.googlesource.com/webm/libvpx/+/master/vp9/vp9_cx_iface.c#48), [[2]](https://chromium.googlesource.com/webm/libvpx/+/master/vp9/vp9_cx_iface.c#1440)
* [Documentation on vpxenc CLI](http://www.webmproject.org/docs/encoder-parameters/)