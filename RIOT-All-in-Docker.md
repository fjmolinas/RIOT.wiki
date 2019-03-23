#### 2 . Setup using docker (tested only on linux)

##### 2. 1 Building and Flashing in Docker (except for boards that use openocd)

There is a docker Image available that contains all the building tool-chain to build RIOT. Instructions on how to set up and use this to build firmwares can be found [HERE](https://github.com/RIOT-OS/RIOT/wiki/Use-Docker-to-build-RIOT).

You can also open a serial terminal since serial is included in the docker image. You will be able to flash boards using edbg but not openocd. You will have to manually install or build openocd on your computer.

Requirement:
  * [docker](https://docs.docker.com/install/)
  * install [Openocd](https://github.com/RIOT-OS/RIOT/wiki/OpenOCD) toolchain
  * add dialout and plugdev permissions to current user (or allways run with sudo)
      $ sudo usermod -a -G dialout $USER
      $ sudo usermod -a -G plugdev $USER

* clone RIOT repo:
```Shell
git clone  https://github.com/RIOT-OS/RIOT
```

###### Docker Commands

* Compile the code

`docker run --rm -i -t -u $UID -v $(pwd):/data/riotbuild riot/riotbuild make`

* Flash the code:

`docker run --rm -i -t --privileged -v $(pwd):/data/riotbuild riot/riotbuild make flash`

* Open serial terminal:

`docker run --rm -i -t --privileged -v $(pwd):/data/riotbuild riot/riotbuild make term`

##### 2. 1 Flashing and Building with Docker (Openocd Included)

An new docker image has been created from the base DOCKER image for riot. It includes openocd so you can flash your devices from the docker container. It is not yet published son you would have to build it from this [Dockerfile](https://github.com/RIOT-OS/riotdocker/pull/69).

* Requirements

  * [docker](https://docs.docker.com/install/)
  * add dialout and plugdev permissions to current user (or always run with sudo)
      $ sudo usermod -a -G dialout $USER
      $ sudo usermod -a -G plugdev $USER

* clone RIOT repo:
```Shell
git clone  https://github.com/RIOT-OS/RIOT
```

###### Docker Commands

* Compile the code

`docker run --rm -i -t -u $UID -v $(pwd):/data/riotbuild riot/riotbuildv2 make`

* Flash the code:

`docker run --rm -i -t --privileged -v $(pwd):/data/riotbuild riot/riotbuildv2 make flash`

* Open serial terminal:

`docker run --rm -i -t --privileged -v $(pwd):/data/riotbuild riot/riotbuildv2 make term`

NOTE: You can also integrate it into RIOT makefile build system by using this (WIP) [PR](https://github.com/RIOT-OS/RIOT/pull/11220). It works for ubuntu but is still a WIP.

