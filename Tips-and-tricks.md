#### Print info on all key frames in the video

```bash
ffprobe -v quiet -show_frames file.webm |\
  perl -e '$/=undef;$_=<STDIN>;
           for(m#\[FRAME\]\s*(.+?)\s*\[/FRAME\]#gs)
           {s/\n/ /g;print"$_\n" if /media_type=video/ & /key_frame=1/}'
```

It may be useful if you encode a mostly static video (see note on [GOP](Notes-on-encoding-settings#gop)): it should be only one keyframe for the entire timeline. You may also tune some regexps above or apply `wc -l` at the end to see other video stats.

Alternatively, if you want only to count number of key frames:
```bash
ffprobe -v quiet -show_frames -select_streams v file.webm |\
  grep -c key_frame=1
```

Or with `webm_info` tool (grab it [here](https://chromium.googlesource.com/webm/webm-tools/+/master/webm_info/)):
```bash
webm_info -i file.webm -all -noaudio | grep -c key:1
```

#### Compare two videos side by side

You can compare two videos of the same size while watching them easily with ffplay. Example command:
```bash
ffplay -f lavfi 'movie=their.webm,crop=w=iw/2:x=0[their];
                 movie=our.webm[our];[our][their]overlay'
```

Demo (our video at right, their at left):
[![](http://dump.bitcheese.net/images/ukojoha/compare1.png)](http://dump.bitcheese.net/images/ukojoha/compare1.png)

This command can be easily tuned to compare videos with the different resolutions or to apply some other filters. You got the idea.

#### Print video stats

You can also draw some video stats at the screen:
```bash
t(){echo "drawtext=x=$2:y=$3:fontsize=${4:-15}:fontcolor=${5:-white}:borderw=1:text='$1'"}
ffplay -f lavfi "movie=our.webm,$(t OUR 5 5 20 red),
                 $(t 'Time\: %{pts\:hms}' 5 30),
                 $(t 'Frame number\: %{n}' 5 45),
                 $(t 'Frame type\: %{pict_type}' 5 60),
                 crop=w=iw/2:x=0[our];
                 movie=their.webm,$(t THEIR 450 5 20 blue),
                 $(t 'Time\: %{pts\:hms}' 450 30),
                 $(t 'Frame number\: %{n}' 450 45),
                 $(t 'Frame type\: %{pict_type}' 450 60)[their];
                 [their][our]overlay"
```

Demo (our video at left, their at right):
[![](http://dump.bitcheese.net/images/odatuwi/compare2.png)](http://dump.bitcheese.net/images/odatuwi/compare2.png)

#### Other

* [FFmpeg filtering guide](https://trac.ffmpeg.org/wiki/FilteringGuide)
* [Fancy filtering examples](https://trac.ffmpeg.org/wiki/FancyFilteringExamples)
* [Hardsub subtitles](https://trac.ffmpeg.org/wiki/HowToBurnSubtitlesIntoVideo), [hack](https://trac.ffmpeg.org/ticket/2067#comment:15) to make it work with `-ss` (use `-sn` to remove the softsub track in order to play it in browsers: Firefox per May 2015 still can't play WebM video with included WebVTT stream)