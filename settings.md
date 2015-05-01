# Notes on encoding settings

### GOP

`ffmpeg -c:v libvpx-vp9` would use kf_mode=audo and kf_max_dist=9999 (infinite) by default which means if you source is mostly static, you will have only one keyframe for the entire video.
* use `ffmpeg -loglevel debug` in encoding command to check the actual settings
* passing gop_size (-g) from ffmpeg: [libvpxenc.c](https://git.videolan.org/?p=ffmpeg.git;a=blob;f=libavcodec/libvpxenc.c;h=c2408a51742135ae466f18db79ebf7467a28efad;hb=02001ada5cdd1d8b884141134ceb5c8607fa05f7#l456)
* default values of kf_max_dist and kf_mode: [vp9_cx_iface.c](https://chromium.googlesource.com/webm/libvpx/+/master/vp9/vp9_cx_iface.c#1486)
* [docs on vpxenc CLI tool](http://www.webmproject.org/docs/encoder-parameters/#4-key-frame-spacing)
* [slices on VP9](http://files.meetup.com/9842252/Overview-VP9.pdf), page 36