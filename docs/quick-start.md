# Quick Start

The shortest path to your first firmware. This assumes you have finished the [installation](installation.md): a venv install, the `pcileech-sudo` alias, IOMMU enabled and the VFIO modules loaded.

For a fuller run with each stage explained, see the [build walkthrough](build-walkthrough.md).

## 1. Find your donor

List PCIe devices and note the BDF (the `0000:03:00.0` part) of your donor:

```bash
lspci -Dnn
```

## 2. Check the donor is ready

```bash
pcileech-sudo check --device 0000:03:00.0 --fix --interactive
```

`check` validates VFIO, IOMMU and the device's driver binding. With `--fix --interactive` it writes a fix script and offers to run it. Fix anything it flags before building.

## 3. Build

The simplest build is one command. Choose the board that matches your FPGA. Full builds support the CaptainDMA 75T (`pcileech_75t484_x1`) and 100T (`pcileech_100t484_x1`). Other boards stop at startup; use `--templates-only` for them.

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_75t484_x1
```

This runs all three stages: it collects donor data over VFIO, generates the firmware sources, then synthesizes a bitstream with Vivado. If Vivado is not installed, stop after generation:

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_75t484_x1 --templates-only
```

To use the guided interface instead of the command line:

```bash
pcileech-sudo tui
```

See the [TUI guide](tui-readme.md).

## 4. Look at the output

By default everything lands under `pcileech_datastore/`:

```
pcileech_datastore/
├── device_context.json    # collected donor data
├── msix_data.json         # collected MSI-X data
└── output/                # generated sources, build_all.tcl, and the .bit after synthesis
```

The bitstream, once Stage 3 finishes, is in `pcileech_datastore/output/<board>/output/`.

## 5. Flash (optional)

Flashing uses the λConcept `usbloader` tool, which must be installed. Point the `flash` command at the `.bit` file; it lists the connected USB programmers and asks you to pick one:

```bash
pcileech-sudo flash pcileech_datastore/output/pcileech_75t484_x1/output/<top>.bit
```

Power-cycle the board after flashing.

## Common options

| Option | Effect |
| --- | --- |
| `--host-collect-only` | Collect donor data, then stop (Stage 1 only). |
| `--templates-only` | Generate files but skip Vivado. |
| `--local` | Generate locally instead of in a container. |
| `--datastore DIR` | Where collected data and output go (default `pcileech_datastore`). |
| `--vivado-path PATH` | Use a specific Vivado install. |
| `--no-mmio-learning` | Skip driver tracing during collection. |

Run `pcileech build --help` for the full list.

## Collecting now, building later

Run Stage 1 on its own to capture the donor, then disconnect it:

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_75t484_x1 --host-collect-only
```

Later, build from the saved data in the same datastore. If the donor is still at that address it must match the capture; if it is absent the build becomes an unverified offline build and asks you to accept the risk:

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_75t484_x1 --datastore pcileech_datastore
```

The `capture collect`, `capture validate` and `capture import` subcommands, and `build --from-capture DIR`, cover the full offline flow. See [Offline captures](offline-captures.md).

## Next steps

- [Build walkthrough](build-walkthrough.md): each stage, with what to expect.
- [How a build works](host-container-pipeline.md): how the three stages fit together.
- [Supported boards and devices](supported-devices.md): board names and donor requirements.
- [Troubleshooting](troubleshooting.md): common issues and fixes.
