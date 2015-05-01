# Tips and tricks

### Print info on all key frames in the video

```bash
ffprobe -v quiet -show_frames file.webm |\
  perl -e '$/=undef;$_=<STDIN>;
           for(m#\[FRAME\]\s*(.+?)\s*\[/FRAME\]#gs)
           {s/\n/ /g;print"$_\n" if /media_type=video/ & /key_frame=1/}'
```

It may be useful if you encode a mostly static video (see note on [GOP](Settings#gop)), it should be only one keyframe for the entire timeline. You may also tune some regexps above or apply `wc -l` at the end to see other video stats.