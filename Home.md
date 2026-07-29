Welcome to the tsukimi wiki!

### Video Sink

Since 26.7.3, we have used wl-proxy and written a fake compositor to forward textures produced by mpv's gpu-next vo.

There may have been some issues with this approach in 26.7.3, such as the one reported in #684. In 26.8.1, we added DRM_PRIME buffer import support. You can now switch the GPU Context to `wayland` in the app settings, which fixes the issue for some RADV users.

### X11 Compatibility

Like the content above this section, `wayland` GPU Context will push the drm PRIME buffer plane to the player, you can try it out.