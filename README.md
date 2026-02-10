# Quintauris Assignment


## Architecture


| Aspect | EM-Altair | RT-Europa |
|--------|------------------|---------------|
| **CPU Core** | RV32IM (M-mode only) | RV32IMA (M-mode + U-mode) |
| **Bus Architecture** | AHB-Lite or AXI4-Lite | AXI4 |
| **Interrupt Handling** | Simple vectored (32 sources)  | AIA-style IRQ Controller + CLINT |
| **Memory Architecture** | 32 KB unified SRAM | 64 KB TCM + 256KB Shared SRAM |
| **Memory Protection** | ePMP for basic isolation | PMP-based protection |
| **Debug Interface** | Simplified (no trace) | Standard debug interface |
| **Clock Domains** | Single (sys) | Single (sys) |
| **FPGA Target** | Artix-7 | Xilinx VCU118 (Virtex UltraScale+) |


#### Peripheral Mapping EM-Altair

<img src="img/em_altair_diagram.png" alt="MkDocs icon" width="370">


| Peripheral | Base Address | Size | Access Type |
|------------|--------------|------|-------------|
| SRAM | 0x00100000 | 32 KiB | Instruction + Data |
| Debug | 0x1a110000 | 64 KiB | Debug only (simplified) |
| Timer | 0x80000000 | 4 KiB | Data only |
| GPIO | 0x80001000 | 4 KiB | Data only |
| UART | 0x80002000 | 4 KiB | Data only |

#### Peripheral Mapping RT-Europa


<img src="img/rt_europa_diagram.png" alt="MkDocs icon" width="370">


| Peripheral | Base Address | Size | Access Type |
|------------|--------------|------|-------------|
| TCM SRAM | 0x00100000 | 64 KiB | Tightly-coupled I+D |
| Shared SRAM | 0x40000000 | 256 KiB | AXI fabric I+D |
| System Timer | 0x80000000 | 4 KiB | Data |
| Watchdog | 0x80001000 | 4 KiB | Data |
| DMA Controller | 0x80002000 | 8 KiB | Data (2-channel min) |
| UART | 0x80003000 | 4 KiB | Data (console) |
| AIA IRQ Controller | 0x88000000 | 64 KiB | Data |
| CLINT | 0x02000000 | 64 KiB | Data |
| Debug | 0xb0000000 | 64 KiB | I+D (standard interface) |


### Interrupt Interface Comparison

### EM Altair Interrupts
```systemverilog
// Simple vectored interrupt controller (32 sources)
.irq_software_i(1'b0),           // Not used
.irq_timer_i   (timer_irq),      // Timer interrupt
.irq_external_i(ext_irq_vec),    // Vectored interrupts (32 sources)
.irq_fast_i    (15'b0),          // Not used
.irq_nm_i      (1'b0)            // No NMI

// Simple interrupt controller
simple_irq_ctrl u_irq_ctrl (
    .irq_sources_i(irq_vector[31:0]), // 32 interrupt sources
    .irq_enable_i (irq_enable[31:0]), // Interrupt enables
    .irq_priority_i(irq_priority),    // Single-level priority
    .irq_o        (ext_irq_vec)       // To CPU
)
```

**Interrupt Architecture**:
- Simple vectored interrupt controller
- 32 interrupt sources
- Single-level priority
- No advanced interrupt features

### RT Europa Interrupts
```systemverilog
// AIA-style IRQ Controller + CLINT
.irq_software_i (clint_sw_irq),     // CLINT software interrupt
.irq_timer_i    (clint_timer_irq),  // CLINT timer interrupt
.irq_external_i (aia_external_irq), // AIA external interrupts
.irq_fast_i     (15'b0),            // Not used
.irq_nm_i       (1'b0)              // No NMI

// AIA-style IRQ Controller for external interrupts
aia_irq_ctrl u_aia (
    .intr_src_i(intr_vector),        // External interrupt sources
    .irq_o     (aia_external_irq),   // To CPU
    .irq_id_o  (irq_id)              // Source ID
)

// CLINT for timer/software interrupts
rv_clint u_clint (
    .timer_irq_o(clint_timer_irq),   // Timer interrupt
    .sw_irq_o   (clint_sw_irq)       // Software interrupt
)
```

**Interrupt Sources**:
- External interrupts via AIA controller
- Timer/software interrupts via CLINT
- Support for privilege-aware interrupt handling

