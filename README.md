# daemona-packages

The pacman repo for [Daemona](https://github.com/SusieeTheLinuxUser), a CachyOS-based distro. Only built,
signed packages and the signed repo database live here. CI publishes them; don't edit by hand.
GitHub Pages serves this branch at <https://susieethelinuxuser.github.io/daemona-packages>.

Packages are signed with the key "Daemona Package Signing",
fingerprint `6BA58F8258E63EA989584771E7AB43CF15EC0979` (also in `daemona.gpg`).

Daemona installs add this repo by themselves. To add it by hand:

```
sudo pacman-key --add daemona.gpg   # from this repo
sudo pacman-key --lsign-key 6BA58F8258E63EA989584771E7AB43CF15EC0979
```

and in `/etc/pacman.conf`:

```
[daemona]
SigLevel = Required
Server = https://susieethelinuxuser.github.io/daemona-packages
```

then `sudo pacman -Syu daemona`.

## License

All rights reserved, but you may download and install these packages with pacman to run Daemona. See [LICENSE](LICENSE).
