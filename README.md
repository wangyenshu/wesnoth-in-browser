wesnoth in Browser

Screenshot:
![screenshot](screenshot.png)
How to build:

- clone this project
- run `cd tools/docker/wesnoth`
- run `./build.sh`
- run `./build-state.js`
- run `cp split.sh ../../../images/split.sh`
- run `cd ../../../images`
- run `./split.sh`
- run `rm debian-9p-rootfs.tar debian-state-base.bin`
- run `cd ..`
- run `make run`

  This should start a server on 8000 (or other ports).

For unknown reason, it failed to auto start wesnoth. Here is the patch step:

- go to localhost:8000/built-state.html
- launch terminal inside v86 and type `/usr/games/wesnoth` to launch wesnoth
- once wesnoth initialized, click 'Save State' button to get the new 'debian-state-base.bin', replace the old one and clear the old 'bin.part*' files
- go to 'images' dir and run `./split.sh`

Credit:
- wesnoth: https://www.wesnoth.org/
- v86: https://github.com/copy/v86
- sandbox.bio's debian 12 on v86 configuration: https://github.com/sandbox-bio/v86
