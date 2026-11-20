# Troubleshooting Guide

This guide covers common issues and their solutions when using PCILeech Firmware Generator.

## Table of Contents

- [VFIO Setup Issues](#vfio-setup-issues)
- [Installation Issues](#installation-issues)
- [BAR Detection Issues](#bar-detection-issues)
- [VFIO Binding Problems](#vfio-binding-problems)
- [Build Failures](#build-failures)
- [Device-Specific Issues](#device-specific-issues)
- [SystemVerilog Generation Errors](#systemverilog-generation-errors)
- [Getting Help](#getting-help)

## VFIO Setup Issues

> **Warning:** Avoid using on-board devices (audio, graphics cards) for donor info. The VFIO process can lock the bus during extraction and cause system reboots.

The most common issues involve VFIO (Virtual Function I/O) configuration. Use the built-in diagnostic tool:

```bash
# Check VFIO setup and device compatibility
pcileech-sudo check

# Check a specific device
pcileech-sudo check --device 0000:03:00.0

# Interactive mode with guided fixes
pcileech-sudo check --interactive

# Attempt automatic fixes
pcileech-sudo check --fix
```

!!! note "Development Mode"
    If running from the repository (not installed), use `sudo python3 pcileech.py` instead of `pcileech-sudo`.

### Common VFIO Problems

**1. IOMMU not enabled in BIOS/UEFI**
```bash
# Enable VT-d (Intel) or AMD-Vi (AMD) in BIOS settings
# Then add to /etc/default/grub GRUB_CMDLINE_LINUX:
# For Intel: intel_iommu=on
# For AMD: amd_iommu=on
sudo update-grub && sudo reboot
```

**2. VFIO modules not loaded**
```bash
sudo modprobe vfio vfio_pci vfio_iommu_type1
```

**3. Device not in IOMMU group**
```bash
# Check IOMMU groups
find /sys/kernel/iommu_groups/ -name '*' -type l | grep YOUR_DEVICE_BDF
```

**4. Permission issues**
```bash
# Add user to required groups
sudo usermod -a -G vfio $USER
sudo usermod -a -G dialout $USER  # For USB-JTAG access
```

**5. ACS (Access Control Services) errors**
```bash
# Devices sharing IOMMU groups - common on Ubuntu
# See diagnostic tool output for solutions
```

## Installation Issues

```bash
# If pip installation fails
pip install --upgrade pip setuptools wheel
pip install pcileechfwgenerator[tui]

# For TUI dependencies
pip install textual rich psutil watchdog

# Container issues
podman --version
podman info | grep rootless
```

## BAR Detection Issues

**Problem**: BARs not detected or incorrectly sized

**Solutions**:
1. Ensure device is properly bound to VFIO
2. Check that the device is not in use by another driver
3. Verify IOMMU group isolation
4. Re-run collection into a fresh `--datastore`

```bash
# Manual BAR specification
# Re-collect into a fresh datastore after fixing binding
pcileech-sudo build --bdf 0000:03:00.0 --board pcileech_35t325_x1 \
  --host-collect-only --datastore ./fresh_datastore
```

## VFIO Binding Problems

**Problem**: Cannot bind device to VFIO driver

**Solutions**:

1. **Check if device is in use**:
```bash
lspci -k -s 0000:03:00.0
# Should show vfio-pci as driver
```

2. **Unbind from current driver**:
```bash
echo "0000:03:00.0" | sudo tee /sys/bus/pci/devices/0000:03:00.0/driver/unbind
```

3. **Bind to VFIO**:
```bash
echo "1234 5678" | sudo tee /sys/bus/pci/drivers/vfio-pci/new_id
```

## Build Failures

**Problem**: SystemVerilog generation fails

**Common causes and solutions**:

1. **Template errors**: Check log output for specific template issues
2. **Missing device data**: Ensure VFIO extraction completed successfully
3. **BAR configuration conflicts**: Verify BAR sizes and types
4. **MSI-X table issues**: Check MSI-X capability detection

```bash
# Enable verbose logging
pcileech-sudo --verbose build --bdf 0000:03:00.0 --board pcileech_35t325_x1
```

## Device-Specific Issues

### Boards not found

A pip install bundles the board files. A source checkout needs `git clone --recurse-submodules`, or `git submodule update --init --recursive` afterwards.

### Network Cards

- **Intel NICs**: May require special VFIO handling
- **Realtek cards**: Often work well as donors
- **Broadcom devices**: Check for firmware dependencies

### USB Controllers

- **XHCI controllers**: Complex capability structures
- **Legacy USB**: May have simpler BAR layouts
- **USB 3.0 hubs**: Good donor candidates

### Audio Cards

- **Sound Blaster**: Usually good donors
- **USB audio**: May have complex descriptors
- **Onboard audio**: Avoid - can cause system issues

## SystemVerilog Generation Errors

**Problem**: Generated SystemVerilog has syntax errors

**Solutions**:

1. **Check template integrity**:
```bash
# Verify the installed package is intact
pip show pcileechfwgenerator
```

2. **Validate device data**:
```bash
# Inspect the collected data
cat pcileech_datastore/device_context.json
```

3. **Manual template fixes**:
```bash
# Templates live in src/templates/sv/ in a source checkout.
# Report generator bugs instead of editing installed templates.
```

## Stage 3 Gate Failures

If Vivado stops with a timing, clock coverage, DRC or CDC error, or Stage 3 says Stage 2 inputs are missing or changed, see [Build Gates](build-gates.md).

## Getting Help

If you're still experiencing issues:

1. **Check the documentation**: Browse all available guides
2. **Use diagnostic tools**: Run built-in checks and diagnostics
3. **Enable verbose logging**: Use the global `--verbose` flag
4. **Search existing issues**: Check GitHub issues for similar problems
5. **Create a detailed issue**: Include logs, system info, and device details

### Creating Effective Bug Reports

Include the following information:

- Operating system and kernel version
- Device PCI ID and BDF
- Complete error logs with `--verbose` enabled
- Output of diagnostic checks
- Steps to reproduce the issue

### Community Support

- **GitHub Issues**: For bug reports and feature requests
- **GitHub Discussions**: For questions and community help
- **Discord**: Real-time community support

Remember: This tool requires real hardware and proper VFIO setup. Most issues are related to VFIO configuration rather than the tool itself.
