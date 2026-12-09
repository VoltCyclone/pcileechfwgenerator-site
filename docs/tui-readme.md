# TUI Guide

The TUI is an interactive front end for the same build that `pcileech build` runs. You pick a donor, set a board and options, and watch the build run. This page covers launching it, its settings, saved profiles and keyboard shortcuts.

## Launch

The TUI needs the `tui` extra, and root for VFIO:

```bash
pip install "pcileechfwgenerator[tui]"
pcileech-sudo tui
```

The TUI runs on Linux only. Without root it still starts, but the device checks that read VFIO and IOMMU state fail, so most donors show as unsuitable.

## Screen layout

- **Devices** (top left): every PCIe device on the host, with a search box, **Refresh**, **Details** and **Export List**.
- **Configuration** (top right): the current board and mode, with **Configure** and **Profiles**.
- **Compatibility**: why the selected device is or isn't a usable donor.
- **Build**: status, progress, **Start Build**, **Stop** and **View Logs**.
- **System status**: Podman, Vivado, USB devices, disk space and root access.
- **Notifications**: messages from the TUI, including warnings about profiles.

## Run a build

1. Select the donor in the device list. Press `Ctrl+D` to see its details.
2. Press `Ctrl+C` or click **Configure**, and pick your board in `board_type`. From 0.24.2 the list shows product names and includes every board the CLI accepts. See [Supported Boards and Devices](supported-devices.md) for the list.
3. Choose local or container generation (see the next section).
4. Click **Start Build** or press `Ctrl+S`.

**Start Build** stays disabled until the device and settings are valid. Hover over it to see why. Common reasons are no board selected, a device bound to another driver, a device with no memory BARs, or an unsupported setting from an older profile.

The TUI runs the whole pipeline: collection, generation and Vivado. See [How a Build Works](host-container-pipeline.md) for what each stage does.

## Settings

**Configure** shows every setting as a field. The ones you are most likely to change:

| Setting | Effect | CLI equivalent |
| --- | --- | --- |
| `board_type` | Target board. Required. | `--board` |
| `local_build` | Generate on the host instead of in a container | `--container-mode local` |
| `output_directory` | Where generated files and the bitstream go | `--output` |
| `datastore_directory` | Where collected donor data goes. Must be outside the output directory. | `--datastore` |
| `behavior_profiling`, `profile_duration` | Profile the donor for the given number of seconds. Needs `local_build`. | `--profile SECONDS` |
| `mmio_learning` | Learn registers by tracing the donor's driver. On by default. | `--no-mmio-learning` when off |
| `mmio_exercise` | Exercise the device while tracing. On by default. | `--no-mmio-exercise` when off |
| `writable_bar_fallback` | Serve writable RAM for a BAR with no learned register model. Not donor behavior. | `--writable-bar-fallback` |
| `strict_bar_fidelity` | Reject served memory BARs smaller than 4 KB instead of rounding up | `--strict-bar-fidelity` |
| `strict_cpl_timeout_fidelity` | Stop if the board can't represent the donor's completion-timeout settings | `--strict-cpl-timeout-fidelity` |
| `ft601_legacy_phy` | Use the older FT601 PHY (CaptainDMA 100T only) | `--ft601-legacy-phy` |
| `donor_info_file` | Donor template JSON that overrides collected values. Not an offline capture. | `--donor-template` |
| `debug_mode` | Verbose output. Needs `enable_logging`. | `--verbose` |

If `datastore_directory` is empty, the TUI uses a `pcileech_datastore` folder next to the output directory, or in the current directory when no output directory is set.

## Local or container generation

With `local_build` off, the TUI always generates in a container. That needs Podman (or Docker) and a source checkout of the generator. A pip install doesn't include the container build files, so turn `local_build` on if you installed with pip. See [Container Builds](container-builds.md).

Behavior profiling only works with `local_build` on.

## Profiles

A profile is a saved set of settings. Press `Ctrl+P` or click **Profiles** to load, delete, export, import or create one. **Create New** saves the current settings under a name you enter.

Profiles are JSON files in `~/.cache/pcileechfwgenerator/profiles/` in the home directory of the user running the TUI. Under `pcileech-sudo` that is usually root. Set `PCILEECH_CACHE_DIR` to use a different base directory. On first start, profiles from older releases in `~/.pcileech/profiles/` are copied to the new location.

If they don't exist, the TUI creates four starting profiles: Network Device Standard, Storage Device Optimized, Quick Development and Full Featured. Storage Device Optimized and Full Featured turn on behavior profiling and local generation.

### Older profiles

Older releases had settings the build no longer supports. When you load a profile that uses them:

- `advanced_sv`, `enable_variance` and `donor_dump` are reset to their defaults, and the Notifications panel shows a warning for each one.
- Any other unsupported value stays in the profile, and **Start Build** stays disabled with a message such as `Unsupported build settings: optimization_level (use 'balanced')`.

In **Configure**, these settings are labelled `override unavailable` along with the value to keep. Set each one to that value, then save the profile again.

| Setting | Required value |
| --- | --- |
| `device_type` | `generic` |
| `optimization_level` | `balanced` |
| `advanced_sv`, `enable_variance`, `donor_dump` | off |
| `enable_performance_counters`, `performance_counters` | off |
| `enable_error_counters`, `power_management`, `error_handling` | on |
| `flash_after_build`, `auto_install_headers`, `skip_board_check`, `disable_ftrace` | off |
| `custom_parameters`, `feature_flags` | `{}` |
| `compatibility_overrides` | `[]` |

## Cancel a build

Click **Stop** while a build runs. The TUI stops the build and every tool it started, including Vivado: it asks them to exit, waits briefly, then forces them. A stopped build leaves partial files in the output directory.

If you stop during collection, the datastore can be left with a partial capture. The next build refuses to reuse it, so delete that directory or set a different `datastore_directory`.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Ctrl+S` | Start build |
| `Ctrl+C` | Open configuration |
| `Ctrl+P` | Manage profiles |
| `Ctrl+R` or `F5` | Refresh the device list |
| `Ctrl+F` | Search and filter devices |
| `Ctrl+D` | Show details of the selected device |
| `Ctrl+L` | View build logs |
| `F1` or `Ctrl+H` | Help |
| `Esc` | Close a dialog |
| `Ctrl+Q` | Quit |

In the device list, move with the arrow keys, `Home`, `End`, `Page Up` and `Page Down`. `Tab` moves between controls.

!!! note
    `Ctrl+C` opens the configuration dialog. It doesn't quit. Use `Ctrl+Q` to quit.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `No module named 'textual'` | `pip install "pcileechfwgenerator[tui]"` in your venv |
| `ModuleNotFoundError` under sudo | Launch with `pcileech-sudo tui` so sudo uses the venv's Python |
| Every device shows as unsuitable | Run as root, and load VFIO with `sudo modprobe vfio vfio-pci` |
| Start Build is disabled | Hover over the button for the reason, and see [Older profiles](#older-profiles) |
| Container generation fails on a pip install | Turn on `local_build` |

For anything else, run `pcileech-sudo check --device <BDF> --fix --interactive` and see [Troubleshooting](troubleshooting.md).
