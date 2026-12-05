# Config Space

The firmware answers PCIe configuration reads from a 4 KB shadow of the donor's
own configuration space. This page covers what is cloned, which extended
capabilities are left out, what the host can write back, and the limits.

## What is cloned

Stage 1 reads the donor's configuration space over VFIO. Stage 2 builds a 4 KB
image that the firmware serves from block RAM:

- **Standard header (0x00 to 0xFF).** Vendor ID, device ID, subsystem IDs,
  revision, class code, the capability chain, and the BAR layout come from the
  donor. The donor's identity is also written into the Xilinx PCIe IP, so the
  values the host sees during enumeration match the shadow rather than the IP's
  Xilinx defaults.
- **Extended space (0x100 to 0xFFF).** The donor's PCIe extended capabilities
  (for example AER, LTR, L1 PM Substates, ACS, ARI) are cloned when the capture
  holds the full 4 KB.

A few header fields are set rather than copied, because they are functional
rather than identity:

- The Command register enables Memory Space and Bus Master, since the firmware
  drives DMA.
- The Status register keeps the donor's static bits but forces the
  capabilities-list bit on and clears the latched (write-1-to-clear) bits so
  they read zero at reset.

## Extended capabilities are relocated

The FPGA core owns a hard Device Serial Number capability at offset 0x100, so
the donor's extended chain cannot sit there verbatim. The build rewrites the
chain:

- The Device Serial Number header stays at 0x100.
- The donor's own Device Serial Number capability is dropped, because the core
  provides one.
- The remaining donor capabilities are relaid contiguously from 0x10C, each
  DWORD aligned, with every next pointer rewritten.
- A capability that no longer fits inside 4 KB is dropped whole, not truncated.
- The Next Function Number in an ARI capability is cleared, because the clone
  is a single function.

## Capabilities that are left out

The generated core cannot honor these, so the clone omits them instead of
advertising behavior the FPGA does not implement:

| Extended cap ID | Capability |
|---|---|
| 0x0008, 0x0009 | Multi-Function Virtual Channel |
| 0x000F | Address Translation Services (ATS) |
| 0x0010 | SR-IOV |
| 0x0013 | Page Request Interface (PRI) |
| 0x0015 | Resizable BAR |
| 0x001B | Process Address Space ID (PASID) |
| 0x001D | Downstream Port Containment (DPC) |

## What the host can write

The shadow starts read-only. The build grants writes only where the hardware
can back them, through a writemask:

- Standard header: the writable Command bits, Cache Line Size, and Interrupt
  Line. BAR and Expansion ROM writable bits are derived from the served BAR
  layout so the host can size the apertures.
- Power Management: Power State and PME Enable. PME Status stays read-only.
- MSI and MSI-X control, as the capability reports them.
- PCIe Device Control and Device Control 2, with the Device Control 2 bits
  (completion timeout, timeout disable, LTR) granted only when Device
  Capabilities 2 advertises them.

Everything else, including all of extended config space, is read-only. The
shadow RAM does not implement write-1-to-clear semantics, so extended
registers do not respond to host writes.

## Builds refuse rather than guess

There is no synthetic-donor mode. If the capture is missing a required
identity field (vendor ID, device ID, revision, or class code), or a field is
zero, the build stops with a configuration error rather than emitting firmware
with placeholder or Xilinx-default IDs. Collect the donor again and confirm its
IDs were captured before rebuilding. See
[Firmware Uniqueness](firmware-uniqueness.md).

## Limits

- The clone is a single function (function 0).
- Cloned registers are static. Only the bits the writemask marks writable
  respond to host writes.
- If a capture has no extended space, offset 0x100 holds a zero header, which
  is a valid "no extended capabilities" terminator. Enumeration still works,
  but the clone then looks different from the donor and drivers disable AER,
  LTR, and ASPM L1 substates.
- MSI-X is served from the donor's BAR, not from config space. See
  [MSI-X and Requester Support](msix-and-requester.md).
