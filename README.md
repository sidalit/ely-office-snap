<div align="center">

<img src="snap/gui/ely-office.png" alt="Ely Office logo" width="128" />

# Ely Office

**Edit documents, spreadsheets, presentations and PDFs.**

[![ely-office](https://snapcraft.io/ely-office/badge.svg)](https://snapcraft.io/ely-office)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64](https://img.shields.io/badge/Architectures-amd64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Ely Office](https://office.elygpui.com), a native office suite with Markdown and Git tools.

</div>

---

## Getting Started

<a href="https://snapcraft.io/ely-office"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install ely-office
```

Open ElyDoc, ElyTable, ElyShow, ElyPDF, ElyMark or ElyTree from your application menu.

## Configure

There are no `snap set` options.

## Limitations

- ElyMail and cross-session crash recovery require the kernel keyring and are unavailable under strict confinement.
- ElyTree can open local repositories and use HTTPS remotes. Host SSH keys, credential helpers and editors are outside the snap.

## Build

This snap uses the [official Linux release](https://github.com/ELY-Open-Source/ElyOffice/releases), which includes patched LibreOffice and MuPDF engines, their license notices and matching source archives.

```bash
git clone https://github.com/sidalit/ely-office-snap.git
cd ely-office-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/ely-office-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/ELY-Open-Source/ElyOffice/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/ely-office-snap/blob/main/LICENSE).
