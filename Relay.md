## Relay Server

## Relay Server and Delegate and VR Sample App for Stereo Video Only
### 
### Test (on WAN)
* Sender (`192.168.0.13`)
```diff
diff --git a/remote/udp_streaming_stereo_jpeg_sender.sh b/remote/udp_streaming_stereo_jpeg_sender.sh
index 50ba9cb..7374599 100644
--- a/remote/udp_streaming_stereo_jpeg_sender.sh
+++ b/remote/udp_streaming_stereo_jpeg_sender.sh
@@ -2,8 +2,9 @@
 
 set -x
 
-#HOST=54.193.231.0 # US server
-HOST=127.0.0.1
+HOST=54.193.231.0 # US server
+#HOST=127.0.0.1
+#HOST=192.168.0.5
 PORT0=5000
 PORT1=5001

```
```
sh udp_streaming_stereo_jpeg_sender.sh
```
* Relay Server (`54.193.231.0` on AWS)
  * `172.31.13.19` is internal IP of AWS EC2
```diff
diff --git a/remote/relay_with_delegate/udp_streaming_stereo_relay_tcp.sh b/remote/relay_with_delegate/udp_streaming_stereo_relay_tcp.sh
index 76885f8..4027cbd 100644
--- a/remote/relay_with_delegate/udp_streaming_stereo_relay_tcp.sh
+++ b/remote/relay_with_delegate/udp_streaming_stereo_relay_tcp.sh
@@ -8,8 +8,8 @@ PORT1=5001
 WIDTH=1280
 HEIGHT=720
 
-#RELAY_HOST=172.31.13.19 # US server
-RELAY_HOST=127.0.0.1
+RELAY_HOST=172.31.13.19 # US server
+#RELAY_HOST=127.0.0.1
 RELAY_PORT0=5002
 RELAY_PORT1=5003
```
```
sh ./udp_streaming_stereo_relay_tcp.sh
```
* Delegate (`192.168.0.2`)
```diff
diff --git a/remote/relay_with_delegate/tcp_streaming_stereo_delegate_udp.sh b/remote/relay_with_delegate/tcp_streaming_stereo_delegate_udp.sh
index 0a62703..38447c8 100644
--- a/remote/relay_with_delegate/tcp_streaming_stereo_delegate_udp.sh
+++ b/remote/relay_with_delegate/tcp_streaming_stereo_delegate_udp.sh
@@ -2,17 +2,17 @@
 
 set -x
 
-#RELAY_HOST=54.193.231.0 # US server
-RELAY_HOST=127.0.0.1
+RELAY_HOST=54.193.231.0 # US server
+#RELAY_HOST=127.0.0.1
 RELAY_PORT0=5002
 RELAY_PORT1=5003
 
-#HOST=192.168.0.5
-HOST=127.0.0.1
-#PORT0=5000
-#PORT1=5001
-PORT0=5004
-PORT1=5005
+HOST=192.168.0.5
+#HOST=127.0.0.1
+PORT0=5000
+PORT1=5001
+#PORT0=5004
+#PORT1=5005

```
```
sh ./tcp_streaming_stereo_delegate_udp.sh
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