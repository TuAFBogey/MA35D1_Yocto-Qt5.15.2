# MA35D1 Yocto with Qt 5.15.2

This is a fork of [OpenNuvoton/MA35D1_Yocto-v3.1.3](https://github.com/OpenNuvoton/MA35D1_Yocto-v3.1.3) with **Qt 5.15.2** support.

## Changes from Original

| Component | Original | This Fork |
|-----------|----------|-----------|
| Qt Version | 5.14.2 | **5.15.2** |
| meta-qt5 commit | `b4d24d7...` | `5d70466...` |

### What's New in Qt 5.15.2
- GCC 11 compatibility fixes
- Bug fixes and stability improvements
- Long-term support (LTS) release

## Supported Boards
```
numaker-som-ma35d16a81
numaker-iot-ma35d16f70
numaker-iot-ma35d16f90
```

## Quick Start

### 1. Download Sources
```bash
repo init -u https://github.com/TuAFBogey/MA35D1_Yocto-Qt5.15.2.git -m meta-ma35d1/base/ma35d1.xml
repo sync
```

### 2. Build
```bash
DISTRO=nvt-ma35d1-directfb MACHINE=numaker-som-ma35d16a81 source sources/init-build-env build
bitbake nvt-image-qt5
```

## Usage
```
MACHINE=<machine> DISTRO=<distro> source sources/init-build-env <build-dir>
    <machine>    machine name
    <distro>     distro name
    <build-dir>  build directory
```

## Notes
```
1. If you get server certificate verification failed:
   export GIT_SSL_NO_VERIFY=1
   # or
   git config --global http.sslverify false

2. Board settings can be modified at:
   sources/meta-ma35d1/conf/machine/<machine>.conf
```

## Building with Docker

Docker scripts are included in the `docker/` folder.

```bash
cd docker
./build.sh    # Build image & create container
./join.sh     # Enter container

# Inside container:
cd ~/shared
repo init -u https://github.com/TuAFBogey/MA35D1_Yocto-Qt5.15.2.git -m meta-ma35d1/base/ma35d1.xml
repo sync
DISTRO=nvt-ma35d1-directfb MACHINE=numaker-som-ma35d16a81 source sources/init-build-env build
bitbake nvt-image-qt5
```

See [docker/README.md](docker/README.md) for more details.

## Original Repository

This fork is based on the official Nuvoton Yocto BSP:
- https://github.com/OpenNuvoton/MA35D1_Yocto-v3.1.3

## License

Same as original - see individual layer licenses.
