# Troubleshooting

Find your symptom below. Each entry gives the cause and the fix. Commands that need root use the `pcileech-sudo` alias from the [installation guide](installation.md).

Most problems are VFIO setup. Start with the built-in check:

```bash
pcileech-sudo check --device 0000:03:00.0
```

It checks the platform, IOMMU support, kernel parameters, VFIO modules, the vfio-pci driver, and the device's IOMMU group, driver and `/dev/vfio` node. Each failed check prints the commands that fix it. Add `--fix` to write those commands to a script, or `--fix --interactive` to be asked whether to run it.

## Install

**`externally-managed-environment`**
: You ran `pip` against the system Python. Install into a virtual environment, as the [installation guide](installation.md) shows.

**`No module named 'textual'`**
: You installed without the TUI extra. Run `pip install "pcileechfwgenerator[tui]"` in your venv.

**`Unsupported OS`, or no VFIO on the host**
: The tool needs Linux with VFIO. macOS, Windows and WSL2 are not supported. Use a real Linux host.

**`pip` refuses to install the package**
: The package needs Python 3.11 or newer. Check with `python3 --version`.

## VFIO and IOMMU

**`IOMMU not present in kernel parameters`**
: Enable VT-d (Intel) or AMD-Vi (AMD) in your BIOS or UEFI settings, then add `intel_iommu=on` or `amd_iommu=on` to the kernel command line and reboot. `pcileech-sudo check` prints the exact commands for your boot loader.

**`No IOMMU group found for <BDF>`**
: IOMMU is off in firmware or in the kernel. Fix it as above.

**Missing VFIO modules, or `vfio-pci driver not present in sysfs`**
: Load the modules:

    ```bash
    sudo modprobe vfio vfio-pci vfio_iommu_type1
    ```

**`Device shares IOMMU group <n> with <count> other device(s)`**
: Every device in a group must be bound to vfio-pci together. Move the donor to another slot, ideally one wired to the CPU, so it gets its own group. If the check says your kernel supports it, you can add `pcie_acs_override=downstream,multifunction` to the kernel command line. Stock kernels usually don't support it, and it weakens isolation between devices.

**`IOMMU group <n> is already in use by another process`**
: Another session, or a VM, holds the group. Stop it and try again.

**`A previous VFIO session for <BDF> did not confirm it restored the original driver binding`**
: An earlier run stopped before it put the donor back on its driver. Check the driver with `lspci -k -s <BDF>`, rebind it if needed, then delete the journal file named in the message.

**Register learning reports `kernel lacks mmiotrace (CONFIG_MMIOTRACE)` or `kernel lockdown (...) disables mmiotrace`**
: Your kernel can't trace the donor's driver. Lockdown is often turned on by Secure Boot. This doesn't stop the build. Registers that weren't observed are served read-only. To skip tracing on purpose, pass `--no-mmio-learning`.

!!! warning "Use a donor you can lose"
    Collection unbinds the donor from its driver. Don't use a device the host depends on, such as the boot disk or the only display adapter.

## Permissions and output directories

`pcileech-sudo` runs as root, so the files it writes are owned by root. Later runs as your own user, or the container, may not be able to write to them.

**`Cannot create output directory <path>: Permission denied`**
: The parent directory isn't writable. Create it yourself, or choose a directory you own with `--output`.

**`Output directory <path> is not writable. Current ownership: uid=... gid=...`**
: Take ownership back:

    ```bash
    sudo chown -R "$(id -u):$(id -g)" pcileech_datastore
    ```

**`Output directory <path> is not writable as root`**
: The filesystem is read-only, or it's an NFS mount with root squashing. Use a local directory with `--output` and `--datastore`.

**`Output directory <path> is not writable in container`**
: The container can't write to the mounted directory. Fix the ownership on the host as above. On SELinux systems (Fedora, RHEL), run `ls -Z` on the directory to check its label.

**`Cannot create constraints directory`, `Cannot write constraint file`, or `Failed to copy XDC constraint files from submodule: [Errno 13] Permission denied`**
: Same cause: the output directory belongs to another user. Fix the ownership as above.

## Boards not found

**`Missing voltcyclone-fpga submodule`, `voltcyclone-fpga submodule incomplete`, or `Board '<name>' not found`**
: In a source checkout, the board files come from a git submodule. Run:

    ```bash
    git submodule update --init --recursive
    ```

    A pip install bundles the board files. If a pip install can't find boards, reinstall into a clean venv. Check the board name against [Supported Devices](supported-devices.md).

**`Board <name> cannot produce a bitstream yet`**
: From 0.24.4, a full build needs a board whose clock-domain crossings are qualified. Without that, Vivado would fail at the CDC gate after a full run. Full builds support the CaptainDMA 75T (`pcileech_75t484_x1`, from 0.24.5) and the CaptainDMA 100T (`pcileech_100t484_x1`). For any other board, the build stops at startup, before Vivado runs. Add `--templates-only` to generate that board's RTL without Vivado.

## Container

The container runs only Stage 2 (templating). Collection and Vivado always run on the host. See [Container Builds](container-builds.md).

**`Container mode requested but no podman/docker available`**
: Install Podman, or build with `--container-mode local`.

**`The wheel does not bundle the container build context`**
: Container builds need a source checkout made with `git clone --recurse-submodules`. Run from that checkout, or use `--container-mode local`.

**Auto mode says it is falling back to local mode**
: With the default `--container-mode auto`, the tool uses local templating when no runtime or no source checkout is available. This is expected. Pass `--container-mode container` if you want the build to fail instead.

## Vivado

