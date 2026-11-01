Welcome to the tsukimi wiki!

### Video Sink

Since 26.7.3, we have used wl-proxy and written a fake compositor to forward textures produced by mpv's gpu-next vo.

If you encounter video flickering, a black screen, or similar issues, please follow the steps below to troubleshoot:

1. If you are in a non-Wayland environment, please try the shell script from the sector `X11 Compatibility`.
1. Tsukimi disables hardware decoding by default (`--hwdec=no`). Please manually enable hardware decoding by going to Video Page → Right-click → Advanced Settings → Hardware Decoding.

1. If step 2 does not work, keep hardware decoding enabled, then go to Title Bar → Preferences → Media and set GPU Context to `wayland`.

> [!IMPORTANT]
> After changing the GPU Context, please make sure to restart the application.

4. If step 3 does not work, switch GPU Context to `wlshm`.
5. If step 4 still does not work, please report the issue.

### HDR Content
Since 26.11.1, Tsukimi has supported Rec. 2100 (BT.2020 + PQ transfer).
Try it in settings

### X11 Compatibility

We need a wayland socket to communicate the drm info.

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