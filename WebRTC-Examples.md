
# Official Example
* https://github.com/GStreamer/gstreamer/tree/main/subprojects/gst-examples/webrtc

## `signalling`
```
cd gstreamer/subprojects/gst-examples/webrtc/signalling/
```
```diff
diff --git a/subprojects/gst-examples/webrtc/signalling/session-client.py b/subprojects/gst-examples/webrtc/signalling/session-client.py
index d7d0f3ed64..38b3e36af7 100755
--- a/subprojects/gst-examples/webrtc/signalling/session-client.py
+++ b/subprojects/gst-examples/webrtc/signalling/session-client.py
@@ -27,7 +27,8 @@ PEER_ID = 'ws-test-client-' + str(uuid.uuid4())[:6]
 
 sslctx = False
 if SERVER_ADDR.startswith(('wss://', 'https://')):
-    sslctx = ssl.create_default_context()
+    sslctx = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
     # FIXME
     sslctx.check_hostname = False
     sslctx.verify_mode = ssl.CERT_NONE
@@ -45,7 +46,9 @@ def send_sdp_ice():
     return reply
 
 async def hello():
     async with websockets.connect(SERVER_ADDR, ssl=sslctx) as ws:
         await ws.send('HELLO ' + PEER_ID)
         assert(await ws.recv() == 'HELLO')
 
@@ -78,6 +81,7 @@ async def hello():
 print('Our uid is {!r}'.format(PEER_ID))
 
 try:
     asyncio.get_event_loop().run_until_complete(hello())
 except websockets.exceptions.InvalidHandshake:
     print('Invalid handshake: are you sure this is a websockets server?\n')
diff --git a/subprojects/gst-examples/webrtc/signalling/simple_server.py b/subprojects/gst-examples/webrtc/signalling/simple_server.py
index 0cae633211..a627a4e203 100755
--- a/subprojects/gst-examples/webrtc/signalling/simple_server.py
+++ b/subprojects/gst-examples/webrtc/signalling/simple_server.py
@@ -241,7 +241,7 @@ class WebRTCSimpleServer(object):
         # Create an SSL context to be used by the websocket server
         print('Using TLS with keys in {!r}'.format(self.cert_path))
         chain_pem, key_pem = self.get_ssl_certs()
-        sslctx = ssl.create_default_context()
+        sslctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
         try:
             sslctx.load_cert_chain(chain_pem, keyfile=key_pem)
         except FileNotFoundError:

```
```
./simple_server.py --disable-ssl
```
## `sendrecv` (remote only)
* open https://webrtc.nirbheek.in/
  * fill 1234 on `peer id` 
  * click checkbox `remote offerer`
  * copy the numbers in `Our id is XXXX`
## `sendrecv` (localhost only)

### `js`
* https://github.com/GStreamer/gstreamer/blob/main/subprojects/gst-examples/webrtc/sendrecv/js
```
git clone https://github.com/GStreamer/gstreamer
cd gstreamer
git checkout 1.20.3 -b 1.20.3
```
```
cd gstreamer/subprojects/gst-examples/webrtc/sendrecv/js
```
```
docker build --force-rm  -f ./Dockerfile -t webserver .
```
```
docker  run --rm -it --net=host --privileged --name webserver webserver:latest
```
* open chrome, `http://localhost`
### `gst`


* https://github.com/GStreamer/gstreamer/blob/main/subprojects/gst-examples/webrtc/sendrecv/gst/webrtc_sendrecv.py
```
git clone https://github.com/GStreamer/gstreamer
cd gstreamer
git checkout 1.20.3 -b 1.20.3
```
```
sh docker/run_docker.ubuntu_24.04.sh
```
```
cd gstreamer/subprojects/gst-examples/webrtc/sendrecv/gst
```
### `webrtc-sendrecv` (C)
```
make
"gcc" -O0 -ggdb -Wall -fno-omit-frame-pointer -pthread -I/usr/include/gstreamer-1.0 -I/usr/include/orc-0.4 -I/usr/include/gstreamer-1.0 -I/usr/include/x86_64-linux-gnu -I/usr/include/json-glib-1.0 -I/usr/include/libsoup-2.4 -I/usr/include/libxml2 -I/usr/include/libmount -I/usr/include/blkid -I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include webrtc-sendrecv.c -pthread -I/usr/include/gstreamer-1.0 -I/usr/include/orc-0.4 -I/usr/include/gstreamer-1.0 -I/usr/include/x86_64-linux-gnu -I/usr/include/json-glib-1.0 -I/usr/include/libsoup-2.4 -I/usr/include/libxml2 -I/usr/include/libmount -I/usr/include/blkid -I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include -lgstrtp-1.0 -lgstsdp-1.0 -lgstwebrtc-1.0 -lgstbase-1.0 -lgstreamer-1.0 -ljson-glib-1.0 -lsoup-2.4 -Wl,--export-dynamic -lgmodule-2.0 -pthread -lgio-2.0 -lgobject-2.0 -lglib-2.0 -o webrtc-sendrecv
```
```
./webrtc-sendrecv --peer-id 2522
```
### `webrtc_sendrecv.py` (Python)
```
python3 ./webrtc_sendrecv.py --our-id 1234 --peer-id 1 --server ws://127.0.0.1:8443
```
```
GST_DEBUG=3 python3 ./webrtc_sendrecv.py --our-id 1234 --peer-id <XXXX> // from https://webrtc.nirbheek.in/
```

