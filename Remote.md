## UDP

## TCP
* All combination is possible
* default h264 pair (high latency & lagging)
  * tcp_streaming_h264_sender.sh
  * tcp_streaming_h264_receiver.sh
* nv-provided h264 pair (fast)
  * tcp_streaming_nvh264_sender.sh
  * tcp_streaming_nvh264_receiver.sh
* nv-provided sender and default receiver (high latency & no lagging)
  * tcp_streaming_nvh264_sender.sh
  * tcp_streaming_h264_receiver.sh
* ...

```
```