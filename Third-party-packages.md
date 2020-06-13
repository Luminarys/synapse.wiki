A number of third party packages are available for installing Synapse.

## Arch Linux

Install [synapse-bt-git](https://aur.archlinux.org/packages/synapse-bt-git) from the AUR.

Maintainer: Drew DeVault <sir@cmpwn.com>

## Debian Linux (Stretch, amd64)

Install synapse-bt from https://bintray.com/hummer12007/rustydebs

Commands
```
sudo apt-get install dirmngr # for importing GPG keys into apt
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 379CE192D401AB61 # import public keys
echo "deb https://dl.bintray.com/hummer12007/rustydebs stretch main" | sudo tee -a /etc/apt/sources.list
sudo apt-get update
sudo apt-get install synapse-bt
```

## NixOS
Synapse is available on Nixos through Nixpkgs.
You can either put 'synapse-bt' into the sytem packages in your configuration.nix, or you can install it with the ``` nix-env -iA nixos.synapse-bt ``` command.

## Void Linux

Install [synapse](https://github.com/void-linux/void-packages/tree/master/srcpkgs/synapse) using xbps.

```bash
sudo xbps-install -S synapse
```