
# Official Example
* https://github.com/GStreamer/gstreamer/tree/main/subprojects/gst-examples/webrtc

## `sendrecv`
* open https://webrtc.nirbheek.in/
  * fill 1234 on `peer id` 
  * click checkbox `remote offerer`
  * copy the numbers in `Our id is XXXX`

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
