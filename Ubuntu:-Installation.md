# Introduction #

There are 3 ways to use HeeksCNC suite:
  * The easiest is to use PPA to install directly Ubuntu packages
  * If you want to build it locally, it recommended to use [Debian packaging way](https://github.com/Heeks/heekscnc/wiki/Build-Debian-Packages)
  * Or you can build it using CMake, [the regular way](https://github.com/Heeks/heekscnc/wiki/Build-Under-Linux)

# Use PPA (Personal Package Archives) #

## Stable version

Add [CAM PPA](https://launchpad.net/~neomilium/+archive/cam) to your repositories list:
```
sudo add-apt-repository ppa:neomilium/cam
```

Update your packages list:
```
sudo apt-get update
```

Install HeeksCNC:
```
sudo apt-get install heekscnc
```

## Development version

HeeksCNC and related tools (_HeeksCAD_, _libarea_, _OpenCAMLib_) are daily packaged in [heekscnc-devel PPA](https://launchpad.net/~neomilium/+archive/heekscnc-devel).

Note: this PPA provides development versions of _HeeksCNC_, _HeeksCAD_, _libarea_ and _OpenCAMLib_.

Add [heekscnc-devel PPA](https://launchpad.net/~neomilium/+archive/heekscnc-devel) to your repositories list:

```
sudo add-apt-repository ppa:neomilium/heekscnc-devel
```

Update your packages list:

```
sudo apt-get update
```

Install HeeksCNC:
```
sudo apt-get install heekscnc
```