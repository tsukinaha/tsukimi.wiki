Welcome to the tsukimi wiki!

### Video Sink

Since 26.7.3, we have used wl-proxy and written a fake compositor to forward textures produced by mpv's gpu-next vo.

There may have been some issues with this approach in 26.7.3, such as the one reported in #684. In 26.8.1, we added DRM_PRIME buffer import support. You can now switch the GPU Context to `wayland` in the app settings, which fixes the issue for some RADV users.

#### HDR Content
I will try it when I have an HDR monitor.

### X11 Compatibility

We need an wayland socket to communicate the drm info.

```shell
env -u DISPLAY -u WAYLAND_DISPLAY -u WAYLAND_SOCKET \
  weston \
  --backend=headless \
  --renderer=gl \
  --socket=mtm \
  --idle-time=0 \
  --no-config \
  --log=/tmp/weston.log &

WESTON_PID=$!

for i in $(seq 1 50); do
  test -S "$XDG_RUNTIME_DIR/mtm" && break
  sleep 0.1
done

env -u WAYLAND_SOCKET \
  GDK_BACKEND=x11 \
  WAYLAND_DISPLAY=mtm \
  tsukimi

kill "$WESTON_PID"
```