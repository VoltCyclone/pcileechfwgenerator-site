# Donor Card Guide

The donor is the PCIe card your firmware clones. Picking a good one saves more time than any build option. This page covers what makes a good donor, which cards to try, and how to spot a bad one.

## What the firmware copies

The generator reads the donor over VFIO and reproduces:

- Vendor, device, subsystem and revision IDs, and the class code
- BAR sizes and layout
- The capability chain (MSI, MSI-X, power management, PCIe and others) and the full 4 KB config space, including extended capabilities
- The MSI-X table layout
- Register behavior learned by tracing the donor's Linux driver

The donor doesn't need to do its job. It only needs to enumerate and return real config space. A NIC with no cable attached is fine.

## Rules for choosing a donor

1. **Use a discrete add-in card.** Not an onboard or chipset device, and not a graphics card.
2. **It needs at least one memory BAR.** Cards with only I/O ports, such as some serial and parallel port cards, are rejected.
3. **Prefer single-function cards.** Multi-function cards share an IOMMU group and are harder to isolate.
4. **Don't use a device the host depends on.** Collection takes the donor offline, so not your boot disk or only network card.
5. **Keep its Linux driver.** Collection traces the driver to learn register behavior. A card with no Linux driver still works, but its unlearned registers are served read-only.

## Cards to try

These are common starting points from community experience.

**Good first donors:**

| Card | Chipset | Notes |
| --- | --- | --- |
| Generic gigabit PCIe x1 NIC | Realtek RTL8111/8168 | Cheap, everywhere, single function |
| Intel I210-T1 | Intel I210 | Common on the second-hand market, clean capability list |
| USB 3.x expansion card | ASMedia ASM1142, VIA VL805 | Cheap and simple |
| SATA add-in controller | Marvell 88SE9215 / 88SE9230 | Good if you want something other than a NIC |

**Also used:** Intel 82574L NICs, Broadcom NetXtreme BCM5719/BCM5720 NICs, and PCIe sound cards such as the Creative Sound Blaster and ASUS Xonar ranges.

**Harder:** Mellanox ConnectX-3/4 (multi-function, many BARs), M.2 Wi-Fi cards (awkward to isolate), and capture cards such as Blackmagic DeckLink or AVerMedia Live Gamer (complex BAR layouts).

**Avoid:** onboard NIC, audio, USB or storage controllers; graphics cards; the NVMe drive your OS runs from; and Bluetooth or Wi-Fi combo modules.

Buying two of the same cheap NIC gives you a spare donor for later builds.

## Check a donor before building

With the card installed, find its address:

```bash
lspci -nnD
```

Then run the built-in check against it:

```bash
pcileech-sudo check --device 0000:03:00.0
```

Add `--interactive` for guided fixes, or `--fix` to let the tool try them. Before you build, confirm:

- The vendor and device IDs are not `ffff:ffff` or `0000:0000`. Either means the card isn't responding. Reseat it.
- The card is alone in its IOMMU group, or the other devices in the group are ones you can take offline. List the group with `ls /sys/bus/pci/devices/0000:03:00.0/iommu_group/devices/`.

## Symptoms of a bad donor

| Symptom | Likely cause |
| --- | --- |
| `<field> is zero (0x0000), which indicates a generic or uninitialized value` | The card returned blank config space. Reseat it, or check the riser or slot. |
| `Invalid vendor/device ID combination (0xFFFF:0xFFFF)` | The host can't see the card. Reseat it. If it persists, the card is dead. |
| `Device configuration is missing from template context` | Collection got nothing usable. The card may not have enumerated fully. |
| The TUI marks the card unsuitable with `No memory BARs detected` | The card has no memory BAR. Pick another donor. |
| The host freezes or loses a device during collection | The donor shares an IOMMU group with something the host needs, or it's an onboard device. Pick another donor. |
| `vfio-pci` won't bind | VFIO isn't loaded or IOMMU is off. Run `sudo modprobe vfio vfio-pci` and `pcileech-sudo check --device <BDF> --fix --interactive`. |

## One donor per card

Firmware built from a donor carries that donor's identity. If you flash the same firmware onto several boards, they all present as the same device. Use a separate donor for each board you build. See [Firmware Uniqueness](firmware-uniqueness.md).
