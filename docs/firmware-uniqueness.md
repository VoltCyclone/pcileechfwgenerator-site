# Firmware Uniqueness

Every build is tied to the donor you collected. The firmware is only as faithful
as that donor's own data, and the capture that produced it holds that donor's
real PCIe identity. This page explains what makes a build specific and how to
keep your firmware and captures private.

## What makes a build specific to its donor

The generator does not ship a generic or synthetic device. A build carries the
real data collected from your donor:

- The donor's vendor ID, device ID, subsystem IDs, revision, and class code.
- The donor's capability chain and extended capabilities, cloned into the 4 KB
  config space shadow. See [Config Space](config-space-shadow.md).
- The donor's BAR sizes and types.
- The donor's MSI-X table layout, served from its own BAR. See
  [MSI-X and Requester Support](msix-and-requester.md).
- Learned BAR register behavior, where `mmiotrace` could capture it. See
  [BAR Register Emulation](device-specific-bar-implementation.md).

Because all of this comes from one real donor, firmware built from one capture
is not interchangeable with firmware built from another.

## Builds refuse rather than guess

If a capture is missing a required identity field, or a field is zero, the build
stops with an error instead of filling in a placeholder. There is no
synthetic-donor mode, and placeholder IDs are an explicit anti-pattern. A build
that cannot find usable donor identity fails loudly so it never emits firmware
carrying Xilinx default IDs. Collect the donor again and confirm its IDs were
captured before rebuilding.

## Keep your firmware and captures private

A capture is a record of a real device you own. Treat it as sensitive:

- A capture directory holds the donor's real PCIe identity. Do not share it. The
  collector writes a `CAPTURE_WARNING.txt` into each capture directory as a
  reminder.
- A capture is tied to the machine that collected it, so it cannot be used for
  an offline build on another machine. See [Offline Captures](offline-captures.md).
- Keep generated bitstreams private too. A bitstream is specific to your donor
  and reveals its identity.

!!! warning "Use only with hardware and systems you own or are authorized to test"
    This firmware is for a donor you own, used against systems you own or have
    explicit permission to test. See the legal notice in the project README.
