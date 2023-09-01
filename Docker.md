```
docker build --force-rm --no-cache -f ./docker/ubuntu_20.04.Dockerfile -t gst_ubuntu_20.04 .
```
```
sh docker/run_docker.ubuntu_20.04.sh
```

```
docker build --force-rm --no-cache -f ./docker/ubuntu_22.04.Dockerfile -t gst_ubuntu_22.04 .
```
```
sh docker/run_docker.ubuntu_22.04.sh
```

* Run `pulseaudio` daemon inside docker for Pulse Audio
```
pulseaudio -D --verbose --exit-idle-time=-1 --system --disallow-exit
```