**`Vivado not found in PATH; specify --vivado-path`**
: `sudo` resets `PATH`, so sourcing Vivado's settings script in your shell doesn't help. Install Vivado under `/tools/Xilinx/<version>/Vivado`, where the tool looks by default, or pass the path:

    ```bash
    pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_75t484_x1 \
        --vivado-path /tools/Xilinx/2025.1/Vivado
    ```

**Vivado will not start: "a valid license was not found" (`[Common 17-3969]`)**
: Vivado 2026.1 and newer need a license file, even on the free BASIC tier. Generate one and save it in `~/.Xilinx/`. Releases before 0.23.2 run Vivado as root and look in `/root/.Xilinx` instead. See [Vivado setup](vivado-setup.md#edition-and-license).

**`Unqualified requester Vivado version <version>`**
: Your donor reports all four completion-timeout ranges, Completion Timeout Disable and no Extended Tag Field. On the CaptainDMA 75T and 100T, only a donor like that builds with the requester startup controller, which needs Vivado 2026.1 or newer, and the Vivado the build found is older. Install Vivado 2026.1 or newer and point the build at it with `--vivado-path` if it isn't found. From 2026.1 Vivado needs a license file even on the free tier, so also generate a free BASIC license (see [Vivado setup](vivado-setup.md#edition-and-license)). Releases up to 0.24.11 accept 2026.1 only. If the message says `Build with Vivado 2026.1.` and your Vivado is newer, build with 2026.1 or upgrade PCILeechFWGenerator to a later release.

**`Unqualified requester IP version: pcie_7x core revision <n>, need 27 or newer`**
: Same donors and boards as above. The Vivado the build used generated an older `pcie_7x` core than the startup controller was qualified on. Build with a Vivado 2026.1 install, or another install that ships `pcie_7x` 3.3 core revision 27 or newer.

**License errors for the PCIe IP**
: The free tier covers 7-series parts. UltraScale parts need a paid license. See [Vivado Setup](vivado-setup.md).

**Vivado stops on a timing, clock coverage, DRC or CDC gate, or says Stage 2 inputs are missing or changed**
: See [Build Gates](build-gates.md).

**Any other Vivado failure**
: The tool writes `vivado_build.log` and `error_report.txt` to the output directory. Start with `error_report.txt`. To check the generated RTL without Vivado, build with `--templates-only`.

## Offline captures

See [Offline Captures](offline-captures.md) for the full rules.

**A capture is rejected as incomplete, too old, or missing BAR sizes**
: It can't be repaired. Collect again into a new directory.

**A capture is refused on a different machine**
: Captures are tied to the host that collected them. Reinstalling the OS or regenerating `/etc/machine-id` has the same effect. Collect again on this machine.

**A non-interactive offline build refuses to start**
: Pass `--accept-offline-risk`.

**A rebuild against an existing `--datastore` stops with an error**
: A different device now sits at the captured PCI address. Use the right donor, or collect into a new datastore.

## TUI

**`Unsupported build settings: ...`**
: A profile saved by an older release asks for settings that no longer exist, such as `donor_dump` or `advanced_sv`. Open the profile, set each listed field to the value it names after `use`, and save.

**`Select a target board before building`**
: Pick a board in the configuration dialog.

**`behavior_profiling requires local_build; container profiling is unavailable`**
: Turn on local build, or turn off behavior profiling.

**`datastore must be outside the output directory`**
: Choose a datastore directory that isn't inside the output directory.

**`donor_info_file must point to an existing donor template JSON file`**
: Fix the path, or clear the field.

**A container build fails instead of falling back to local**
: In the TUI, container mode never falls back. Turn on local build, or install Podman.

## Getting help

1. Run the VFIO check for your donor and keep its output:

    ```bash
    pcileech-sudo check --device <BDF> --fix --interactive
    ```

2. From a source checkout, run `./help_ticket.sh`. It writes `pcileech_ticket_<date>_<time>.txt` with your system, Python, VFIO and container details. It also includes your hostname and the full `lspci -nn` list, so review it before you share it.

3. Error reports. When a run fails, the tool sends an anonymous error report in the background. From 0.24.2 it prints nothing about it, so there is no report ID to quote; include your board and the time of the failure instead. Reports are on by default. Device and vendor IDs, BDFs, serials, hostnames and usernames are scrubbed, and paths are reduced to their shape. For a failed Vivado build, the report also includes the step or build check that failed, the Vivado message IDs and the first few error messages, scrubbed the same way. From 0.24.8, builds for boards with the requester logic also report the board's completion-timeout ranges, whether it advertises Completion Timeout Disable and Extended Tags, and whether the startup qualification applied. These follow the donor wherever the board can copy it. A successful build sends a short report too: the board, version, final stage, a duration bucket, and Vivado timing and utilization. Both kinds of report carry an anonymous install ID, a random value stored in `~/.config/pcileechfwgenerator/install_id`, so we can tell when a failed build was later fixed. To print the report instead of sending it, set `PCILEECH_TELEMETRY=preview`. The `pcileech-sudo` alias uses `sudo -E`, so the variable reaches root commands:

    ```bash
    PCILEECH_TELEMETRY=preview pcileech-sudo build --bdf <BDF> --board <board>
    ```

    To turn reports off, add `--no-report-errors` to a command, or set `PCILEECH_TELEMETRY=0` or `DO_NOT_TRACK=1`. `DO_NOT_TRACK=1` always wins.

4. Ask on [Discord](https://discord.gg/dwQfMNsb7W), or open an issue with the [issue chooser](https://github.com/VoltCyclone/PCILeechFWGenerator/issues/new/choose). Include the exact command, the full error output and your board. Don't post captures or donor dumps publicly: they hold your donor's real identity.

Report security problems privately, as described in the project's [security policy](https://github.com/VoltCyclone/PCILeechFWGenerator/blob/main/SECURITY.md).
