# Quintauris Assignment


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

```systemverilog
module unified_soc_system #(
  parameter soc_config_pkg::soc_config_e Config = soc_config_pkg::CONFIG_DEMO_BASIC,
  parameter string SRAMInitFile = ""
) (
  // Clock and reset - always present
  input  logic clk_sys_i,
  input  logic rst_sys_ni,
  
  input  logic clk_hr_i,     // if (cfg.Enableflash)
  input  logic clk_hr90p_i,
  input  logic clk_hr3x_i,
  input  logic rst_hr_ni,
  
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
  
  // Conditional signal generation
  localparam int unsigned NumHosts = cfg.EnableDebug ? 2 : 1;
  localparam int unsigned NumDevices = calculate_num_devices(cfg);
  
  //////////////////////////////////////////////
  // CPU Core instantiation with conditional features
  //////////////////////////////////////////////
  
  generate
    if (cfg.EnableUMode) begin : gen_cheri_core
      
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
  
  //////////////////////////////////////////////
  // Bus Infrastructure Selection
  //////////////////////////////////////////////
  
  generate
    if (cfg.UseTileLink) begin : gen_axi4_bus
      
      // AXI4 signals
      
    end else begin : gen_axi4_lite_bus
      
      // Simple bus implementation
      gen_axi4_lite_bus #(
        .NrDevices(NumDevices),
        .NrHosts(NumHosts),
        .DataWidth(32),
        .AddressWidth(32),
        .EnablePipelining(cfg.EnablePipelining)
      ) u_bus (
        .clk_i(clk_sys_i),
        .rst_ni(rst_sys_ni),
        .host_req_i(host_req),
        .host_gnt_o(host_gnt),
        .host_addr_i(host_addr),
        .host_we_i(host_we),
        .host_be_i(host_be),
        .host_wdata_i(host_wdata),
        .host_rvalid_o(host_rvalid),
        .host_rdata_o(host_rdata),
        .host_err_o(host_err),
        .device_req_o(device_req),
        .device_addr_o(device_addr),
        .device_we_o(device_we),
        .device_be_o(device_be),
        .device_wdata_o(device_wdata),
        .device_rvalid_i(device_rvalid),
        .device_rdata_i(device_rdata),
        .device_err_i(device_err),
        .cfg_device_addr_base,
        .cfg_device_addr_mask
      );
      
    end
  endgenerate
  
  //////////////////////////////////////////////
  // Memory Subsystem
  //////////////////////////////////////////////
  
  // SRAM - always present
  configurable_sram #(
    .SizeKB(cfg.SRAMSizeKB),
    .UseTileLink(cfg.UseTileLink),
    .DualPort(cfg.EnableDualXbar),
    .DataWidth(BusDataWidth)
  ) u_sram (
    .clk_i(clk_sys_i),
    .rst_ni(rst_sys_ni),
    // Port A - Data
    .a_req_i(sram_a_req),
    .a_we_i(sram_a_we),
    .a_addr_i(sram_a_addr),
    .a_wdata_i(sram_a_wdata),
    .a_rdata_o(sram_a_rdata),
    // Port B - Instructions (if dual port)
    .b_req_i(cfg.EnableDualXbar ? sram_b_req : '0),
    .b_addr_i(cfg.EnableDualXbar ? sram_b_addr : '0),
    .b_rdata_o(sram_b_rdata)
  );
  
  // flash - conditional
  generate
    if (cfg.Enableflash) begin : gen_flash
      
      flash #(
        .flashClkFreq(cfg.HRClkFreqHz),
        .flashSize(cfg.flashSizeMB * 1024 * 1024),
        .EnableCapTags(cfg.EnableCHERI)
      ) u_flash (
        .clk_i(clk_sys_i),
        .rst_ni(rst_sys_ni),
        .clk_hr_i(clk_hr_i),
        .clk_hr90p_i(clk_hr90p_i),
        .clk_hr3x_i(clk_hr3x_i),
        .rst_hr_ni(rst_hr_ni),
        // Interface connections
      );
      
    end
  endgenerate
  
  //////////////////////////////////////////////
  // Interrupt Controller
  //////////////////////////////////////////////
  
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
  
  //////////////////////////////////////////////
  // Peripheral Instantiation
  //////////////////////////////////////////////
  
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
  
  
  //////////////////////////////////////////////
  // Helper Functions
  //////////////////////////////////////////////
  
  function automatic int unsigned calculate_num_devices(soc_config_pkg::soc_config_t cfg);
    int unsigned count = 1; // SRAM always present
    if (cfg.Enableflash) count++;
    if (cfg.EnableRevTags) count++;
    if (cfg.EnableDebug) count++;
    count += cfg.NumUART;
    count += cfg.NumGPIO;
    if (cfg.EnableTimer) count++;
    if (cfg.EnablePLIC) count++;
    // Add other peripherals...
    return count;
  endfunction
  
  function automatic logic [31:0] build_interrupt_vector(soc_config_pkg::soc_config_t cfg);
    logic [31:0] vec = '0;
    int unsigned idx = 0;
    
    // Assign interrupts based on enabled peripherals
    for (int i = 0; i < cfg.NumUART; i++) begin
      vec[idx++] = uart_irq[i];
    end
    // Continue for other peripherals...
    
    return vec;
  endfunction

endmodule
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


##  Configuration Management

### Build System Integration

**Makefile approach**:
```makefile
# Build targets for different configurations
demo-basic:
	fusesoc run --target=synth \
	  --flag=CONFIG_SELECT=CONFIG_DEMO_BASIC \
	  unified_soc

demo-enhanced:
	fusesoc run --target=synth \
	  --flag=CONFIG_SELECT=CONFIG_DEMO_ENHANCED \
	  unified_soc
```

### FuseSoC Core File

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


## Example Usage

### Creating a Custom Configuration
```systemverilog
// In soc_config_pkg.sv
CONFIG_CUSTOM_BOARD: begin
  config = get_config(CONFIG_DEMO_BASIC); // Start from base
  config.NumUART = 2;                     // Customize
  config.EnableI2C = 1;
  config.NumI2C = 1;
  config.SysClkFreqHz = 100_000_000;
end
```

### Instantiation
```systemverilog
unified_soc_system #(
  .Config(soc_config_pkg::CONFIG_CUSTOM_BOARD),
  .SRAMInitFile("firmware.hex")
) u_soc (
  .clk_sys_i(clk_100mhz),
  .rst_sys_ni(rst_n),
  // ... connections
);
```
