# Installation
## Fast script(easy)
```sh
curl -fsSL https://github.com/borgmon/openpilot-mod-manager/raw/main/bin/install | sh
```
This will download omm bin to your `usr/local/bin` and you can start using OMM imminently. 

## Manual download
You can download the bin from [here](https://github.com/borgmon/openpilot-mod-manager/raw/main/bin/omm).

## Build
Install go 1.18. I recommand using `g` from https://github.com/stefanmaric/g

Then you can easily build it via
```sh
make
```
The bin will be in the `/bin` folder.
