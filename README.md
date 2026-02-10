# Quintauris Assignment


## Architecture


| Aspect | EM-Altair | RT-Europa |
|--------|------------------|---------------|
| **Bus Architecture** | AXI4-Lite | AXI4 |
| **Interrupt Handling** | Direct-mapped  | PLIC (32 sources) + CLINT |
| **Memory Architecture** | 32 Kb unified SRAM | 64 Kb SRAM + 256Kb Shared SRAM |
| **Clock Domains** | Single (sys) | Single (sys) |


#### Peripheral Mapping EM-Altair

| Peripheral | Base Address | Size | Access Type |
|------------|--------------|------|-------------|
| SRAM | 0x00100000 | 32 KiB | Instruction + Data |
| Debug | 0x1a110000 | 64 KiB | Debug only |
| GPIO | 0x80000000 | 4 KiB | Data only |
| UART | 0x80001000 | 4 KiB | Data only |
| Timer | 0x80002000 | 4 KiB | Data only |
| PWM | 0x80003000 | 4 KiB | Data only |
| SPI | 0x80004000 | 1 KiB | Data only |

#### Peripheral Mapping RT-Europa

| Peripheral | Base Address | Size | Access Type |
|------------|--------------|------|-------------|
| SRAM | 0x00100000 | 64 KiB | I+D |
| L2 SRAM | 0x40000000 | 256 KiB | I+D |
| GPIO | 0x80000000 | 4 KiB | Data |
| Timer | 0x80040000 | 64 KiB | Data |
| UART0-2 | 0x80100000 | 4 KiB each | Data |
| Watchdog | 0x80200000 | 4 KiB each | Data |
| DMA | 0x80400000 | 256 KiB each| Data |
| PLIC | 0x88000000 | 64 KiB | Data |
| Debug | 0xb0000000 | 64 KiB | I+D |


### Interrupt Interface Comparison

### EM Altair Interrupts
```systemverilog
// Simple direct-mapped interrupts
.irq_software_i(1'b0),      // Not used
.irq_timer_i   (1'b0),      // Not used
.irq_external_i (1'b0),  // Not used
.irq_fast_i     (15'b0),        // Not used
.irq_nm_i      (1'b0)        // No NMI
```

**Interrupt Architecture**:
- Direct connection to CPU
- Vectored interrupt
- No interrupt controller

### RT Europa Interrupts
```systemverilog
// PLIC-based interrupt system
.irq_software_i (1'b0),
.irq_timer_i    (sw_irq),     // Direct timer
.irq_external_i (external_irq),  // From PLIC
.irq_fast_i     (15'b0),        // Not used
.irq_nm_i       (1'b0)

// PLIC handles 32 interrupt sources
rv_plic u_plic (
    .intr_src_i(intr_vector),    // 32-bit vector
    .irq_o     (external_irq),   // To CPU
    .irq_id_o  (irq_id)          // Source ID
)
```

**Interrupt Sources (via PLIC)**:
- UART × 3 (9 interrupts each)
- I2C × 2 (15 interrupts each)
- SPI × 5 (5 interrupts each)
- USB Device (18 interrupts)
- GPIO, Ethernet MAC, Hardware Revoker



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
    CONFIG_DEMO_BASIC,    // EM-Altair equivalent
    CONFIG_DEMO_ENHANCED // RT-Europa equivalent
  } soc_config_e;

  // Main configuration structure
  typedef struct packed {
  // Core Configuration
    bit          EnableUMode;
  
    // Bus Configuration
    bit          UseAXI4Lite;
    bit          UseAXI4;
    
    // Memory Configuration
    bit          EnableSRAM;
    bit          Enableflash;
    int unsigned SRAMSizeKB;
    int unsigned flashSizeMB;
    
    // Interrupt Configuration
    bit          EnableCLINT;
    int unsigned NumIRQSources;
    
    // Peripheral Configuration
    int unsigned NumUART;
    int unsigned NumGPIO;
    bit          EnableTimer;
    
    // Debug Configuration
    bit          EnableDebug;
    int unsigned DbgHwBreakNum;
    
    // Clock Configuration
    bit          MultiClockDomain;
    int unsigned SysClkFreqHz;
    int unsigned HRClkFreqHz;
  } soc_config_t;

  // Predefined configurations
  function automatic soc_config_t get_config(soc_config_e cfg);
    soc_config_t config;
    
    case (cfg)
      CONFIG_DEMO_BASIC: begin
        config.EnableUMode    = 0;
        config.UseTileLink       = 0;
        config.Enableflash    = 0;
        config.SRAMSizeKB        = 128;
        config.flashSizeMB    = 0;
        config.EnablePLIC        = 0;
        config.NumIRQSources     = 2;
        config.NumUART           = 1;
        config.NumGPIO           = 1;
        config.EnableTimer       = 1;
        config.EnableDebug       = 1;
        config.DbgHwBreakNum     = 2;
        config.MultiClockDomain  = 0;
        config.SysClkFreqHz      = 50_000_000;
        config.HRClkFreqHz       = 0;
      end
      
      CONFIG_DEMO_ENHANCED: begin
        config.EnableUMode    = 1;
        config.UseTileLink       = 1;
        config.Enableflash    = 1;
        config.SRAMSizeKB        = 128;
        config.flashSizeMB    = 1;
        config.EnablePLIC        = 1;
        config.NumIRQSources     = 32;
        config.NumUART           = 3;
        config.NumGPIO           = 2;
        config.EnableTimer       = 1;
        config.EnableDebug       = 1;
        config.DbgHwBreakNum     = 2;
        config.MultiClockDomain  = 1;
        config.SysClkFreqHz      = 30_000_000;
        config.HRClkFreqHz       = 100_000_000;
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
  parameter soc_config_pkg::soc_config_e Config = soc_config_pkg::CONFIG_DEMO_BASIC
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
      
      // AXI Lite bus implementation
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

  ```

####  Memory Subsystem

  ```

  // SRAM - always present
  configurable_sram #(
    .SizeKB(cfg.SRAMSizeKB),
    .UseAXIBUS(cfg.UseAXIBus),
    .DataWidth(BusDataWidth)
  ) u_sram (
    .clk_i(clk_sys_i),
    .rst_ni(rst_sys_ni),
    .a_addr_i(sram_a_addr),
    .a_wdata_i(sram_a_wdata),
    .a_rdata_o(sram_a_rdata)
  );
  
  // flash - conditional
  generate
    if (cfg.Enableflash) begin : gen_flash
      
      flash #(
        .flashClkFreq(cfg.HRClkFreqHz),
        .flashSize(cfg.flashSizeMB * 1024 * 1024),
      ) u_flash (
        .clk_i(clk_sys_i),
        .rst_i(rst_i),
        // Interface connections
      );
      
    end
  endgenerate
  
  
