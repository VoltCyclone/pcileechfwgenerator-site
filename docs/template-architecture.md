
# PCIe Capabilities and Template Architecture

This document describes the PCIe capabilities handled by the PCILeech Firmware Generator and provides detailed information about how the SystemVerilog templates are created, filled, and integrated into the final firmware.

## Overview

The PCILeech Firmware Generator creates authentic PCIe device firmware by analyzing real donor hardware and generating comprehensive SystemVerilog implementations. The system handles multiple PCIe capabilities and features through a sophisticated template-based architecture.

The generation process involves three main phases:

1. **Device Analysis**: Extract configuration space, capabilities, and behavior from donor devices
2. **Context Building**: Assemble comprehensive template context from all data sources
3. **Template Rendering**: Generate SystemVerilog modules using Jinja2 templates

## Supported PCIe Capabilities

### 1. Configuration Space Shadow (4KB BRAM)

The configuration space shadow is the foundation of PCIe device emulation, providing complete 4KB configuration space emulation in FPGA block RAM.

**Key Features:**

- **Full 4KB Configuration Space**: Complete emulation of standard and extended configuration space
- **Dual-Port Access**: Simultaneous read/write operations for performance
- **Overlay RAM**: Dedicated storage for writable fields (Command/Status registers)
- **Automatic Initialization**: Populated from the real donor device data
- **Hardware Integration**: Seamless integration with PCIe core configuration interface

**Implementation Details:**

- Main configuration space stored in BRAM (`config_space_ram[0:1023]`)
- Overlay RAM for writable fields (`overlay_ram[0:OVERLAY_ENTRIES-1]`)
- State machine handles PCIe configuration TLP processing
- Automatic overlay mapping detects writable registers from PCIe specifications

```systemverilog
// Configuration Space Shadow parameters
parameter CONFIG_SPACE_SIZE = 4096;
parameter OVERLAY_ENTRIES = 64;
parameter DUAL_PORT = 1;
```

### 2. MSI-X (Message Signaled Interrupts Extended)

MSI-X provides scalable interrupt handling with up to 2048 interrupt vectors, essential for modern PCIe devices.

**MSI-X Table Structure:**

- **Message Address Lower (32-bit)**: Target memory address for interrupt message
- **Message Address Upper (32-bit)**: Upper 32 bits for 64-bit addressing
- **Message Data (32-bit)**: Interrupt payload data
- **Vector Control (32-bit)**: Mask bit and reserved fields

**Features Implemented:**

- **Parameterized Table Size**: 1-2048 vectors based on donor device
- **BRAM-based Table Storage**: Efficient memory usage with block RAM attributes
- **Pending Bit Array (PBA)**: Tracks pending interrupts for masked vectors
- **Interrupt Delivery Logic**: Validates vectors and delivers interrupts
- **Byte-Enable Support**: Granular write access to table entries

**Template Integration:**

```systemverilog
// MSI-X Table parameters derived from donor device
parameter NUM_MSIX = {{ NUM_MSIX }};
parameter MSIX_TABLE_BIR = {{ MSIX_TABLE_BIR }};
parameter MSIX_TABLE_OFFSET = {{ MSIX_TABLE_OFFSET }};
parameter MSIX_PBA_BIR = {{ MSIX_PBA_BIR }};
parameter MSIX_PBA_OFFSET = {{ MSIX_PBA_OFFSET }};
```

### 3. Power Management Capability

Power management enables PCIe devices to transition between different power states (D0, D1, D2, D3hot, D3cold).

**Power States Supported:**

- **D0**: Fully operational state
- **D3hot**: Low power state with auxiliary power
- **D3cold**: No power state (requires external power cycling)

**Implementation Features:**

- **PMCSR Register**: Power Management Control and Status Register
- **PME Support**: Power Management Event signaling
- **State Transitions**: Automatic timeout-based transitions
- **Minimal Resource Usage**: <40 LUT, <50 FF implementation

### 4. PCIe Express Capability

The PCIe Express capability provides device-specific PCIe functionality and advanced features.

**Key Registers:**

- **PCIe Capabilities Register**: Device type and supported features
- **Device Control/Status**: Device-specific control and status bits
- **Link Control/Status**: Link training and status information
- **Device Capabilities 2**: Advanced device capabilities

**Template Variables:**

- Device-specific capability values extracted from donor device
- Link width and speed configuration
- ASPM (Active State Power Management) settings
- Error reporting capabilities

### 5. Base Address Registers (BARs)

BAR implementation provides memory-mapped I/O regions for device communication.

**BAR Types Supported:**

- **Memory BARs**: 32-bit and 64-bit memory regions
- **I/O BARs**: I/O port regions (legacy support)
- **Prefetchable Memory**: Optimized for bulk data transfer

**Features:**

- **Parameterized Sizes**: 4KB to 4GB regions
- **Address Decoding**: Automatic address range validation
- **Regional Memory Access**: Subdivided into functional regions
- **Burst Support**: Optimized for high-throughput operations

## Template Architecture

The PCILeech template system uses a sophisticated multi-phase approach to generate authentic PCIe device firmware.

### 1. Data Collection Phase

#### Device Binding and Analysis

The generation process begins with comprehensive device analysis:

1. **VFIO Driver Binding**: Bind target device to VFIO driver for direct access
2. **Configuration Space Reading**: Extract complete 4KB configuration space
3. **Capability Walking**: Parse and identify all PCIe capabilities
4. **BAR Size Detection**: Determine BAR sizes through write-back testing
5. **MSI-X Table Analysis**: Extract interrupt table configuration if present

#### Testing and Validation

### Template Validation

1. **Syntax Checking**: Validate generated SystemVerilog syntax
2. **Simulation Testing**: Verify functionality with test patterns
3. **Timing Analysis**: Ensure timing constraints are met
4. **Resource Utilization**: Verify efficient FPGA resource usage

### Capability Testing

1. **Configuration Space Access**: Test all configuration registers
2. **MSI-X Functionality**: Verify interrupt table operation
3. **Power Management**: Test D-state transitions
4. **BAR Access**: Validate memory region access patterns


---

For more detailed information about specific capabilities, see the individual documentation pages for [Configuration Space Shadow](config-space-shadow.md), [MSI-X and Requester Support](msix-and-requester.md), and [Device Cloning Process](device-cloning.md).