## Unified SoC Parameterization Design


Below a parameterized design approach that enables EM-Altair to reuse RT-Europa RTL base through configuration parameters, creating a unified, scalable SoC architecture.
ples

- **Same RTL Base**: One configurable design supporting both simple and complex configurations
- **Configuration based Enhancement**: Features can be enabled/disabled via parameters

### Top-Level Configuration Package

```systemverilog
package soc_config_pkg;

  // Configuration enumeration
  typedef enum {
    CONFIG_EM_ALTAIR,    // EM-Altair: Embedded profile
    CONFIG_RT_EUROPA     // RT-Europa: Real-time profile
  } soc_config_e;

  // Main configuration structure
  typedef struct packed {
    // Core Configuration
    bit          EnableUMode;        // U-mode support
    bit          EnableAExtension;   // Atomic extension
    
    // Bus Configuration
    bit          UseAHBLite;         // AHB-Lite bus
    bit          UseAXI4Lite;        // AXI4-Lite bus
    bit          UseAXI4Full;        // Full AXI4 bus
    
    // Memory Configuration
    int unsigned SRAMSizeKB;         // Main SRAM size
    int unsigned SharedSRAMSizeKB;   // Shared SRAM (L2)
    bit          EnableTCM;          // Tightly-coupled memory
    
    // Memory Protection
    bit          EnablePMP;          // PMP for RT-Europa
    bit          EnableEPMP;         // ePMP for EM-Altair
    
    // Interrupt Configuration
    bit          UseSimpleIRQ;       // Simple vectored controller
    bit          EnableAIA;          // AIA-style IRQ controller
    bit          EnableCLINT;        // CLINT for timer/SW interrupts
    int unsigned NumIRQSources;      // Number of interrupt sources
    
    // Peripheral Configuration
    int unsigned NumUART;
    int unsigned NumGPIO;
    bit          EnableTimer;
    bit          EnableWatchdog;
    bit          EnableDMA;
    int unsigned DMAChannels;
    
    // Debug Configuration
    bit          EnableDebug;
    bit          EnableTrace;        // Trace support
    
    // FPGA Target
    bit          TargetArtix7;
    bit          TargetVCU118;
  } soc_config_t;

  // Predefined configurations
  function automatic soc_config_t get_config(soc_config_e cfg);
    soc_config_t config;
    
    case (cfg)
      CONFIG_EM_ALTAIR: begin
        // RV32IM, M-mode only
        config.EnableUMode         = 0;
        config.EnableAExtension    = 0;
        
        // AHB-Lite or AXI4-Lite bus
        config.UseAHBLite          = 1;  // Primary option
        config.UseAXI4Lite         = 0;  // Alternative
        config.UseAXI4Full         = 0;
        
        // 32KB unified SRAM
        config.SRAMSizeKB          = 32;
        config.SharedSRAMSizeKB    = 0;
        config.EnableTCM           = 0;
        
        // ePMP for basic isolation
        config.EnablePMP           = 0;
        config.EnableEPMP          = 1;
        
        // Simple vectored interrupts
        config.UseSimpleIRQ        = 1;
        config.EnableAIA           = 0;
        config.EnableCLINT         = 0;
        config.NumIRQSources       = 32;
        
        // Basic peripherals
        config.NumUART             = 1;
        config.NumGPIO             = 1;
        config.EnableTimer         = 1;
        config.EnableWatchdog      = 0;
        config.EnableDMA           = 0;
        config.DMAChannels         = 0;
        
        // Simplified debug
        config.EnableDebug         = 1;
        config.EnableTrace         = 0;
        
        // Target Artix-7
        config.TargetArtix7        = 1;
        config.TargetVCU118        = 0;
      end
      
      CONFIG_RT_EUROPA: begin
        // RV32IMA, M-mode + U-mode
        config.EnableUMode         = 1;
        config.EnableAExtension    = 1;
        
        // Full AXI4 interconnect
        config.UseAHBLite          = 0;
        config.UseAXI4Lite         = 0;
        config.UseAXI4Full         = 1;
        
        // 64KB TCM + 256KB shared SRAM
        config.SRAMSizeKB          = 64;
        config.SharedSRAMSizeKB    = 256;
        config.EnableTCM           = 1;
        
        // PMP-based protection
        config.EnablePMP           = 1;
        config.EnableEPMP          = 0;
        
        // AIA + CLINT interrupts
        config.UseSimpleIRQ        = 0;
        config.EnableAIA           = 1;
        config.EnableCLINT         = 1;
        config.NumIRQSources       = 32;
        
        // Full peripheral set
        config.NumUART             = 1;  // Console UART
        config.NumGPIO             = 0;  
        config.EnableTimer         = 1;  // System timer
        config.EnableWatchdog      = 1;
        config.EnableDMA           = 1;
        config.DMAChannels         = 2;  // 2-channel minimum
        
        // Standard debug interface
        config.EnableDebug         = 1;
        config.EnableTrace         = 1;
        
        // Target VCU118
        config.TargetArtix7        = 0;
        config.TargetVCU118        = 1;
      end
      
      // Additional configurations...
    endcase
    
    return config;
  endfunction

endpackage
```