```

####     Interrupt Controller


```
  
  generate
    if (cfg.EnablePLIC) begin : gen_plic
      
      logic [31:0] intr_vector;
      
      // Dynamic interrupt assignment based on enabled peripherals
      assign intr_vector = build_interrupt_vector(cfg);
      
      rv_plic #(
        .NumSrc(cfg.NumIRQSources)
      ) u_plic (
        .clk_i(clk_sys_i),
        .rst_ni(rst_sys_ni),
        .intr_src_i(intr_vector[cfg.NumIRQSources-1:0]),
        .irq_o(external_irq),
        .irq_id_o(irq_id),
        .msip_o(msip)
      );
      
    end else begin : gen_direct_irq
      
      // Simple direct interrupt mapping
      assign external_irq = 1'b0;
      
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
    
  // Timer - conditional
  generate
    if (cfg.EnableTimer) begin : gen_timer
      
      rv_timer u_timer (
        .clk_i(clk_sys_i),
        .rst_ni(rst_sys_ni),
        .timer_intr_o(timer_irq)
        // Bus interface
      );
      
    end else begin
      assign timer_irq = 1'b0;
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
    base_addrs[idx] = 32'h00100000; // SRAM
    addr_masks[idx] = ~((cfg.SRAMSizeKB * 1024) - 1);
    idx++;
    
    if (cfg.Enableflash) begin
      base_addrs[idx] = 32'h40000000; // flash
      addr_masks[idx] = ~((cfg.flashSizeMB * 1024 * 1024) - 1);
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

### Instantiation
```systemverilog
unified_soc_system #(
  .Config(soc_config_pkg::CONFIG_DEMO_ENHANCED)
) u_soc (
  .clk_sys_i(clk_100mhz),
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

| Board | FPGA | Constraint Files |
|-------|------|------------------|
| Arty | XC7A50T | pins_arty.xdc, synth_timing.xdc, impl_timing.xdc |
| Ultrascale | Larger FPGA | pins_ultra_xl.xdc, synth_timing_xl.xdc |



#### Basic Pin Constraints (Example from Arty A7)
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
set_false_path -from [get_clocks clk_sys] -to [get_clocks clk_usb]
set_false_path -from [get_clocks clk_usb] -to [get_clocks clk_sys]
```


### Build System Integration

**Makefile**:
```makefile
# Build targets for different configurations
demo-basic:
	fusesoc run --target=synth \
	  --flag=CONFIG_SELECT=CONFIG_DEMO_BASIC \
	  unified_soc --target=artya7

demo-enhanced:
	fusesoc run --target=synth \
	  --flag=CONFIG_SELECT=CONFIG_DEMO_ENHANCED \
	  unified_soc --target=ultrascale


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
    default: CONFIG_DEMO_BASIC
    paramtype: vlogdefine
    description: "Configuration selection"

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

  synth:
    <<: *default_target
    default_tool: vivado
    tools:
      vivado:
        part: xc7a50t-csg324-1
```

## Software Bring-Up

Below details are provided for software bring-up on both the  EM-Altair and RT-Europa  RISC-V SoCs, covering boot sequences, register access patterns, and interrupt handling mechanisms.


- [ ] Boot from 0x00100080
- [ ] Initialize stack pointer
- [ ] Clear BSS
- [ ] Setup UART for console
- [ ] Install timer interrupt
- [ ] Enable global interrupts
- [ ] Main application loop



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

