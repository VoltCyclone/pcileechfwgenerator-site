# Vivado Setup

This covers running Vivado synthesis for PCILeech firmware: which edition to install, which version to use, how the tool finds Vivado, and the common synthesis errors.

The generator does not pin a Vivado version. It shells out to whatever `vivado` it finds. The README states Vivado 2022.2 or newer. One case is stricter: a CaptainDMA 100T build that uses the requester startup guard requires Vivado 2026.1 (see [MSI-X and requester support](msix-and-requester.md)).

## Edition: Standard or paid

For every board this project supports except `pcileech_ac701`, the free **Vivado ML Standard** edition works. It needs no license file. The legacy "WebPACK" name was retired in 2022.x; modern Vivado has three tiers:

- **Standard edition:** free, no node-locked license. Covers the 7-series parts these boards use.
- **Enterprise edition:** paid. Required for `pcileech_ac701`, whose `xc7a200t` part Standard does not cover.
- **Vivado AI / Versal edition:** not relevant here.

| Board | FPGA part | Edition |
|---|---|---|
| `pcileech_squirrel`, `pcileech_35t484_x1`, `pcileech_gbox`, `pcileech_netv2_35t` | `xc7a35tfgg484-2` | Standard (free) |
| `pcileech_pciescreamer_xc7a35`, `pcileech_35t325_x1`, `pcileech_35t325_x4`, `pcileech_screamer_m2` | `xc7a35tcsg324-2` | Standard (free) |
| `pcileech_enigma_x1`, `pcileech_75t484_x1` | `xc7a75tfgg484-2` | Standard (free) |
| `pcileech_100t484_x1`, `pcileech_100t484_m2`, `pcileech_100t484_x4`, `pcileech_netv2_100t` | `xc7a100tfgg484-1` | Standard (free) |
| `pcileech_ac701` | `xc7a200tfbg676-2` | Enterprise (paid) |

To keep costs down, stay on any of the 35t, 75t or 100t boards. `pcileech_75t484_x1` and `pcileech_35t325_x4` are the two recommended defaults.

## Version

Stage 3 builds the project from the generated `build_all.tcl`, not from a board's own project scripts, so board flow strings do not matter. Use Vivado 2022.2 or newer. Older versions can fail to open the generated PCIe IP.

The exception is the requester startup guard on the CaptainDMA 100T, which requires Vivado 2026.1.

Install the latest Standard edition your host can spare the disk for (about 70 GB after a 7-series install).

## Install on Linux

```bash
# 1. Download the Xilinx Unified Installer (Linux) from
#    https://www.xilinx.com/support/download.html
#    Pick the latest Vivado ML Standard Edition for Linux.

# 2. Run it
chmod +x Xilinx_Unified_2025.1_*_Lin64.bin
./Xilinx_Unified_2025.1_*_Lin64.bin

# When prompted, choose:
#   Product: Vivado
#   Edition: Vivado ML Standard
#   Devices: 7 Series  (uncheck the rest to save disk)
#   Install path: /tools/Xilinx  (the tool searches here)

# 3. Make Vivado discoverable
echo 'source /tools/Xilinx/2025.1/Vivado/settings64.sh' >> ~/.bashrc
source ~/.bashrc

# 4. Verify
vivado -version
```

## How the tool finds Vivado

The runner looks for `vivado` in this order:

1. `vivado` on `$PATH`.
2. The `$XILINX_VIVADO` environment variable.
3. The standard install roots `/opt/Xilinx/Vivado`, `/tools/Xilinx/Vivado`, `/usr/local/Xilinx/Vivado` and `~/Xilinx/Vivado`.
4. The pattern `/tools/Xilinx/<version>/Vivado`.

You can bypass discovery with `--vivado-path`, pointing at the directory that contains `bin/vivado`:

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_35t325_x1 \
    --vivado-path /tools/Xilinx/2025.1/Vivado
