
# Official Example
* https://github.com/GStreamer/gstreamer/tree/main/subprojects/gst-examples/webrtc

## `sendrecv`
* https://github.com/GStreamer/gstreamer/blob/main/subprojects/gst-examples/webrtc/sendrecv/gst/webrtc_sendrecv.py


```
cd gstreamer/subprojects/gst-examples/webrtc/sendrecv/gst
GST_DEBUG=3 python3 ./webrtc_sendrecv.py --our-id 1234 --peer-id 6733
```

```diff
diff --git a/subprojects/gst-examples/webrtc/sendrecv/gst/webrtc_sendrecv.py b/subprojects/gst-examples/webrtc/sendrecv/gst/webrtc_sendrecv.py
index 6c5442bc2c..8c78c8e2c8 100755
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
@@ -203,7 +203,7 @@ class WebRTCClient:
     def on_answer_created(self, promise, _, __):
         assert(promise.wait() == Gst.PromiseResult.REPLIED)
         reply = promise.get_reply()
-        answer = reply['answer']
+        answer = reply.get_value('answer')
         promise = Gst.Promise.new()
         self.webrtc.emit('set-local-description', answer, promise)
         promise.interrupt()  # we don't care about the result, discard it
@@ -308,7 +308,7 @@ def check_plugins():
               "rtpmanager", "videotestsrc", "audiotestsrc"]
     missing = list(filter(lambda p: Gst.Registry.get().find_plugin(p) is None, needed))
     if len(missing):
-        print_error('Missing gstreamer plugins:', missing)
+        print_error('Missing gstreamer plugins:{}'.format(missing))
         return False
     return True
 
@@ -320,7 +320,7 @@ if __name__ == '__main__':
     parser = argparse.ArgumentParser()
     parser.add_argument('--peer-id', help='String ID of the peer to connect to')
     parser.add_argument('--our-id', help='String ID that the peer can use to connect to us')
-    parser.add_argument('--server', default='wss://webrtc.nirbheek.in:8443',
+    parser.add_argument('--server', default='wss://webrtc.gstreamer.net:8443',
                         help='Signalling server to connect to, eg "wss://127.0.0.1:8443"')
     parser.add_argument('--remote-offerer', default=False, action='store_true',
                         dest='remote_is_offerer',
```
## `signalling`
* SSL

[<img src="https://img.youtube.com/vi/cAInFAY_Ki8/0.jpg" alt="drawing" width="480"/>](https://youtu.be/cAInFAY_Ki8)
