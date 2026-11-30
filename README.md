# ipu7-camera-bins

This repository supports MIPI cameras through the IPU7 on Intel Lunar Lake platform.
There are 4 repositories that provide the complete setup:

- https://github.com/intel/ipu7-drivers - kernel drivers for the IPU and sensors
- https://github.com/intel/ipu7-camera-bins - IPU firmware and proprietary image processing libraries
- https://github.com/intel/ipu7-camera-hal - HAL for processing of images in userspace
- https://github.com/intel/icamerasrc/tree/icamerasrc_slim_api (branch:icamerasrc_slim_api) - Gstreamer src plugin

## Content of this repository:
- IPU7 firmware binaries
- Library binary dependencies for ipu7-camera-hal
- Header files for those libraries

> **Note:**
> - Default libraries under `lib/` and headers under `include/ipu*` are built for **Ubuntu 26.04**.
> - For **Ubuntu 24.04**, use the shared libraries under `lib/ubuntu24.04_so/` and overlay the updated headers from `include/ubuntu24.04/`.

## Deployment
ipu7-camera-bins should be copied to build server and target

```bash
# Runtime files
mkdir -p /lib/firmware/intel/ipu
cp -r ipu7-camera-bins/lib/firmware/intel/ipu/*.bin /lib/firmware/intel/ipu
# For developers using engineer samples, try use unsigned FW if authenticate fail:
# cp -r ipu7-camera-bins/lib/firmware/intel/ipu/unsigned/*.bin /lib/firmware/intel/ipu

# Copy shared libraries for Ubuntu 26.04 (default):
cp -P ipu7-camera-bins/lib/lib* /usr/lib/
# Or for Ubuntu 24.04:
# cp -P ipu7-camera-bins/lib/ubuntu24.04_so/lib* /usr/lib/

# Development files
mkdir -p /usr/include/ipu7 /usr/lib/pkgconfig
cp -r ipu7-camera-bins/include/ipu* /usr/include/
# For Ubuntu 24.04, overlay updated headers:
# cp -r ipu7-camera-bins/include/ubuntu24.04/* /usr/include/
cp -r ipu7-camera-bins/lib/pkgconfig/* /usr/lib/pkgconfig/
```
