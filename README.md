[![CI](https://github.com/frankjoshua/docker-ros2-v4l2-camera/workflows/CI/badge.svg)](https://github.com/frankjoshua/docker-ros2-v4l2-camera/actions) [![](https://img.shields.io/docker/pulls/frankjoshua/ros2-v4l2-camera)](https://hub.docker.com/r/frankjoshua/ros2-v4l2-camera)

# ROS 2 V4L2 Camera

A ROS 2 [`v4l2_camera`](https://index.ros.org/p/v4l2_camera/) node packaged for both **development**
and **deployment**. It publishes frames from any V4L2 device (USB / CSI webcam) with compressed image
transport, and ships as a VS Code dev container and a multi-architecture image — both built from a
single multi-stage `Dockerfile`, so what you develop against is exactly what you deploy.

## What's inside

One `Dockerfile`, three stages, all `FROM frankjoshua/ros2:lyrical`:

- **`base`** — shared dependencies, including the `v4l2-camera` driver and `image-transport-plugins`
  (compressed / theora transport). Add every extra apt/pip package here so dev and deploy can't drift
  apart.
- **`dev`** — `base` + the image's non-root `ubuntu` user (with passwordless sudo) + an interactive
  shell. This is what VS Code opens.
- **`prod`** — `base` with an entrypoint that runs the camera node
  (`ros2 run v4l2_camera v4l2_camera_node`). This is what `build.sh` / CI publish.

```
.
├── .devcontainer/devcontainer.json   # opens the dev stage (privileged, so /dev/video* is available)
├── Dockerfile                        # base / dev / prod
├── build.sh                          # multi-arch build + push (prod stage)
├── ros_entrypoint.sh                 # sources ROS + workspace for the prod image
└── src/                              # your colcon packages, if any — the camera node comes from apt
```

## Run the camera

The node needs access to the camera device, so pass it through with `--device`:

```
docker run -it --net=host --ipc=host --pid=host --device /dev/video0 frankjoshua/ros2-v4l2-camera
```

It publishes:

- `/image_raw` — raw frames
- `/image_raw/compressed` — JPEG, from `image_transport_plugins`
- `/camera_info`

Override defaults with `--ros-args` — e.g. a different device and resolution:

```
docker run -it --net=host --ipc=host --pid=host --device /dev/video2 frankjoshua/ros2-v4l2-camera \
  ros2 run v4l2_camera v4l2_camera_node --ros-args -p video_device:=/dev/video2 -p image_size:=[1280,720]
```

## Develop

1. Install Docker, VS Code, and the **Dev Containers** extension.
2. Open this folder in VS Code.
3. `Ctrl+Shift+P` → **Dev Containers: Reopen in Container**. The first build pulls the base image.
4. Open a terminal — ROS is already sourced, so `ros2` works immediately. The container is
   `privileged`, so the host's cameras are visible. Run the node:
   ```
   ros2 run v4l2_camera v4l2_camera_node
   ```
   If you add your own packages under `src/`, build them first with `colcon build --symlink-install`
   (then open a new terminal — the workspace overlay auto-sources).

The repo root is the colcon workspace (`/home/ws` in the container), so `build/`, `install/`, and
`log/` appear here and are git-ignored. The container runs as the non-root **`ubuntu`** user, which
is already in the `dialout`/`video`/`plugdev` groups — handy for serial devices and cameras.

## Multiple nodes & local-network discovery

Nodes can talk to each other — on this machine or across your LAN — out of the box. Run the camera on
one machine and consume the stream from another. The dev container
(`.devcontainer/devcontainer.json`) sets:

- **`--net=host --ipc=host --pid=host`** (`runArgs`): host networking for LAN discovery; shared
  memory for same-host transport (**`--ipc=host` is required** — without a shared `/dev/shm`, Fast
  DDS instances silently fail to connect); and unique DDS GUIDs across containers.
- **`ROS_AUTOMATIC_DISCOVERY_RANGE=SUBNET`** (`containerEnv`): discover nodes anywhere on the local
  subnet, not just this host. Use `LOCALHOST` to restrict discovery to this machine.
- **`ROS_DOMAIN_ID=0`** (`containerEnv`): only nodes sharing this ID discover each other. Give each
  project/person a unique ID to stay isolated on a shared LAN.

### Quick check

With the camera running, confirm the stream from any node on the same LAN:

```
ros2 topic hz /image_raw          # frame rate
ros2 run rqt_image_view rqt_image_view   # view it (subscribe to /image_raw or /image_raw/compressed)
```

> **Multicast:** `SUBNET` discovery uses multicast — reliable on wired LANs, but some Wi-Fi/cloud
> networks block it. If two machines can't discover each other there, run a Fast DDS Discovery
> Server and point nodes at it with `ROS_DISCOVERY_SERVER=<host-ip>:11811`.

## Deploy (build & publish a multi-arch image)

`build.sh` builds the `prod` stage for amd64 + arm64 with `docker buildx`.

Local single-arch build:
```
./build.sh -t frankjoshua/ros2-v4l2-camera -l
```

Multi-arch build and push to Docker Hub:
```
./build.sh -t frankjoshua/ros2-v4l2-camera -p
```

GitHub Actions publishes on every push to `main` (see `.github/workflows/ci.yml`). It expects the
`DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` repository secrets.

Run the published image (host networking is needed because ROS 2 DDS uses ephemeral ports;
`--ipc=host` enables shared-memory transport between containers; `--pid=host` keeps DDS GUIDs unique;
`--device` exposes the camera):
```
docker run -it --network=host --ipc=host --pid=host --device /dev/video0 frankjoshua/ros2-v4l2-camera
```

## License

Apache 2.0

## Author

Joshua Frank [@frankjoshua77](https://www.twitter.com/@frankjoshua77) · [roboticsascode.com](http://roboticsascode.com)
