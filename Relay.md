## Relay Server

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
* Sender
```
python3 ./udp_streaming_mixed_jpeg_audio_sender.py -H 54.193.231.0
```
* Relay Server
```

```