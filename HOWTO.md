# HOWTO


## Docker

### Load image from `tar.gz`

```bash
# Load images
docker load < myimage_latest.tar.gz
 or 
docker load --input nginx.tar
```

### Run docker with GUI support 
```bash
docker run -it --rm -e DISPLAY=${DISPLAY} -v /tmp/.X11-unix:/tmp/.X11-unix YOUR_DOCKER_IMAGE_ID bash
```

### Run docker with GUI support and mounted shared dir
```bash
docker run  -v /home/myrousz/ros2-foxy-ws:/home/rosdemos/share -it --rm -e DISPLAY=${DISPLAY} -v /tmp/.X11-unix:/tmp/.X11-unix YOUR_DOCKER_IMAGE_ID bash 
```