### Unified Top-Level Module

```
module unified_soc_system #(
  parameter soc_config_pkg::soc_config_e Config = soc_config_pkg::CONFIG_EM_ALTAIR
) (
  // Clock and reset - always present
  input  logic clk_sys_i,
  input  logic rst_sys_ni,
 
  // GPIO - configurable width
  input  logic [cfg.NumGPIO*8-1:0] gp_i,
  output logic [cfg.NumGPIO*16-1:0] gp_o,
  
  // UART - configurable instances
  input  logic [cfg.NumUART-1:0] uart_rx_i,
  output logic [cfg.NumUART-1:0] uart_tx_o,
  
  // Conditional peripherals
  // ... other I/O based on configuration
);

  // Import configuration
  localparam soc_config_pkg::soc_config_t cfg = soc_config_pkg::get_config(Config);

```

#### CPU Core
  ```
  generate
    if (cfg.EnableUMode) begin : gen_u_mode
      
      // U Mode specific signals
      logic [8:0] MMU;
      
      cpu_top_tracing #(
        .HeapBase        (32'h00100000),
      ) u_cpu (
        .clk_i           (clk_sys_i),
        .rst_ni          (rst_core_n),
        // ... other connections
      );
      
    end else begin : gen_standard_core
      
      cpu_top #(
        .DbgHwBreakNum   (cfg.DbgHwBreakNum)
      ) u_cpu (
        .clk_i           (clk_sys_i),
        .rst_ni          (rst_core_n),
        // Standard connections
      );
      
    end
  endgenerate

  ```

#### Bus Infrastructure
  ```

  generate
    if (cfg.UseAXIBus) begin : gen_axi4_bus
      // AXI4 signals
      gen_axi4_bus #(
        .NrDevices(NumDevices),
        .NrHosts(NumHosts),
        .DataWidth(32),
        .AddressWidth(32),
      ) u_bus (
        .clk_i(clk_sys_i),
        .host_addr_i(host_addr),
        .host_wdata_i(host_wdata),
        .host_rdata_o(host_rdata),
        .device_wdata_o(device_wdata),
        .device_rdata_i(device_rdata),
        .device_err_i(device_err),
        .cfg_device_addr_base
      );
      
    end else begin : gen_axi4_lite_bus
      
      // AHB-Lite or AXI4-Lite bus implementation
      generate
        if (cfg.UseAHBLite) begin : gen_ahb_lite
          ahb_lite_bus #(
            .NrDevices(NumDevices),
            .DataWidth(32),
            .AddressWidth(32)
          ) u_bus (
            // AHB-Lite connections
          );
        end else begin : gen_axi_lite
          gen_axi4_lite_bus #(
        .NrDevices(NumDevices),
        .NrHosts(NumHosts),
        .DataWidth(32),
        .AddressWidth(32),
      ) u_bus (
        .clk_i(clk_sys_i),
        .host_addr_i(host_addr),
        .host_wdata_i(host_wdata),
        .host_rdata_o(host_rdata),
        .device_wdata_o(device_wdata),
        .device_rdata_i(device_rdata),
        .device_err_i(device_err),
        .cfg_device_addr_base
      );
        end
      endgenerate
      
    end
  endgenerate

  ```

