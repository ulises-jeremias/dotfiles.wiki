<div align="center">
<h1>Dotfiles Generator</h1>

[Docs](https://ulises-jeremias.github.io/dotfiles) |
[Changelog](#) |
[Contributing](https://github.com/ulises-jeremias/dotfiles/blob/master/.github/CONTRIBUTING.md)

</div>
<div align="center">

[![Docs Deployment][docsdeploymentbadge]][docsdeploymenturl]
[![License: MIT][licensebadge]][licenseurl]

</div>

Dotfile generator that allows quick configuration of different window managers in multiple OSs.

## How it looks

<center>

<img src="https://raw.githubusercontent.com/ulises-jeremias/dotfiles/master/static/screen.png" align="left" width="48.75%" style="margin-left: 2.5%; margin-right: 5%" />

<img src="https://raw.githubusercontent.com/ulises-jeremias/dotfiles/master/static/nvim&termite.png" width="48.75%" />

<img src="https://raw.githubusercontent.com/ulises-jeremias/dotfiles/master/static/demo.gif" width="100%" style="margin-top: 15px;" />

</center>

## Installation

```sh
$ git clone https://github.com/ulises-jeremias/dotfiles /tmp/dotfiles
$ cd /tmp/dotfiles
$ ./install --wms=<WMS> # use -h to know more about install options
```

being `WMS = i3,openbox,...`.

The installation script will install all the necessary dependencies that allow your dotfiles config work correctly.

[docsdeploymentbadge]: https://github.com/ulises-jeremias/dotfiles/workflows/Deploy%20Docs/badge.svg
[licensebadge]: https://img.shields.io/badge/License-MIT-blue.svg
[docsdeploymenturl]: https://github.com/ulises-jeremias/dotfiles/commits/master
[licenseurl]: https://github.com/ulises-jeremias/dotfiles/blob/master/LICENSE