```diff
diff --git a/subprojects/gst-examples/webrtc/sendrecv/gst/webrtc_sendrecv.py b/subprojects/gst-examples/webrtc/sendrecv/gst/webrtc_sendrecv.py
index 6c5442bc2c..36a314ea62 100755
--- a/subprojects/gst-examples/webrtc/sendrecv/gst/webrtc_sendrecv.py
+++ b/subprojects/gst-examples/webrtc/sendrecv/gst/webrtc_sendrecv.py
@@ -24,11 +24,11 @@ gi.require_version('GstSdp', '1.0')
 from gi.repository import GstSdp
 
 # Ensure that gst-python is installed
-try:
-    from gi.overrides import Gst as _
-except ImportError:
-    print('gstreamer-python binding overrides aren\'t available, please install them')
-    raise
+#try:
+#    from gi.overrides import Gst as _
+#except ImportError:
+#    print('gstreamer-python binding overrides aren\'t available, please install them')
+#    raise
 
 # These properties all mirror the ones in webrtc-sendrecv.c, see there for explanations
 PIPELINE_DESC = '''
@@ -129,7 +129,7 @@ class WebRTCClient:
     def on_offer_created(self, promise, _, __):
         assert(promise.wait() == Gst.PromiseResult.REPLIED)
         reply = promise.get_reply()
-        offer = reply['offer']
+        offer = reply.get_value('offer')
         promise = Gst.Promise.new()
         print_status('Offer created, setting local description')
         self.webrtc.emit('set-local-description', offer, promise)
@@ -152,14 +152,16 @@ class WebRTCClient:
             return
 
         caps = pad.get_current_caps()
-        assert (len(caps))
-        s = caps[0]
-        name = s.get_name()
+        assert (caps.get_size())
+        name = caps.to_string()
+        print('name={}'.format(name))
         if name.startswith('video'):
             q = Gst.ElementFactory.make('queue')
             conv = Gst.ElementFactory.make('videoconvert')
             sink = Gst.ElementFactory.make('autovideosink')
-            self.pipe.add(q, conv, sink)
+            self.pipe.add(q)
+            self.pipe.add(conv)
+            self.pipe.add(sink)
             self.pipe.sync_children_states()
             pad.link(q.get_static_pad('sink'))
             q.link(conv)
@@ -169,7 +171,10 @@ class WebRTCClient:
             conv = Gst.ElementFactory.make('audioconvert')
             resample = Gst.ElementFactory.make('audioresample')
             sink = Gst.ElementFactory.make('autoaudiosink')
-            self.pipe.add(q, conv, resample, sink)
+            self.pipe.add(q)
+            self.pipe.add(conv)
+            self.pipe.add(resample)
+            self.pipe.add(sink)
             self.pipe.sync_children_states()
             pad.link(q.get_static_pad('sink'))
             q.link(conv)
@@ -203,7 +208,7 @@ class WebRTCClient:
     def on_answer_created(self, promise, _, __):
         assert(promise.wait() == Gst.PromiseResult.REPLIED)
         reply = promise.get_reply()
-        answer = reply['answer']
+        answer = reply.get_value('answer')
         promise = Gst.Promise.new()
         self.webrtc.emit('set-local-description', answer, promise)
         promise.interrupt()  # we don't care about the result, discard it
@@ -308,7 +313,7 @@ def check_plugins():
               "rtpmanager", "videotestsrc", "audiotestsrc"]
     missing = list(filter(lambda p: Gst.Registry.get().find_plugin(p) is None, needed))
     if len(missing):
-        print_error('Missing gstreamer plugins:', missing)
+        print_error('Missing gstreamer plugins:{}'.format(missing))
         return False
     return True
 

```
## `signalling`
* SSL

[<img src="https://img.youtube.com/vi/cAInFAY_Ki8/0.jpg" alt="drawing" width="480"/>](https://youtu.be/cAInFAY_Ki8)
