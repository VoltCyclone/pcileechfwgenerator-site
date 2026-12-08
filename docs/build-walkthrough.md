# Build Walkthrough

A full build, start to finish, with each stage explained. It runs on two boards so you can see where they differ: `pcileech_35t325_x1` (smaller FPGA) and `pcileech_75t484_x1` (more headroom). Both build on Vivado's free tier.

The two boards differ only in the board name you pass. Everything else applies to both. Where it matters, the difference is called out as **35t** vs **75t**.

## Before you start

You should already have:

- A Linux host with VT-d or AMD-Vi enabled in BIOS and IOMMU enabled in the kernel (`intel_iommu=on` or `amd_iommu=on` in the GRUB cmdline; reboot once after editing). See [Installation](installation.md).
- A donor PCIe card. See the [donor cards guide](donor-cards-guide.md).
- The PCILeech board, ready to program. Flashing comes last.
- Vivado 2022.2 or newer, free tier, for Stage 3. From 2026.1 the free tier needs a license file. See [Vivado setup](vivado-setup.md).
- Podman, if you want to run Stage 2 in a container (optional).

This walkthrough uses the BDF `0000:03:00.0`. Substitute your donor's BDF from `lspci -Dnn`.

## 0. Install

```bash
python3 -m venv ~/.pcileech-venv
source ~/.pcileech-venv/bin/activate
pip install "pcileechfwgenerator[tui]"

echo "alias pcileech-sudo='sudo -E ~/.pcileech-venv/bin/python3 -m pcileechfwgenerator.pcileech_main'" >> ~/.bashrc
source ~/.bashrc

sudo modprobe vfio vfio-pci
pcileech version
```

If `pip install` fails with `externally-managed-environment`, you skipped the venv. Go back and create it.

## 1. Pre-flight check

`check` validates VFIO, IOMMU and the donor's driver binding without building anything. Run it on a new donor or host before a build.

```bash
pcileech-sudo check --device 0000:03:00.0 --interactive --fix
```

It prints a diagnostic report: an overall status, whether the build can proceed, and a line per check with a fix suggestion for anything that failed. With `--interactive --fix` it offers to write and run a remediation script (unbinding the kernel driver, binding `vfio-pci`, and so on). Re-run until the report says it can proceed.

Common stoppers:

- **The donor shares its IOMMU group with another device.** You cannot bind one without the other going offline. Use a different PCIe slot or donor.
- **A kernel driver is bound to the donor.** `--fix` offers to unbind it and bind `vfio-pci`.
- **Vendor and device read as `ffff:ffff`.** The donor is not enumerated. Reseat the card.

## 2. Stage 1: collect device data

This is the only stage that touches real hardware. It runs on the host as root.

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_35t325_x1 --host-collect-only
```

For **75t**, only the board name changes:

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_75t484_x1 --host-collect-only
```

Stage 1 reads the 4 KB config space, walks the capability chain, reads the BAR layout, copies the MSI-X table, and (unless you pass `--no-mmio-learning`) traces the native driver with `mmiotrace` to learn register behavior. During tracing the kernel takes all but one CPU offline, so it is kept short. It writes:

```
pcileech_datastore/
├── device_context.json     # collected donor data
└── msix_data.json          # MSI-X table copy
```

Once you have these you can disconnect the donor and run every later stage without it.

If Stage 1 fails:

- `Root privileges required for hardware access` means you forgot `pcileech-sudo`.
- `VFIO modules not loaded` means you need `sudo modprobe vfio vfio-pci`.
- `Invalid BDF format` means the BDF is missing its domain prefix or is mispunctuated. The form is `XXXX:XX:XX.X`, for example `0000:03:00.0`.
- A host freeze almost always means you picked an onboard device. Reboot and pick a different donor.

## 3. Stage 2: generate firmware

This stage turns the Stage 1 JSON into SystemVerilog, hex and TCL. It needs neither VFIO nor root. Run it in a container (more reproducible) or locally.

In a container:

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_35t325_x1 --container-mode container
```

The container image is built on first use from a git checkout. A pip install has no container build context; in that case use local mode. See [Container builds](container-builds.md).

Locally:

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_35t325_x1 --local
```

Either way, generated sources land in `pcileech_datastore/output/`, including `build_all.tcl`, the only Stage 3 entry script.

If Stage 2 fails:

- `Device configuration is missing from template context` means the Stage 1 JSON is empty or malformed. Re-run Stage 1.
- No container runtime found: install Podman, or pass `--container-mode local`.

## 4. Stage 3: Vivado synthesis

Vivado runs unattended in batch mode and writes a bitstream, but only after the build gates pass.

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_35t325_x1 --vivado-jobs 8
```

For **75t**, swap the board name. Raise `--vivado-jobs` up to your physical core count to speed synthesis.

Stage 3 runs only through the generated `build_all.tcl`. It runs synthesis, then implementation, then the [build gates](build-gates.md): routed timing, clock coverage, DRC and CDC checks. A bitstream is written only if every gate passes. It is then copied to `pcileech_datastore/output/<board>/output/`.

Expect roughly 8 to 15 minutes for 35t and 15 to 25 minutes for 75t on a recent 8-core desktop.

If Stage 3 fails, read `pcileech_datastore/output/error_report.txt` first; it is the parsed summary. See [Vivado setup](vivado-setup.md#common-errors-and-what-they-mean) for the common errors. Quick triage:

- `Vivado not found in PATH` means you need to source `settings64.sh` or pass `--vivado-path`.
- A `[Place 30-640]` error means the FPGA is full. This is a 35t-only failure; move to 75t.
- A timing, clock, DRC or CDC error means a build gate stopped the build before a bitstream was written.
- A license error at launch (`[Common 17-3969]`) means Vivado 2026.1 or newer found no license file. See [Vivado setup](vivado-setup.md#edition-and-license).

## 5. Flash the bitstream

Flashing uses the λConcept `usbloader` tool, which must be installed and on your PATH. Point `flash` at the `.bit` file. It lists the connected USB programmers and asks you to pick one, then flashes with `usbloader`.

```bash
pcileech-sudo flash pcileech_datastore/output/pcileech_35t325_x1/output/<top>.bit
```

For 75t, use that board's output path. Power-cycle the board after flashing for the new firmware to take effect.

If no programmer is listed, check that the board's USB cable is in the JTAG port (not a separate UART port) and that no other tool is holding the device open.

## 6. Test the cloned device

Power-cycle the host, or hot-replug the board if the slot supports it, then look for the device:

```bash
lspci -Dnn
sudo lspci -nnvvv -s <new-bdf>
```

The cloned board should claim the donor's vendor and device IDs and show the same capability chain Stage 1 read. If `lspci` shows generic IDs, the bitstream did not load; re-flash and power-cycle.

## Pitfalls across the whole flow

- **Mixing a Stage 1 capture with a different board.** The board sets the FPGA family. Re-run Stage 1 if you change boards.
- **Re-running Stage 1 against a new donor without clearing the datastore.** Collection never overwrites an existing capture; collect into a fresh `--datastore` for each donor.
- **Trying to run Vivado inside the container.** Stage 2 runs in the container; Stage 3 always runs on the host. If you see `Container detected`, the tool exports a script to run on the host instead.

Once you have done this once, the main per-build cost is Stage 3's Vivado time.
