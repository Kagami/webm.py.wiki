#### GOP

~~`ffmpeg -c:v libvpx-vp9` uses kf_max_dist=9999 (infinite) and kf_mode=auto by default which means if your source is mostly static, you will have only one keyframe for the entire video (vpxenc CLI tool [uses max keyframe interval of 5 seconds](https://chromium.googlesource.com/webm/libvpx/+/c77b1f5acd09852aff1ba09d7f371728a60634d7/vpxenc.c#1294) by default).~~
* Use `ffmpeg -loglevel debug` in encoding command to check the actual settings
* Passing gop_size (-g) from ffmpeg: [libvpxenc.c](https://git.videolan.org/?p=ffmpeg.git;a=blob;f=libavcodec/libvpxenc.c;h=c2408a51742135ae466f18db79ebf7467a28efad;hb=02001ada5cdd1d8b884141134ceb5c8607fa05f7#l458)
* ~~Default values of kf_max_dist and kf_mode: [vp9_cx_iface.c](https://chromium.googlesource.com/webm/libvpx/+/c77b1f5acd09852aff1ba09d7f371728a60634d7/vp9/vp9_cx_iface.c#1486)~~
* [Docs on vpxenc CLI tool](http://www.webmproject.org/docs/encoder-parameters/#4-key-frame-spacing)
* [Slides on VP9](http://files.meetup.com/9842252/Overview-VP9.pdf), page 36

**UPDATE:** libvpx 1.6.0 now uses kf_max_dist=128 by default. See: [\[1\]](http://permalink.gmane.org/gmane.comp.multimedia.webm.devel/2587), [\[2\]](https://chromium.googlesource.com/webm/libvpx/+/14828e756f92175c1a3c097c1048c01bbfba43a9%5E!/)

#### frame-parallel, tile-columns, row-mt

Read [this thread](http://comments.gmane.org/gmane.comp.multimedia.webm.devel/1937). Summary: `-frame-parallel` should be disabled since libvpx 1.4.0. Its multithreading capabilities were removed, resulting in it becoming effectively decrepit. `-tile-columns` slightly affects output quality but it's the only mechanism in VP9 to provide multithread encoding and decoding.

**UPDATE:** ffmpeg 3.3/libvpx 1.6.2 support [-row-mt option](https://groups.google.com/a/webmproject.org/forum/#!topic/codec-devel/oiHjgEdii2U) which provides better encoding parallelization.

#### threads

Threads autodetection doesn't work with libvpx so you need to manually raise `-threads` value.

#### Profiles, transparency

* Current state of VP9 profiles in libvpx: [\[1\]](https://chromium.googlesource.com/webm/libvpx/+/5926e7c0e8b3822e50b0a85ff7d59bc75b7ac4ee), [\[2\]](https://chromium.googlesource.com/webm/libvpx/+/c77b1f5acd09852aff1ba09d7f371728a60634d7/vp9/common/vp9_enums.h#28); summary: support for different chroma subsamplings, support for higher bit depths, but some players/devices/decoders may lack support e.g. Chrome-based browsers; see also [bug 1215089](https://bugzilla.mozilla.org/show_bug.cgi?id=1215089)
* Current state of VP8/VP9 alpha: [\[1\]](https://ffmpeg.org/pipermail/ffmpeg-user/2014-January/019283.html), [\[2\]](http://wiki.webmproject.org/alpha-channel), [\[3\]](https://codereview.chromium.org/2096813002/); summary: you can encode video with alpha channel with libvpx (`-pix_fmt yuva420p`), Chrome and [Firefox 53+](https://bugzilla.mozilla.org/show_bug.cgi?id=944117) can display it

#### Colormatrix

~~Firefox always uses BT.601 colormatrix to display WebM, see [bug 1210357](https://bugzilla.mozilla.org/show_bug.cgi?id=1210357). Chrome respects video's colormatrix tags and has [height-based heuristics](https://chromium.googlesource.com/chromium/src.git/+/7cb4525761b68e41671af9006920d568be3c5405). In order to make WebM look exactly the same in these two browsers you need to convert video to BT.601 (`-vf colormatrix=bt709:bt601`; also don't forget about dithering) and tag it so (`-colorspace bt470bg`; only for VP9, VP8 always uses BT.601 per spec).~~

**UPDATE:** Firefox 52+ supports tagged BT.709 videos, BT.601 is default. Chrome also support colormatrix tags. So always mark your videos and they should be displayed correctly in both browsers.

**UPDATE2:** Firefox 53+ has [BT.709 by default for VP9](https://bugzilla.mozilla.org/show_bug.cgi?id=1305907). It was compared with mpv's output on [this video](https://www.youtube.com/watch?v=zkg-TJQQoGk) and showed almost the same picture, with minor differences for blue and pink stripes. Chromium's output for the same video is very different, slightly similar to `--vf format=colormatrix=bt.709:colorlevels=full`. I.e. BT.709 is correctly chosen but overall picture seems to be very wrong.

**TODO:** Research Edge behavior?  
**TODO:** Get some reference BT.709 implementation, file bugs to Firefox and Chrome.

#### Defaults

These are the defaults when using ffmpeg with libvpx-vp9 1.6.0:
* profile=0
* quality=good (deadline=1000000)
* speed=1 (-cpu-used = -speed)
* frame-parallel=1
* tile-columns=6
* row-mt=0
* auto-alt-ref=1
* lag-in-frames=25
* aq-mode=0
* kf_max_dist=128 (-g)

References: FFmpeg: [libvpxenc.c](https://git.videolan.org/?p=ffmpeg.git;a=blob;f=libavcodec/libvpxenc.c;hb=n3.1.1#l1020), libvpx: [\[1\]](https://chromium.googlesource.com/webm/libvpx/+/v1.6.0/vp9/vp9_cx_iface.c#55), [\[2\]](https://chromium.googlesource.com/webm/libvpx/+/v1.6.0/vp9/vp9_cx_iface.c#1565).

#### Other

* [Documentation on vpxenc CLI](http://www.webmproject.org/docs/encoder-parameters/), examples of VP8 encoding parameters
* [Documentation on codec control options](http://www.webmproject.org/docs/webm-sdk/group__vp8__encoder.html#ga6deae3d561c838952552c3d3756322ec)
* [Documentation on token-parts](http://www.webmproject.org/docs/encoder-parameters/#6-multi-threaded-encode-and-decode), [set to log2(-slices)](https://git.videolan.org/?p=ffmpeg.git;a=blob;f=libavcodec/libvpxenc.c;h=c2408a51742135ae466f18db79ebf7467a28efad;hb=b410c69fb66688f3e7c8bb40aca201079b206bd9#l531) from FFmpeg, [0 by default](https://chromium.googlesource.com/webm/libvpx/+/c77b1f5acd09852aff1ba09d7f371728a60634d7/vp8/vp8_cx_iface.c#59) (VP8 only)