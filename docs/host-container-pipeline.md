# How a Build Works

A build runs in three stages. Only the first touches the donor, and only the first and last need the host.

| Stage | Runs on | Needs |
| --- | --- | --- |
| 1. Collect | Host, as root | The donor card, VFIO and IOMMU |
| 2. Generate | Host or container | The collected data |
| 3. Synthesize | Host | Vivado |

## Stage 1: collect

The tool binds the donor to VFIO and reads its config space, BARs, capability chain and MSI-X table. It then learns register behavior by tracing the donor's native driver with `mmiotrace`. Skip the tracing with `--no-mmio-learning`, or trace only the driver probe without exercising the device with `--no-mmio-exercise`.

The results go into the datastore. If the datastore already holds a capture, the tool skips this stage and reuses it.

## Stage 2: generate

The tool renders SystemVerilog, TCL and COE files from the collected data. This stage never reads the device, so it can run in a container.

- `--container-mode auto` (the default) uses a container when one is available and asks you to choose at a terminal.
- `--container-mode container` always uses a container.
- `--container-mode local` or `--local` runs on the host.

See [Container Builds](container-builds.md) for what the container needs.

## Stage 3: synthesize

Vivado runs in batch mode on the host through the generated `build_all.tcl`. The tool finds Vivado on your `PATH`, or you can point it at an install with `--vivado-path`. Use `--vivado-jobs` to set parallel jobs (default 4).

Stage 3 refuses generated files that changed after Stage 2 finished. The bitstream is written only after routed timing, clock coverage, DRC and CDC checks pass. See [Build Gates](build-gates.md).

## Datastore layout

The datastore defaults to `pcileech_datastore` in the current directory. Change it with `--datastore`.

```
pcileech_datastore/
├── device_context.json     # donor config space, BARs and capabilities
├── msix_data.json          # donor MSI-X data
├── register_learning.json  # learned register behavior, when tracing ran
├── CAPTURE_WARNING.txt     # reminder that the capture holds your donor's identity
└── output/                 # generated files, build_all.tcl, and the bitstream
```

Use `--output` to put generated files somewhere other than `<datastore>/output`.

!!! warning
    The datastore contains your donor's real identifiers. Keep it private.

## Run the stages separately

Collect only, then stop:

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_35t325_x1 --host-collect-only
```

Generate from that capture without running Vivado:

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_35t325_x1 --templates-only
```

Generate and synthesize from that capture by running the same command without `--templates-only`. There is no option to run only Stage 3; a rebuild always regenerates first.

Use the same `--datastore` for every step. When a build reuses a capture, it first checks the device at the captured address:

- **Donor present and matching:** a normal build.
- **No device at that address:** an unverified offline build, with a warning and a prompt. See [Offline Captures](offline-captures.md).
- **A different device at that address:** the build stops with an error.

The tool never overwrites a capture. To collect again, use a new `--datastore` or delete the old one. If an earlier collection was interrupted, the build refuses the partial capture and asks you to do the same.
