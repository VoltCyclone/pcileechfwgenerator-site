# Container Builds

The generate stage (Stage 2) can run in a container instead of on the host. Collection and Vivado always run on the host. See [How a Build Works](host-container-pipeline.md) for the full pipeline.

## When to use it

Use the container when you want generation isolated from your host Python and pinned to the board files your checkout expects. Use local generation when you installed with pip, have no network access, or want a faster build. Both produce the same files.

## Requirements

- **Podman.** Docker also works; the tool uses Podman if both are installed.
- **A source checkout.** The image is built from the repository's `Containerfile`, which a pip install doesn't include. Clone with submodules:

    ```bash
    git clone --recurse-submodules https://github.com/VoltCyclone/PCILeechFWGenerator.git
    ```

    Run the build from inside the checkout, or set `PCILEECH_SOURCE_DIR` to its path. `sudo` drops environment variables unless you preserve them.

- **git**, to read which `voltcyclone-fpga` commit the checkout pins. A ZIP download of the repository doesn't work.
- **Network access.** The image is rebuilt from scratch for every container build and fetches the pinned board files from GitHub.

If any of these is missing, `--container-mode auto` falls back to local generation. `--container-mode container` stops with an error instead.

## Choose local or container

```bash
# Ask at a terminal, or fall back to local if no container is usable (default)
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_35t325_x1

# Always use the container
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_35t325_x1 --container-mode container

# Always generate on the host
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_35t325_x1 --container-mode local
```

`--local` is the same as `--container-mode local`.

In `auto` mode with both options available, the tool asks `Select mode [C/L]` at a terminal; pressing Enter picks the container. In scripts, set `CI`, `NO_INTERACTIVE` or `PCILEECH_AUTO_CONTAINER` to skip the prompt and use the container.

Builds from an offline capture generate locally unless you pass `--container-mode container`. In the TUI, the `local_build` setting chooses; see the [TUI Guide](tui-readme.md).

## What the container can see

The container gets no device access and no VFIO. It sees only:

| Host path | In the container | Access |
| --- | --- | --- |
| The datastore (`--datastore`) | `/datastore` | Read-write. Read-only for offline captures. |
| The output directory (`--output`, default `<datastore>/output`) | `/artifacts` | Read-write |
| A donor template (`--donor-template`), if given | `/donor/template.json` | Read-only |
| `/etc/machine-id`, for offline captures only | `/etc/machine-id` | Read-only |

With Podman, the container runs as your user ID, so generated files are owned by you on the host. With Docker, it runs as the invoking user and group.

The image is tagged `pcileech-fwgen`. A container run is stopped after one hour.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `The wheel does not bundle the container build context` | You installed with pip. Use `--container-mode local`, or clone a source checkout as shown above. |
| `PCILEECH_SOURCE_DIR is set but does not point to a valid source checkout` | Point it at the top of a full clone, or unset it. |
| `Container mode requested but no podman/docker available` | Install Podman, or use `--container-mode local`. |
| Image build fails fetching `voltcyclone-fpga` | Check network access to GitHub, or use `--container-mode local`. |
| Auto mode always runs locally | No usable checkout or runtime was found. Run from inside a clone made with `--recurse-submodules`. |

For other problems, see [Troubleshooting](troubleshooting.md).
