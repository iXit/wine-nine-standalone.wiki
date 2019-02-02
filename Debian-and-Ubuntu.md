# Compiling

Starting with [Debian _buster_](https://www.debian.org/releases/buster/) and [Ubuntu _cosmic_](http://releases.ubuntu.com/18.10/) the required development packages are:

``meson pkg-config wine64-tools gcc-multilib libc6-dev:amd64 libwine-dev:amd64 libd3dadapter9-mesa-dev:amd64 libx11-dev:amd64 libx11-xcb-dev:amd64 libxcb1-dev:amd64 libxcb-dri3-dev:amd64 libxcb-present-dev:amd64 libxcb-xfixes0-dev:amd64 libgl1-mesa-dev:amd64 libegl1-mesa-dev:amd64 libc6-dev:i386 libwine-dev:i386 libd3dadapter9-mesa-dev:i386 libx11-dev:i386 libx11-xcb-dev:i386 libxcb1-dev:i386 libxcb-dri3-dev:i386 libxcb-present-dev:i386 libxcb-xfixes0-dev:i386 libgl1-mesa-dev:i386 libegl1-mesa-dev:i386``

# libd3dadapter9-mesa-dev
Earlier releases don't ship this package, but it's possible to use [Padoka PPA](https://launchpad.net/~paulo-miguel-dias/+archive/ubuntu/pkppa) or [Oibaf PPA](https://launchpad.net/~oibaf/+archive/ubuntu/graphics-drivers/) on those systems. With those, the required library and headers are located in `mesa-common-dev` instead of `libd3dadapter9-mesa-dev`.

# WINE
`winegcc` from WINE earlier than 4.0 is affected by bugs which make compilation quite painful. If your WINE version is affected, it's recommended to use the [WineHQ packages](https://wiki.winehq.org/Download) instead.
