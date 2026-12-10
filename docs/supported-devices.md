# Supported Boards and Devices

You need two pieces of hardware: a PCILeech FPGA board to run the firmware, and a donor PCIe card to clone. This page lists the boards the generator builds for and what a donor needs.

## FPGA boards

Pass the name in the first column to `--board`.

| `--board` | Board | FPGA part | Max lanes |
| --- | --- | --- | --- |
| `pcileech_35t325_x1` | CaptainDMA 35T x1 (325) | `xc7a35tcsg324-2` | 1 |
| `pcileech_35t325_x4` | CaptainDMA 35T x4 | `xc7a35tcsg324-2` | 4 |
| `pcileech_35t484_x1` | CaptainDMA 35T x1 | `xc7a35tfgg484-2` | 1 |
| `pcileech_75t484_x1` | CaptainDMA 75T | `xc7a75tfgg484-2` | 1 |
| `pcileech_100t484_x1` | CaptainDMA 100T | `xc7a100tfgg484-1` | 1 |
| `pcileech_100t484_m2` | CaptainDMA M2 100T | `xc7a100tfgg484-1` | 1 |
| `pcileech_100t484_x4` | ZDMA 100T | `xc7a100tfgg484-1` | 4 |
| `pcileech_enigma_x1` | Enigma X1 | `xc7a75tfgg484-2` | 1 |
| `pcileech_squirrel` | PCIe Squirrel | `xc7a35tfgg484-2` | 1 |
| `pcileech_pciescreamer_xc7a35` | PCIeScreamer | `xc7a35tcsg324-2` | 1 |
| `pcileech_screamer_m2` | ScreamerM2 | `xc7a35tcsg324-2` | 4 |
| `pcileech_gbox` | GBOX (Thunderbolt 3) | `xc7a35tfgg484-2` | 4 |
| `pcileech_netv2_35t` | NeTV2 35T | `xc7a35tfgg484-2` | 4 |
| `pcileech_netv2_100t` | NeTV2 100T | `xc7a100tfgg484-1` | 4 |
| `pcileech_ac701` | Xilinx AC701 with FT601 | `xc7a200tfbg676-2` | 4 |

Notes:

- `pcileech_100t484_m2` builds the same project as `pcileech_100t484_x1`.
- All boards are Artix-7 parts, which the free edition of Vivado supports. See [Vivado Setup](vivado-setup.md).
- Requester tracking is available on the CaptainDMA 100T and 75T. See [MSI-X and Requester Support](msix-and-requester.md) for per-board feature coverage.
- The TUI doesn't offer `pcileech_enigma_x1`, `pcileech_squirrel` or `pcileech_pciescreamer_xc7a35` yet. Build those boards from the command line.

If you pass an unknown name, the build stops with `Unknown board` and lists the valid options.

## Where board files come from

Board definitions, IP and constraints come from the `voltcyclone-fpga` repository:

| Install | Location |
| --- | --- |
| pip | Bundled in the package under `pcileechfwgenerator/voltcyclone_fpga` |
| Source checkout | The `lib/voltcyclone-fpga` git submodule |
| Container (Stage 2) | Fetched at the commit your checkout pins when the image is built |

A source checkout is used first when present. A board is offered only if its directory exists in those files.

## Boards not found

**Source checkout:** the submodule isn't initialized. This is the most common cause.

```bash
git submodule update --init --recursive
```

**pip install:** the bundled board files are missing. Check that the package lists them, and reinstall into a clean venv if it doesn't:

```bash
pip show -f pcileechfwgenerator | grep voltcyclone_fpga
```

**Container:** the image fetches the board files when it's built. If that fails, check network access to GitHub, or generate locally with `--container-mode local`. See [Container Builds](container-builds.md).

## Donor device requirements

The donor is the card whose identity the firmware takes on. It must:

- Be a physical PCIe card in the build host. There is no synthetic donor mode.
- Have at least one memory BAR.
- Bind to `vfio-pci`, with IOMMU enabled. Ideally it sits alone in its IOMMU group; every device in the group goes offline with it.
- Return real config space. All-zero or `FFFF` vendor and device IDs are rejected.

For the best result, keep the donor's normal Linux driver installed. Collection traces that driver to learn register behavior. Without it, unlearned registers are served read-only.

Avoid onboard devices, your boot disk, your only network card, and graphics cards. Taking any of them offline can hang or disconnect the host.

Check a donor before building:

```bash
pcileech-sudo check --device 0000:03:00.0
```

Add `--fix` to write the suggested fixes to a script, or `--fix --interactive` to be asked whether to run it. The [Donor Card Guide](donor-cards-guide.md) has recommended cards and symptoms of a bad donor.
