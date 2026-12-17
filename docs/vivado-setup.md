# Vivado Setup

This covers running Vivado synthesis for PCILeech firmware: which edition to install, which version to use, how the tool finds Vivado, and the common synthesis errors.

The generator does not pin a Vivado version. It shells out to whatever `vivado` it finds. Vivado 2022.2 or newer works. One case is stricter: a CaptainDMA 100T or 75T build that uses the requester startup guard requires Vivado 2026.1 or newer (see [MSI-X and requester support](msix-and-requester.md)).

## Edition and license

AMD changed Vivado licensing in 2026.1. Which edition you need depends on the version you install.

### Vivado 2026.1 and newer

Vivado will not start without a license file, even on the free tier. Without one, every build stops at launch with `[Common 17-3969] Vivado Design Suite cannot be launched because a valid license was not found`.

The free tier is now called **BASIC**. It covers every 7-series part, which includes every board this project supports. To get it:

1. Sign in at <https://www.xilinx.com/getlicense> with your AMD account.
2. On **Create New Licenses**, select the free Vivado BASIC license and click **Generate Node-Locked License**. It is locked to the MAC address of the machine that will run Vivado.
3. Save the `.lic` file in `~/.Xilinx/` on that machine.

Things to know about BASIC:

- It expires after 12 months. Renewal is free.
- It covers major releases only, such as 2026.1 or 2026.2, and not point releases such as 2026.1.1.
- If one `.lic` file holds BASIC and another license, Vivado uses the first tier it finds. Keep BASIC in its own file.

### Vivado 2025.2 and older

The free **Vivado ML Standard** edition works for every supported board except `pcileech_ac701`. It needs no license file. ("WebPACK" is the old name for Standard.)

| Board | FPGA part | Edition on 2025.2 and older |
|---|---|---|
| `pcileech_squirrel`, `pcileech_35t484_x1`, `pcileech_gbox`, `pcileech_netv2_35t` | `xc7a35tfgg484-2` | Standard (free) |
| `pcileech_pciescreamer_xc7a35`, `pcileech_35t325_x1`, `pcileech_35t325_x4`, `pcileech_screamer_m2` | `xc7a35tcsg324-2` | Standard (free) |
| `pcileech_enigma_x1`, `pcileech_75t484_x1` | `xc7a75tfgg484-2` | Standard (free) |
| `pcileech_100t484_x1`, `pcileech_100t484_m2`, `pcileech_100t484_x4`, `pcileech_netv2_100t` | `xc7a100tfgg484-1` | Standard (free) |
| `pcileech_ac701` | `xc7a200tfbg676-2` | Enterprise (paid) |

To avoid paying for a license on 2025.2 and older, use a 35t, 75t or 100t board. `pcileech_75t484_x1` and `pcileech_35t325_x4` are the two recommended defaults.

### Licenses when running as root

The tool runs as root through `sudo`, so Vivado runs as root too. On Ubuntu 25.10 and newer, `sudo` drops your environment even with `-E`, so Vivado looks in `/root/.Xilinx` instead of your own `~/.Xilinx`.

- **PCILeechFWGenerator 0.23.2 and newer:** if neither `XILINXD_LICENSE_FILE` nor `LM_LICENSE_FILE` is set, the tool points Vivado at the `~/.Xilinx` folder of the user who ran `sudo`. A license saved there just works.
- **Older releases:** copy the license into root's folder with `sudo mkdir -p /root/.Xilinx && sudo cp ~/.Xilinx/*.lic /root/.Xilinx/`, or upgrade.

The node-locked license is tied to the machine, not the user, so root can use the same file.

## Version

Stage 3 builds the project from the generated `build_all.tcl`, not from a board's own project scripts, so board flow strings do not matter. Use Vivado 2022.2 or newer. Older versions can fail to open the generated PCIe IP.

The exception is the requester startup guard on the CaptainDMA 100T and 75T, which requires Vivado 2026.1 or newer (exactly 2026.1 on releases up to 0.24.11), so it also needs a BASIC license.

If you don't want to manage a license file, 2025.2 is the last release that runs without one. It can't build donors that need the requester startup guard (all four completion-timeout ranges, Completion Timeout Disable and no Extended Tag Field). Those need 2026.1 or newer. Otherwise, install 2026.1 or newer and generate a BASIC license. Either way, a 7-series-only install takes about 70 GB.