####  Memory Subsystem

  ```

  // Main SRAM (TCM for RT-Europa, unified for EM-Altair)
  configurable_sram #(
    .SizeKB(cfg.SRAMSizeKB),
    .IsTCM(cfg.EnableTCM),
    .DataWidth(BusDataWidth)
  ) u_sram (
    .clk_i(clk_sys_i),
    .rst_ni(rst_sys_ni),
    .a_addr_i(sram_a_addr),
    .a_wdata_i(sram_a_wdata),
    .a_rdata_o(sram_a_rdata)
  );
  
  // Shared SRAM - RT-Europa only
  generate
    if (cfg.SharedSRAMSizeKB > 0) begin : gen_shared_sram
      
      shared_sram #(
        .SizeKB(cfg.SharedSRAMSizeKB),
        .UseAXI4(cfg.UseAXI4Full)
      ) u_shared_sram (
        .clk_i(clk_sys_i),
        .rst_ni(rst_sys_ni),
        // AXI4 fabric connections
      );
      
    end
  endgenerate
  
  
```

####     Interrupt Controller


```
  
  generate
    if (cfg.UseSimpleIRQ) begin : gen_simple_irq
      
      // EM-Altair: Simple vectored interrupt controller
      simple_irq_ctrl #(
        .NumSources(cfg.NumIRQSources)
      ) u_simple_irq (
        .clk_i(clk_sys_i),
        .rst_ni(rst_sys_ni),
        .irq_sources_i(irq_vector[cfg.NumIRQSources-1:0]),
        .irq_enable_i(irq_enable[cfg.NumIRQSources-1:0]),
        .irq_priority_i(irq_priority),  // Single-level
        .irq_o(external_irq)
      );
      
    end else if (cfg.EnableAIA) begin : gen_aia
      
      logic [31:0] intr_vector;
      
      // RT-Europa: AIA-style IRQ Controller
      aia_irq_ctrl #(
        .NumSources(cfg.NumIRQSources)
      ) u_aia (
        .clk_i(clk_sys_i),
        .rst_ni(rst_sys_ni),
        .intr_src_i(intr_vector[cfg.NumIRQSources-1:0]),
        .irq_o(external_irq),
        .irq_id_o(irq_id)
      );
      
      // CLINT for timer/software interrupts
      if (cfg.EnableCLINT) begin : gen_clint
        rv_clint u_clint (
          .clk_i(clk_sys_i),
          .rst_ni(rst_sys_ni),
          .timer_irq_o(timer_irq),
          .sw_irq_o(sw_irq)
        );
      end
      
    end
  endgenerate
  
```
####     Peripheral Instantiation
```


  // UART instances
  generate
    for (genvar i = 0; i < cfg.NumUART; i++) begin : gen_uart
      
      uart_top #(
        .ClockFrequency(cfg.SysClkFreqHz),
        .BaudRate(115200)
      ) u_uart (
        .clk_i(clk_sys_i),
        .rst_ni(rst_sys_ni),
        .rx_i(uart_rx_i[i]),
        .tx_o(uart_tx_o[i]),
        // Bus interface
      );
      
    end
  endgenerate
    
  // Timer - always present for both
  generate
    if (cfg.EnableTimer) begin : gen_timer
      
      system_timer u_timer (
        .clk_i(clk_sys_i),
        .rst_ni(rst_sys_ni),
        .timer_irq_o(timer_irq)
        // Bus interface
      );
      
    end
  endgenerate
  
  // Watchdog - RT-Europa only
  generate
    if (cfg.EnableWatchdog) begin : gen_watchdog
      
      watchdog_timer u_watchdog (
        .clk_i(clk_sys_i),
        .rst_ni(rst_sys_ni),
        .wdog_irq_o(wdog_irq)
        // Bus interface
      );
      
    end
  endgenerate
  
  // DMA Controller - RT-Europa only
  generate
    if (cfg.EnableDMA) begin : gen_dma
      
      dma_controller #(
        .NumChannels(cfg.DMAChannels)
      ) u_dma (
        .clk_i(clk_sys_i),
        .rst_ni(rst_sys_ni),
        .dma_irq_o(dma_irq)
        // Bus interface
      );
      
    end
  endgenerate
  
  
```

## Memory Map Configuration

