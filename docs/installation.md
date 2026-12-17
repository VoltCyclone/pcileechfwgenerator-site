# Installation

Follow these steps in order. They cover a Linux host from a clean state through a working, VFIO-ready install.

## Requirements

- Linux only: Ubuntu 22.04+ or Debian 12+. macOS, Windows and WSL2 do not expose VFIO and are not supported.
- Python 3.11 or newer.
- A donor PCIe card. An inexpensive NIC works well.
- Vivado 2022.2 or newer, if you want to build a bitstream (optional; see [Vivado setup](vivado-setup.md)).
- Podman, if you want to run the generate stage in a container (optional).

## Install into a virtual environment

Modern distributions protect the system Python under PEP 668. Installing into it fails with `externally-managed-environment`, so install into a virtual environment.

```bash
python3 -m venv ~/.pcileech-venv
source ~/.pcileech-venv/bin/activate
pip install "pcileechfwgenerator[tui]"
pcileech version
```

The `[tui]` extra pulls in the interactive interface. Without it the TUI fails with `No module named 'textual'`.

The pip package bundles the board files, so a pip install finds boards with no git checkout.

!!! warning "Do not skip the virtual environment"
    Running `pip install pcileechfwgenerator` against the system Python fails with `externally-managed-environment` on current distros. Always use a venv.

## Set up the root alias

VFIO needs root, and `sudo pcileech` would run the system Python instead of the venv's. Run the venv's Python directly under sudo, and add an alias for it (`-E` keeps environment settings such as `PCILEECH_TELEMETRY`):

```bash
echo "alias pcileech-sudo='sudo -E ~/.pcileech-venv/bin/python3 -m pcileechfwgenerator.pcileech_main'" >> ~/.bashrc
source ~/.bashrc
```

After this, `pcileech-sudo` runs any command that needs root:

```bash
pcileech-sudo tui
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_75t484_x1
```

Use plain `pcileech` for commands that do not touch hardware, such as `pcileech version`.

## Enable IOMMU

IOMMU must be on in both the BIOS and the kernel for VFIO to work. Enable VT-d (Intel) or AMD-Vi (AMD) in your BIOS, then add the kernel parameters.

Edit `/etc/default/grub` and add to `GRUB_CMDLINE_LINUX`:

```bash
# Intel CPUs
intel_iommu=on iommu=pt

# AMD CPUs
amd_iommu=on iommu=pt
```

Then update GRUB and reboot:

```bash
sudo update-grub
sudo reboot
```

After the reboot, confirm it took:

```bash
cat /proc/cmdline        # should include intel_iommu=on or amd_iommu=on
dmesg | grep -i iommu    # should show IOMMU enabled
```

## Load the VFIO modules

```bash
sudo modprobe vfio vfio-pci
```

To load them on every boot:

```bash
echo vfio | sudo tee -a /etc/modules
echo vfio-pci | sudo tee -a /etc/modules
```

## Verify with check

The `check` command runs VFIO diagnostics. Run it on the whole system, or against a specific device by its BDF:

```bash
pcileech-sudo check
pcileech-sudo check --device 0000:03:00.0 --fix --interactive
```

Without flags it only reports. `--fix` writes the suggested commands to a script, and `--fix --interactive` asks whether to run it. Find a device's BDF with `lspci -Dnn`.

## Optional: Vivado

Vivado is only needed for Stage 3, which turns the generated files into a bitstream. You can generate all SystemVerilog, COE and TCL files without it by passing `--templates-only`.

Vivado's free tier covers the supported boards. From Vivado 2026.1 that tier needs a free license file; 2025.2 and older run without one. Some donors on the CaptainDMA 75T and 100T need Vivado 2026.1 or newer (exactly 2026.1 on releases up to 0.24.11) and can't build on 2025.2. Install Vivado, make `vivado` discoverable, then point builds at it. See [Vivado setup](vivado-setup.md) for the edition and version details and how the tool locates Vivado.

## Optional: container mode

Container mode runs Stage 2 (generation) in an isolated Podman container. The container never accesses VFIO; Stage 1 and Stage 3 still run on the host.

```bash
sudo apt install podman
```

The image is built on first use from a git checkout. A pip install has no container build context, so container mode needs a source checkout or `PCILEECH_SOURCE_DIR` pointing at one; otherwise use `--container-mode local`. See [Container builds](container-builds.md).

## Keep it up to date

From v0.24.10, the tool tells you when a newer release is on PyPI and prints the upgrade command for your install. For the venv above, that is:

```bash
~/.pcileech-venv/bin/python3 -m pip install --upgrade "pcileechfwgenerator[tui]"
```

`pcileech version` checks PyPI right away and says whether you are up to date. Other commands show a notice at startup, using a result saved from an earlier run, and refresh that result in the background at most once a day. If a build, capture, flash or check fails, the tool reminds you of the newer release, because the error may already be fixed.

The startup notice only appears in a terminal. When a command fails, the reminder is also written to piped logs. The saved result lives in `~/.cache/pcileechfwgenerator/`, or under `$XDG_CACHE_HOME` if you set it.

To turn the checks off, pass `--skip-version-check`, set `PCILEECH_DISABLE_UPDATE_CHECK` to any value, or set `DO_NOT_TRACK=1`. They are also off when `CI` is set or the tool runs in a container.

## Install from source

A source checkout needs the board submodule. Cloning without `--recurse-submodules` is the most common cause of "no boards available"; fix it with `git submodule update --init --recursive`.

```bash
git clone --recurse-submodules https://github.com/VoltCyclone/PCILeechFWGenerator.git
cd PCILeechFWGenerator
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

See [CONTRIBUTING.md](https://github.com/VoltCyclone/PCILeechFWGenerator/blob/main/CONTRIBUTING.md) for tests, code style and pull requests.

## Next steps

- [Quick start](quick-start.md): generate your first firmware.
- [Build walkthrough](build-walkthrough.md): each stage in detail.
- [Troubleshooting](troubleshooting.md): common issues and fixes.