## Install on Linux

```bash
# 1. Download the Xilinx Unified Installer (Linux) from
#    https://www.xilinx.com/support/download.html
#    For 2025.2 and older, pick Vivado ML Standard Edition.
#    For 2026.1 and newer, also generate a BASIC license (see above).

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
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_75t484_x1 \
    --vivado-path /tools/Xilinx/2025.1/Vivado
```

## Other platforms

Vivado runs on Windows, but the PCILeech host pipeline (VFIO) does not, and WSL2 does not expose VFIO. Xilinx does not ship Vivado for macOS. On either, run the whole pipeline, Vivado included, on a Linux host.

## Disk and RAM

- Disk: about 70 GB after install with only 7-series devices selected. The full install is far larger.
- RAM: 8 GB minimum for the 35t and 75t boards; 16 GB recommended for `pcileech_100t484_x4` and `pcileech_ac701`.

## Running Vivado from PCILeech

The full pipeline runs Stage 3 automatically:

```bash
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_75t484_x1
```

Vivado flags:

| Flag | Default | Notes |
|---|---|---|
| `--vivado-path PATH` | auto | Override discovery. Point at the directory containing `bin/vivado`. |
| `--vivado-jobs N` | `4` | Parallel synthesis jobs, up to your physical core count. |
| `--vivado-timeout SECONDS` | no limit | Stop Vivado after this many seconds (60 to 86400). Overrides `PCILEECH_VIVADO_TIMEOUT`. Works from 0.24.2; earlier releases ignored it. |

To set a limit without the flag, export `PCILEECH_VIVADO_TIMEOUT` in seconds before running `pcileech-sudo`, which keeps your environment.

The bitstream is copied to `pcileech_datastore/output/<board>/output/` after the build gates pass. Vivado is invoked in batch mode through the generated `build_all.tcl`, the only Stage 3 entry. A board's own `vivado_*.tcl` scripts are not used. See [Build gates](build-gates.md).

## Common errors and what they mean

When a build fails, read `pcileech_datastore/output/error_report.txt` first. It strips ANSI codes and groups errors by category.

| Vivado error | Means | Common cause | Fix |
|---|---|---|---|
| `[Common 17-3969]` | Vivado will not start: no license | Vivado 2026.1 or newer with no license file it can see. | Generate a free BASIC license and save it in `~/.Xilinx/`. If it is already there, see [Licenses when running as root](#licenses-when-running-as-root). |
| `[Common 17-349]` | License problem | Synthesizing a part the installed edition or license does not cover. | Check the board's part against [Edition and license](#edition-and-license). |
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
- `Unqualified requester Vivado version <version>`: this donor needs the CaptainDMA 100T or 75T startup guard, which runs on Vivado 2026.1 or newer. Build with 2026.1 or newer. See [Troubleshooting](troubleshooting.md#vivado).
- `Bitstream not found at ...`: the `.bit` was not where Vivado reported it, often a permissions issue in `pcileech_datastore/output/`.

## "Vivado not found"

Two distinct messages:

1. `Vivado not found in PATH. Use --vivado-path to specify installation directory.`: Vivado is not on PATH or in any standard location. Source `settings64.sh`, set `$XILINX_VIVADO`, or pass `--vivado-path`.
2. `Vivado executable not found at <path>`: you passed `--vivado-path` but `bin/vivado` is not under it. Point at the directory that contains `bin/`, not at the binary.

## "Container detected"

The Stage 2 container has no Vivado. Stage 3 always runs on the host. If the build tries to launch Vivado inside the container, it exports a script to run on the host instead. Run the whole pipeline with `--container-mode local`, or run the exported `run_vivado_on_host.sh` on the host. That script checks the build inputs before Vivado starts and checks the result afterwards. Running `build_all.tcl` yourself skips both checks.

## Where to look when it fails

In order:

1. `pcileech_datastore/output/error_report.txt`: the parsed summary.
2. `pcileech_datastore/output/vivado_build.log`: the full Vivado batch log.
3. `pcileech_datastore/output/<board>/reports/`: the timing, clock, DRC and CDC reports from the build gates.

If `error_report.txt` is not written (an error before the parser engages), start at the bottom of `vivado_build.log` and scroll up to the first `ERROR:`.