```systemverilog
package memory_map_pkg;
  
  // Configurable memory map generator
  function automatic void generate_memory_map(
    input soc_config_pkg::soc_config_t cfg,
    output logic [31:0] base_addrs [],
    output logic [31:0] addr_masks []
  );
    
    int unsigned idx = 0;
    logic [31:0] current_periph_base = 32'h80000000;
    
    // Fixed memory regions
    base_addrs[idx] = 32'h00100000; // Main SRAM (TCM for RT-Europa)
    addr_masks[idx] = ~((cfg.SRAMSizeKB * 1024) - 1);
    idx++;
    
    if (cfg.SharedSRAMSizeKB > 0) begin
      base_addrs[idx] = 32'h40000000; // Shared SRAM (RT-Europa only)
      addr_masks[idx] = ~((cfg.SharedSRAMSizeKB * 1024) - 1);
      idx++;
    end
    
    
    // Dynamic peripheral allocation
    for (int i = 0; i < cfg.NumGPIO; i++) begin
      base_addrs[idx] = current_periph_base;
      addr_masks[idx] = ~(4096 - 1);
      current_periph_base += 32'h1000;
      idx++;
    end
    
    // Continue for other peripherals...
    
  endfunction
  
endpackage
```

## Usage

### Instantiation Examples

#### EM-Altair (Embedded Profile)
```systemverilog
unified_soc_system #(
  .Config(soc_config_pkg::CONFIG_EM_ALTAIR)
) u_em_altair (
  .clk_sys_i(clk_50mhz),
  .rst_sys_ni(rst_n),
  // ... connections
);
```

#### RT-Europa (Real-Time Profile)
```systemverilog
unified_soc_system #(
  .Config(soc_config_pkg::CONFIG_RT_EUROPA)
) u_rt_europa (
  .clk_sys_i(clk_50mhz),  // Minimum 50MHz
  .rst_sys_ni(rst_n),
  // ... connections
);
```


# FPGA Generation Flow 

Below details are provided for FPGA synthesis and timing closure methodologies for both the  EM-Altair and RT-Europa  RISC-V SoCs across multiple FPGA platforms.

##  Build Infrastructure 

- **Build System**: FuseSoC/Edalize
- **Core File**: `quintauris_demo_system.core`
- **Tool Support**: Vivado (Xilinx), Verilator (simulation)

### FPGA Targets

| SoC | Board | FPGA | Target Frequency | Constraint Files |
|-----|-------|------|-----------------|------------------|
| EM-Altair | Artix-7 | XC7A35T/50T | 50MHz | pins_artix7.xdc, timing_em_altair.xdc |
| RT-Europa | VCU118 | Virtex UltraScale+ | 50MHz minimum | pins_vcu118.xdc, timing_rt_europa.xdc |



#### Basic Pin Constraints
```tcl
# Clock constraint - 100MHz system clock
set_property -dict { PACKAGE_PIN E3 IOSTANDARD LVCMOS33 } [get_ports { IO_CLK }]
create_clock -add -name sys_clk_pin -period 10.00 -waveform {0 5} [get_ports { IO_CLK }]

# I/O constraints with IOSTANDARD
set_property -dict { PACKAGE_PIN D10 IOSTANDARD LVCMOS33 } [get_ports { UART_TX }]
set_property -dict { PACKAGE_PIN A9 IOSTANDARD LVCMOS33 } [get_ports { UART_RX }]

# Pull-up resistors for JTAG
set_property PULLUP true [get_ports { JTAG_TMS }]
set_property PULLUP true [get_ports { JTAG_TCK }]
```

#### Timing Constraints
```tcl
# Generated clocks for PLL outputs
create_generated_clock -name clk_hr    [get_pins u_clkgen/pll/CLKOUT*]

# Clock domain crossing constraints
set_false_path -from [get_clocks clk_usb] -to [get_clocks clk_sys]
```


### Build System Integration

**Makefile**:
```makefile
# Build targets for different configurations

## EM-Altair target (Artix-7)
em-altair:
	fusesoc run --target=synth \
	  --flag=CONFIG_SELECT=CONFIG_EM_ALTAIR \
	  unified_soc --target=artix7

## RT-Europa target (VCU118)
rt-europa:
	fusesoc run --target=synth \
	  --flag=CONFIG_SELECT=CONFIG_RT_EUROPA \
	  unified_soc --target=vcu118


# Direct Vivado usage
vivado -mode batch -source build.tcl

```



#### FuseSoC Core File

