## Relay Server

## Relay Server and Delegate and VR Sample App
### 
### Test (on WAN)
* Sender (`192.168.0.13`)
```
python3 ./udp_streaming_mixed_jpeg_audio_sender.py -H 54.193.231.0
```
* Relay Server (`54.193.231.0` on AWS)
  * `172.31.13.19` is internal IP of AWS EC2
  * `221.150.237.133` is WAN IP the router of the receiver
    * Setup of Port forwarding to `192.168.0.13` is already set
```
python3 ./udp_streaming_mixed_relay_tcp.py -H 172.31.13.19 -S 221.150.237.133
```
* Delegate (`192.168.0.2`)
```
python3 ./tcp_streaming_mixed_delegate_udp.py -R 54.193.231.0
```
* Receiver (`192.168.0.5`)
```
org.freedesktop.gstreamer.examples.stereo_video_viewer_udp.StereoVideoViewerUDP
```
## Relay Server and Delegate
### Local Test (in Local Network)
* Sender
```
python3 ./udp_streaming_mixed_jpeg_audio_sender.py -H 192.168.0.2
```
* Relay Server
```
python3 ./udp_streaming_mixed_relay_tcp.py -H 192.168.0.2 -S 192.168.0.13
```
* Delegate
```
python3 ./tcp_streaming_mixed_delegate_udp.py -R 192.168.0.2 -p 5008
```
* Receiver
```
python3 ./udp_streaming_mixed_jpeg_audio_receiver.py -p 5008
```
### Test (on WAN)
* Sender (`192.168.0.13`)
```
python3 ./udp_streaming_mixed_jpeg_audio_sender.py -H 54.193.231.0
```
* Relay Server (`54.193.231.0` on AWS)
  * `172.31.13.19` is internal IP of AWS EC2
  * `221.150.237.133` is WAN IP the router of the receiver
    * Setup of Port forwarding to `192.168.0.13` is already set
```
python3 ./udp_streaming_mixed_relay_tcp.py -H 172.31.13.19 -S 221.150.237.133
```
* Delegate (`192.168.0.2`)
```
python3 ./tcp_streaming_mixed_delegate_udp.py -R 54.193.231.0
```
* Receiver (`192.168.0.2`)
```
python3 ./udp_streaming_mixed_jpeg_audio_receiver.py
```