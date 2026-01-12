# Docker Build Environment

Docker environment for building MA35D1 Yocto with Qt 5.15.2.

## Prerequisites

- Docker installed on your system
- At least 16GB RAM recommended
- 100GB+ free disk space

## Quick Start

```bash
# 1. Build Docker image
./build.sh

# 2. Start container
./join.sh

# 3. Inside container - clone and build
cd ~/shared
repo init -u https://github.com/TuAFBogey/MA35D1_Yocto-Qt5.15.2.git -m meta-ma35d1/base/ma35d1.xml
repo sync
DISTRO=nvt-ma35d1-directfb MACHINE=numaker-som-ma35d16a81 source sources/init-build-env build
bitbake nvt-image-qt5
```

## Scripts

| Script | Description |
|--------|-------------|
| `build.sh` | Build Docker image and create container |
| `join.sh` | Attach to running container |

## Notes

- Shared folder: `~/shared` inside container maps to `/home/$USER` on host
- Build output will be in `~/shared/yocto/build/tmp/deploy/images/`
