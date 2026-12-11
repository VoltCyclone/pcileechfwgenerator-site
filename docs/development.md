# Development

This page is for people who want to change the code. You can edit and run the tests on any OS with Python 3.11 or newer. Collecting from a donor and running the full pipeline needs Linux with VFIO.

## Set up a checkout

Clone with submodules. The board files live in the `lib/voltcyclone-fpga` submodule, and builds fail without them.

```bash
git clone --recurse-submodules https://github.com/VoltCyclone/PCILeechFWGenerator.git
cd PCILeechFWGenerator
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

If you already cloned without submodules, run `git submodule update --init --recursive`.

## Run the tests

```bash
make test
```

This runs the full suite with coverage. Run `make help` to see the other targets.

## Changing board RTL

Timing margin depends on placement. If you change the RTL for the CaptainDMA 100T or 75T, rerun the build with several implementation directives and check the margin on each internal clock. Board changes land in `VoltCyclone/voltcyclone-fpga` first.

## Everything else

Code style, commit messages, pull requests and where board changes belong are covered in [CONTRIBUTING.md](https://github.com/VoltCyclone/PCILeechFWGenerator/blob/main/CONTRIBUTING.md).