```yaml
CAPI=2:
name: "unified:soc_system"
description: "Unified configurable RISC-V SoC"

parameters:
  CONFIG_SELECT:
    datatype: str
    default: CONFIG_EM_ALTAIR
    paramtype: vlogdefine
    description: "Configuration selection: CONFIG_EM_ALTAIR or CONFIG_RT_EUROPA"

filesets:
  files_rtl_common:
    files:
      - rtl/unified_soc_system.sv
      - rtl/soc_config_pkg.sv
      - rtl/memory_map_pkg.sv
    file_type: systemVerilogSource

targets:
  default: &default_target
    filesets:
      - files_rtl_common
      - "tool_vivado ? (files_constraints)"
    toplevel: unified_soc_system
    parameters:
      - CONFIG_SELECT

  synth_artix7:
    <<: *default_target
    default_tool: vivado
    tools:
      vivado:
        part: xc7a35t-csg324-1  # Artix-7 for EM-Altair

  synth_vcu118:
    <<: *default_target
    default_tool: vivado
    tools:
      vivado:
        part: xcvu9p-flga2104-2L-e  # VCU118 for RT-Europa
```

## Software Bring-Up

Below details are provided for software bring-up on both the  EM-Altair and RT-Europa  RISC-V SoCs, covering boot sequences, register access patterns, and interrupt handling mechanisms.


- Boot from 0x00100080
- Initialize stack pointer
- Clear BSS
- Setup UART for console
- Install timer interrupt
- Enable global interrupts
- Main application loop



### Boot Sequence Architecture

#### Common Boot Flow

Both systems follow a similar RISC-V boot sequence:

```
Power-On Reset → Vector Table → Reset Handler → C Runtime Init → main()
```

#### Common Memory Layout 
```ld
MEMORY {
    ram   : ORIGIN = 0x00100000, LENGTH = 0x1E000  /* 120 KiB */
    stack : ORIGIN = 0x0011E000, LENGTH = 0x02000  /*   8 KiB */
}
```

### Boot Code Implementation

####  Reset Vector 

Both systems use identical vector table setup at boot address `0x00100000 + 0x80`:

```assembly
.section .vectors, "ax"
.option norvc;

// Exception/Interrupt handlers (0x00 - 0x7C)
.org 0x00
.rept 32
jal x0, default_exc_handler
.endr

// Reset vector (0x80)
.org 0x80
jal x0, reset_handler
```

### 2.2 Reset Handler (crt0.S)

The reset handler performs critical initialization:

```assembly
reset_handler:
    /*  Clear all registers */
    mv  x1, x0
    mv  x2, x1
    # ... continue for x3-x31

    /*  Initialize stack pointer */
    la  x2, _stack_start

_start:
    .global _start

    /* Clear BSS section */
    la x26, _bss_start
    la x27, _bss_end
    bge x26, x27, zero_loop_end


    /*  Call main() */
main_entry:
    addi x10, x0, 0  # argc = 0
    addi x11, x0, 0  # argv = 0
    jal x1, main

    /* Halt or sleep after main returns */
sleep_loop:
    wfi
    j sleep_loop
```


### Interrupt Handling

#### Direct Interrupt Model for EM-Altair

**Vector Installation**:
```c
// Install exception handler by patching vector table
int install_exception_handler(uint32_t vector_num, void (*handler_fn)(void)) {
    if (vector_num >= 32) return 1;
    
    // Calculate jump instruction to handler
    uint32_t* vector_addr = (uint32_t*)(0x00100000 + vector_num * 4);
    uint32_t handler_addr = (uint32_t)handler_fn;
    
    // Create JAL x0, handler instruction
    int32_t offset = handler_addr - (uint32_t)vector_addr;
    if (abs(offset) > 0x100000) return 2;  // Out of range
    
    uint32_t jal_insn = 0x0000006f | ((offset & 0x1FFFFE) << 11);
    *vector_addr = jal_insn;
    
    return 0;
}
```

**Interrupt Enable/Disable**:
```c
// Enable specific interrupts via MIE register
void enable_interrupts(uint32_t enable_mask) {
    uint32_t mie;
    asm volatile("csrr %0, mie" : "=r"(mie));
    mie |= enable_mask;
    asm volatile("csrw mie, %0" : : "r"(mie));
}

// Global interrupt enable (MIE bit in MSTATUS)
void set_global_interrupt_enable(uint32_t enable) {
    if (enable) {
        asm volatile("csrsi mstatus, 0x8");  // Set MIE bit
    } else {
        asm volatile("csrci mstatus, 0x8");  // Clear MIE bit
    }
}
```


### PLIC-Based Interrupt Model for RT-Europa