```

## Other platforms

Vivado runs on Windows, but the PCILeech host pipeline (VFIO) does not, and WSL2 does not expose VFIO. Xilinx does not ship Vivado for macOS. On either, run the generator on a Linux host; if you must, run Vivado on a separate Linux box and copy the generated artifacts across.

## Disk and RAM

- Disk: about 70 GB after install with only 7-series devices selected. The full install is far larger.
- RAM: 8 GB minimum for the 35t and 75t boards; 16 GB recommended for `pcileech_100t484_x4` and `pcileech_ac701`.

## Running Vivado from PCILeech

The full pipeline runs Stage 3 automatically:

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_35t325_x1
```

Vivado flags:

| Flag | Default | Notes |
|---|---|---|
| `--vivado-path PATH` | auto | Override discovery. Point at the directory containing `bin/vivado`. |
| `--vivado-jobs N` | `4` | Parallel synthesis jobs, up to your physical core count. |

The bitstream is copied to `pcileech_datastore/output/<board>/output/` after the build gates pass. Vivado is invoked in batch mode through the generated `build_all.tcl`, the only Stage 3 entry. A board's own `vivado_*.tcl` scripts are not used. See [Build gates](build-gates.md).

## Common errors and what they mean

When a build fails, read `pcileech_datastore/output/error_report.txt` first. It strips ANSI codes and groups errors by category.

| Vivado error | Means | Common cause | Fix |
|---|---|---|---|
| `[Common 17-349]` | License problem | Synthesizing a part the installed edition does not cover. | Check the board's part against the edition table above. Reinstall Standard with 7-Series enabled. |
| `[Synth 8-6859]` | Multi-driven net | Often a stale `device_context.json`. | Delete `pcileech_datastore/` and rerun Stage 1. |
| `[Timing 38-282]` | Timing not met | PCIe clock constraints or pipeline depth. Routed timing must pass before a bitstream is written. | Rerun, or move to a larger board. |
| `[Place 30-640]` | Cannot fit | FPGA too small, most often on 35t boards. | Move to `pcileech_75t484_x1` or `pcileech_100t484_x1`. |
| `[Route 35-39]` | Routing congestion | Board or package mismatch for the target FPGA. | Confirm `--board` matches the physical board; `xc7a35tfgg484` and `xc7a35tcsg324` are different packages. |
| `[HDL 9-806]` | SystemVerilog syntax error | An oddly shaped donor capability list, or a generator bug. | Inspect the named file and line. Open an issue with the generated source attached. |
| `[IP_Flow 19-3664]` | PCIe IP generation failed | Vivado too old for the generated IP. | Use Vivado 2022.2 or newer. |

The generated `build_all.tcl` also raises its own errors, which are not Vivado error codes:

- `Synthesis failed`: synthesis did not reach 100%. Look for the first `ERROR:` above it in the log.
- `Post-route physical optimization failed`: the post-route checkpoint did not complete. Usually timing or routing.
- `Bitstream generation failed`: implementation ran but bitstream writing did not reach 100%.
- `Bitstream not found at ...`: the `.bit` was not where Vivado reported it, often a permissions issue in `pcileech_datastore/output/`.

## "Vivado not found"

Two distinct messages:

1. `Vivado not found in PATH. Use --vivado-path to specify installation directory.`: Vivado is not on PATH or in any standard location. Source `settings64.sh`, set `$XILINX_VIVADO`, or pass `--vivado-path`.
2. `Vivado executable not found at <path>`: you passed `--vivado-path` but `bin/vivado` is not under it. Point at the directory that contains `bin/`, not at the binary.

## "Container detected"

The Stage 2 container has no Vivado. Stage 3 always runs on the host. If the build tries to launch Vivado inside the container, it exports a script to run on the host instead. Run the whole pipeline with `--container-mode local`, or run the exported `build_all.tcl` on the host.

## Where to look when it fails

In order:

1. `pcileech_datastore/output/error_report.txt`: the parsed summary.
2. `pcileech_datastore/output/vivado_build.log`: the full Vivado batch log.
3. `pcileech_datastore/output/<board>/reports/`: the timing, clock, DRC and CDC reports from the build gates.

If `error_report.txt` is not written (an error before the parser engages), start at the bottom of `vivado_build.log` and scroll up to the first `ERROR:`.
