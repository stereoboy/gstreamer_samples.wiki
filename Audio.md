## Noise Reduction
### Filter
* Band-Pass Filter 
```
gst-launch-1.0 audiotestsrc wave=white-noise ! audioconvert ! \
  audiocheblimit mode=low-pass cutoff=600 type=1 ! \
  audiocheblimit mode=high-pass cutoff=200 type=1 ! \
  audioconvert ! alsasink

gst-launch-1.0 \
  pulsesrc device=alsa_input.usb-046d_Logitech_StreamCam_6A86D645-02.analog-stereo ! audioconvert ! \
  audiocheblimit mode=low-pass cutoff=600 type=1 ! \
  audiocheblimit mode=high-pass cutoff=200 type=1 ! \
  audioconvert ! alsasink
```
```
gst-launch-1.0 \
  pulsesrc device=alsa_input.usb-046d_HD_Pro_Webcam_C920_9D5E927F-02.analog-stereo ! audioconvert ! \
  audiocheblimit mode=low-pass cutoff=2000 type=1 ! \
  audiocheblimit mode=high-pass cutoff=200 type=1 ! \
  audioconvert ! autoaudiosink
```
### Visualization
```
gst-launch-1.0 pulsesrc device=alsa_input.usb-046d_Logitech_StreamCam_6A86D645-02.analog-stereo ! audioconvert ! wavescope ! ximagesink
```

```

```