**PLIC Initialization**:
```c
// PLIC register offsets
#define PLIC_PRIO_BASE    (PLIC_BASE + 0x0000)  // Priority registers
#define PLIC_PENDING_BASE (PLIC_BASE + 0x1000)  // Pending bits
#define PLIC_ENABLE_BASE  (PLIC_BASE + 0x2000)  // Enable bits
#define PLIC_THRESH_BASE  (PLIC_BASE + 0x200000) // Threshold
#define PLIC_CLAIM_BASE   (PLIC_BASE + 0x200004) // Claim/Complete

void plic_init(void) {
    // Set interrupt priorities (0-3)
    volatile uint32_t* prio = (uint32_t*)PLIC_PRIO_BASE;
    prio[UART0_IRQ_ID] = 2;  // UART0 priority 2
    prio[TIMER_IRQ_ID] = 3;  // Timer highest priority
    
    // Enable interrupts for hart 0
    volatile uint32_t* enable = (uint32_t*)PLIC_ENABLE_BASE;
    enable[0] |= (1 << UART0_IRQ_ID) | (1 << TIMER_IRQ_ID);
    
    // Set threshold to 0 (allow all priorities)
    volatile uint32_t* threshold = (uint32_t*)PLIC_THRESH_BASE;
    *threshold = 0;
}
```

**PLIC Interrupt Handler**:
```c
void __trap_vector(void) {
    uint32_t mcause = READ_CSR("mcause");
    
    // Check if it's an interrupt (MSB set)
    if (mcause & 0x80000000) {
        switch (mcause & 0x1f) {
            case 3:  // Machine software interrupt
                irq_software_handler();
                break;
            case 7:  // Machine timer interrupt
                irq_timer_handler();
                break;
            case 11: // Machine external interrupt (PLIC)
                handle_plic_interrupt();
                break;
        }
    } else {
        // Handle exceptions
        exception_handler();
    }
}

void handle_plic_interrupt(void) {
    volatile uint32_t* claim = (uint32_t*)PLIC_CLAIM_BASE;
    
    // Claim interrupt (also gets source ID)
    uint32_t irq_id = *claim;
    
    // Dispatch based on source
    switch (irq_id) {
        case UART0_IRQ_ID:
            uart0_handler();
            break;
        case TIMER_IRQ_ID:
            timer_handler();
            break;
        // ... other handlers
    }
    
    // Complete interrupt (write ID back)
    *claim = irq_id;
}
```

### Peripheral Initialization

#### UART Initialization

**Common UART Setup**:
```c
void uart_init(uint32_t baud_rate) {
    volatile uint32_t* uart_ctrl = (uint32_t*)(UART0_BASE + 0x00);
    volatile uint32_t* uart_div = (uint32_t*)(UART0_BASE + 0x08);
    
    // Calculate divisor: div = clk_freq / (baud * 16)
    uint32_t divisor = SYSCLK_FREQ / (baud_rate * 16);
    *uart_div = divisor;
    
    // Enable TX and RX
    *uart_ctrl = 0x03;
}
```

### 5.2 Timer Initialization

**Common Timer Setup**:
```c
void timer_init(uint32_t period_us) {
    volatile uint32_t* timer_reload = (uint32_t*)(TIMER_BASE + 0x04);
    volatile uint32_t* timer_ctrl = (uint32_t*)(TIMER_BASE + 0x00);
    
    // Calculate reload value
    uint32_t reload = (SYSCLK_FREQ / 1000000) * period_us;
    *timer_reload = reload;
    
    // Enable timer with interrupt
    *timer_ctrl = TIMER_EN | TIMER_INT_EN;
}
```

### Boot Flow Differences

#### EM-Altair Boot

```c
int main(void) {
    //  Basic peripheral init
    uart_init(115200);
    timer_init(1000);  // 1ms timer
    
    // Enable interrupts
    enable_interrupts(1);
    
    // Main application
    while (1) {
        // Application code
    }
}
```

### RT-Europa Boot

```c
int main(void) {
    
    //  Initialize PLIC
    plic_init();
    
    // Initialize multiple peripherals
    uart_init(115200);
    timer_init(1000);  // 1ms timer
    watchdog_init();
    gpio_init();
    
    // 4. Setup temporal safety (if CHERI)
    if (cheri_enabled) {
        init_revocation_tags();
        setup_capability_bounds();
    }
    
    //  Enable interrupts via PLIC
    set_global_interrupt_enable(1);
    
    while (1) {
        // Application code
    }
}
```

