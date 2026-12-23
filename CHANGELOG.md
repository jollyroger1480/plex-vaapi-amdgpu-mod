# Changelog

Changes in this fork. The original mod (2022 to March 2023) is by [jefflessard](https://github.com/jefflessard/plex-vaapi-amdgpu-mod); its history is in the git log.

## 2026-12-23

- This changelog. No change to the image.

## 2026-11-19

- **Optional GPU HDR tone mapping** (`gpu-tonemap/`). An extra layer for the baked image that adds OpenCL (Mesa rusticl) and a wrapper around `Plex Transcoder`, so 4K HDR to SDR no longer runs on the CPU. Jobs it does not recognise go to the real transcoder untouched. Turn it off at any time with `/config/gpu-tonemap.disable`.
- README: how to build it, roll it back and cap the container's memory, with test results.

## 2026-11-18

- **Works with Mesa 26.3.** `libdrm_intel` and `libpciaccess` are now in the bundle. Without them the driver only loaded by borrowing Plex's own older copies.
- Engine rebuilt: Mesa 26.3.0, libva 2.24.1, LLVM 23.1, libdrm 2.4.134.
- README: the baked-in `Dockerfile` example failed to build (a missing `cd /usr/lib`) and put `amdgpu.ids` in the wrong place; both fixed.
- Full hardware transcode checked on Plex 1.43.5 with a Radeon RX 6950 XT.
- Build workflow moved to current action versions (Node 24).

## 2026-09-11

- **First release of this fork: current Mesa.** The published upstream image was still on Mesa 22.3 from 2023. This fork builds from current `alpine:edge` (Mesa 26.2.2, LLVM 23) and fixes the list of libraries to copy, so newer Mesa no longer drops back to software transcoding without saying so.
- README: how to bake the engine into your own Plex image instead of using `DOCKER_MODS`.
- The build workflow can push to GitHub's registry and be started by hand.
