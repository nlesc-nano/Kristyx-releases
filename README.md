<p align="center">
  <img src="images/logo.png" alt="Kristyx logo: a sapphire K" width="130">
</p>

<h1 align="center">Kristyx</h1>

<p align="center">
  <b>A viewer and builder for molecules, materials, nanocrystals and quantum-chemistry results</b><br>
  For Windows, macOS and Linux. Free: no sign-up, no paid licence.
</p>

<p align="center">
  <a href="https://github.com/nlesc-nano/Kristyx-releases/releases/latest"><b>Download the latest version</b></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/hero_dark.png">
    <img src="images/hero_light.png" alt="A CdSe quantum dot with chloride ligands and the two lobes of a model orbital, ray-traced in Kristyx" width="100%">
  </picture>
</p>

Kristyx opens structures, trajectories and the results of quantum-chemistry calculations (CP2K, VASP, Gaussian, ORCA,
Q-Chem, xTB, Bader, DDEC6, LAMMPS, GROMACS, AMBER, ASE, ...) and turns them into clear pictures: coordination numbers
and polyhedra, charges and spins, Bader charges and the charge flow, isosurfaces of orbitals and densities, forces as
arrows. It builds nanocrystals (QD Builder: Wulff facets, passivation, shells, ligands), packs solvents, gases and ions
around any structure, and computes energies and forces with the machine-learning potential MACE while you move atoms.
Figures come from seven renderers, from the interactive OpenGL view to NVIDIA OptiX and Apple Metal ray tracing.

This repository holds the installers, the release notes and the bug reports.

## Download

Open the [latest release](https://github.com/nlesc-nano/Kristyx-releases/releases/latest) and, under **Assets**, take
the file for your system:

| System | File |
|---|---|
| Windows 10 or 11, 64-bit | `Kristyx-<version>-x64.msi` |
| macOS 12 or later, Apple Silicon or Intel | `Kristyx-<version>-macOS.dmg` |
| Linux, 64-bit (x86_64), glibc 2.35 or later | `Kristyx-<version>-x86_64.AppImage` |

Earlier versions are on the [Releases page](https://github.com/nlesc-nano/Kristyx-releases/releases). A new version
takes over the settings, the user folder and the MACE installation of the one before, so nothing is downloaded again.

### Check the download (optional)

Each release has `SHA256SUMS.txt`, the SHA-256 checksum of every file. Compare the one of your file with it:

| System | Command |
|---|---|
| Windows (PowerShell) | `Get-FileHash .\Kristyx-<version>-x64.msi` |
| macOS | `shasum -a 256 Kristyx-<version>-macOS.dmg` |
| Linux | `sha256sum -c --ignore-missing SHA256SUMS.txt` (in the folder with both files) |

## Install

### Windows

Double-click `Kristyx-<version>-x64.msi`.
- It installs for the current user: no administrator rights are needed.
- It adds a Start-menu entry, "Open with" entries for the files Kristyx reads (your default programs are not changed) and
  `kristyx` on the PATH for the terminal.
- The installer is not signed, so Windows SmartScreen may warn about an unknown publisher: choose **More info › Run
  anyway**.

Needs a graphics driver with OpenGL 3.3. The OptiX and VisRTX renderers need an NVIDIA GPU of the Turing generation or
newer (GeForce RTX 20 / GTX 16 series or later); on other PCs they show as unavailable and everything else works.

<details>
<summary>Silent install and uninstall</summary>

```
msiexec /i Kristyx-<version>-x64.msi /qn
msiexec /x Kristyx-<version>-x64.msi /qn
```
</details>

### macOS

Open `Kristyx-<version>-macOS.dmg` and drag Kristyx to Applications. One app runs on Apple Silicon and Intel Macs; the
Build tab (QD Builder) needs Apple Silicon.

The app is not notarized by Apple. The first time, macOS says it cannot check it: open **System Settings › Privacy &
Security** and choose **Open Anyway** (or right-click the app and choose **Open**). After that it opens normally.

### Linux

`Kristyx-<version>-x86_64.AppImage` is one file with everything inside; nothing is installed. Make it executable once,
then run it:

```bash
chmod +x Kristyx-<version>-x86_64.AppImage
./Kristyx-<version>-x86_64.AppImage
```

Runs on Ubuntu 22.04 and later, Debian 12, Fedora 36 and later, RHEL 9 and its rebuilds, openSUSE and Arch, with
X11 or Wayland and a graphics driver with OpenGL 3.3. If it says it needs FUSE, install it
(`sudo apt install libfuse2` on Ubuntu 22.04) or run it with `--appimage-extract-and-run`. **View › Help › Command
line** in the program installs the `kristyx` command and adds Kristyx to the applications menu.

### MACE

The energies need PyTorch and MACE. Kristyx installs them in its own folder the first time a MACE tool is used (about
2.6 GB to download for an NVIDIA GPU, less for an Apple GPU or the CPU). Each MACE model downloads once when first
chosen.

## Report a problem or an idea

Open an [issue](https://github.com/nlesc-nano/Kristyx-releases/issues) with the version (**Help › About**), your
system, what you did and what happened, and the file that shows the problem if you can share it. Security problems:
see [SECURITY.md](SECURITY.md), not a public issue.

## How to cite

If you use Kristyx in your work, please cite it:

> El Adel, A. Kristyx (version 1.6.0) [Computer software]. https://github.com/nlesc-nano/Kristyx-releases

[CITATION.cff](CITATION.cff) holds the citation; the **Cite this repository** button in the About sidebar of this page
gives it as APA or BibTeX. When you use the charge flow, Bader charges or QD Builder, please also cite the papers listed
in the release notes.

## License

Kristyx is free, under the [Apache License 2.0](LICENSE), created by Abdessamad El Adel (BCMaterials, Basque Center for
Materials, Applications and Nanostructures). Copies of Kristyx carry its [NOTICE](NOTICE). Releases up to 1.5.1 were
published under the MIT License.

The installers ask you to accept the [end-user license agreement](EULA.txt): Kristyx itself is under the Apache License
2.0, and the third-party components it bundles are under their own licenses, listed in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) and installed with the program (Qt and the FFmpeg libraries of Qt
Multimedia under the LGPL, Python, Intel OSPRay, QD Builder and its Python packages, the NVIDIA OptiX programs and VisRTX
on Windows, and on Linux the system libraries the AppImage carries). The full list of changes is in
[CHANGELOG.md](CHANGELOG.md).
