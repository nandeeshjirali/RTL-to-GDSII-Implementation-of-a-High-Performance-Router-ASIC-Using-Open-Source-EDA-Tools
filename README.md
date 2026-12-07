# RTL to GDSII Implementation of Router ASIC Using Open-Source EDA Tools

## Project Overview

This project demonstrates a complete **RTL-to-GDSII ASIC implementation flow** for a 1×3 Router design using open-source Electronic Design Automation (EDA) tools and the SkyWater 130nm (Sky130) Process Design Kit (PDK).

The project covers the complete digital ASIC design process, starting from understanding the hardware specification and RTL development to functional verification, logic synthesis, static timing analysis, design for testability, physical design, and final GDSII layout generation.

The main objective is to understand how a digital hardware design is transformed into a physical chip layout through different stages of the ASIC design flow.

### Complete ASIC Design Flow

**Specification → RTL Design → Functional Verification → Logic Synthesis → Pre-DFT STA → DFT → Post-DFT STA → Physical Design → Signoff → GDSII**

---

## 1. Project Objectives

The major objectives of this project are:

- Understand the complete ASIC design and implementation methodology.
- Study the functionality and architecture of a 1×3 Router.
- Develop and analyze synthesizable RTL using Verilog.
- Perform functional verification using simulation.
- Convert RTL into a technology-mapped gate-level netlist.
- Analyze timing constraints and identify critical paths.
- Implement Design for Testability (DFT) techniques.
- Perform floorplanning, placement, clock tree synthesis and routing.
- Generate and verify the final GDSII layout.
- Gain practical experience with open-source EDA tools.

---

## 2. Design Information

| Parameter | Description |
|---|---|
| Project Name | Router ASIC Implementation |
| Design | 1×3 Router |
| Top Module | router_top |
| Hardware Description Language | Verilog |
| Target Technology | Sky130 |
| Design Type | ASIC |
| Implementation Flow | RTL to GDSII |
| Simulation Tool | Icarus Verilog |
| Waveform Tool | GTKWave |
| Synthesis Tool | Yosys |
| DFT Tool | Fault |
| Timing Analysis | OpenSTA |
| Physical Design | OpenROAD |
| Layout Verification | KLayout and Magic |

---

## 3. Introduction to ASIC Design

An Application-Specific Integrated Circuit (ASIC) is a semiconductor chip designed to perform a specific function or set of functions.

Unlike general-purpose processors, ASICs are customized for particular applications. They are commonly used in communication systems, networking devices, automotive electronics, medical equipment and consumer electronics.

The ASIC design process involves converting a hardware specification into a physical semiconductor layout.

The complete process is generally divided into two major categories:

**1. Front-End Design**

Front-end design focuses on the logical functionality of the chip.

It includes:
- Design specification.
- RTL coding.
- Functional verification.
- Logic synthesis.
- Static timing analysis.

**2. Back-End Design**

Back-end design focuses on converting the logical circuit into a physical layout.

It includes:
- Floorplanning.
- Power planning.
- Placement.
- Clock Tree Synthesis.
- Routing.
- Physical verification.
- GDSII generation.

Both stages are important to ensure that the final chip operates correctly and satisfies area, timing and physical design requirements.

---

## 4. Tools and Technologies Used

The project uses open-source tools for different stages of the ASIC implementation process.

| Tool | Purpose |
|---|---|
| Icarus Verilog | Verilog compilation and simulation |
| GTKWave | Simulation waveform visualization |
| Yosys | RTL synthesis and logic optimization |
| Fault | Design for Testability and ATPG framework |
| Quaigh | Logic optimization and analysis |
| OpenSTA | Static Timing Analysis |
| OpenROAD | Automated physical design implementation |
| KLayout | Layout visualization and inspection |
| Magic | Physical verification, DRC and layout-related operations |

### Technology Used

**Sky130 PDK**

Sky130 is an open-source 130nm semiconductor process design kit. It provides the technology information required to implement digital circuits, including standard-cell libraries, technology rules and physical design data.

The PDK is used during synthesis, timing analysis and physical implementation to map the design to the target semiconductor technology.

---

## 5. System Architecture – 1×3 Router

A router is a digital communication circuit that receives incoming data packets and forwards them to the appropriate output channels.

In this project, the design is based on a 1×3 router architecture.

It contains:
- One input data channel.
- Three independent output channels.
- Packet-based data communication.
- Control logic for packet routing.
- FIFO-based buffering.
- Status and control signals.

### Basic Architecture

```text
                INPUT DATA
                     |
                     |
              +--------------+
              |              |
              |  ROUTER TOP  |
              |              |
              +--------------+
                /     |     \
               /      |      \
              /       |       \
          OUTPUT 0 OUTPUT 1 OUTPUT 2
```

The router receives data through its input interface and uses control information to determine the appropriate output destination.

FIFO buffers are used to temporarily store incoming data and help manage data transfer between input and output interfaces.

---

## 6. ASIC Implementation Flow

### Step 1: Study Design Specification

The first stage is to understand the functional and technical requirements of the router.

A design specification describes what the hardware circuit should do and how different modules interact with each other.

Important areas to study include:

- Functional requirements.
- Input and output signals.
- Data packet format.
- Routing mechanism.
- FIFO operation.
- Control signals.
- Clock and reset behavior.
- Expected system functionality.

A clear understanding of the specification is necessary before developing or analyzing the RTL design.

**Expected Output:**
- Understanding of router functionality.
- Identification of input and output interfaces.
- Understanding of system architecture.

### Step 2: RTL Generation

RTL stands for Register Transfer Level. It describes the digital hardware functionality in terms of registers, combinational logic and data transfers.

Verilog is used as the Hardware Description Language (HDL) for implementing the router.

RTL design describes:
- Sequential logic.
- Combinational logic.
- Registers and counters.
- State machines.
- Data paths.
- Control signals.

The provided RTL source files are available in the project directory.

The RTL code should be synthesizable so that it can be converted into actual hardware gates during logic synthesis.

**Expected Output:**
- Verilog source files.
- RTL module hierarchy.
- Synthesizable hardware description.

### Step 3: Functional Verification

Functional verification ensures that the RTL implementation behaves according to the design specification.

Simulation is performed before synthesis to identify logical errors and incorrect behavior.

A testbench is written to generate input signals, apply different test conditions and check the corresponding outputs.

The verification process includes:

1. Compiling Verilog source files.
2. Generating input test patterns.
3. Running RTL simulation.
4. Monitoring output signals.
5. Checking expected and actual results.
6. Debugging functional errors.
7. Observing simulation waveforms.

Icarus Verilog is used for compilation and simulation, while GTKWave is used to visualize the generated waveform files.

**Expected Output:**
- Simulation results.
- Testbench execution logs.
- VCD waveform files.
- Functional verification reports.

### Step 4: Logic Synthesis

Logic synthesis converts the verified RTL design into a gate-level netlist.

The synthesis tool analyzes the Verilog description and maps the logical operations to standard cells available in the target technology library.

The major activities include:

- RTL elaboration.
- Logic optimization.
- Boolean simplification.
- Technology mapping.
- Gate-level netlist generation.
- Area estimation.

Yosys is used to perform logic synthesis.

During technology mapping, the design is implemented using available standard cells from the Sky130 library.

**Expected Output:**
- Gate-level netlist.
- Synthesis reports.
- Cell statistics.
- Estimated area information.

### Step 5: Pre-DFT Static Timing Analysis (STA)

Static Timing Analysis is a method used to verify whether a digital circuit satisfies its required timing constraints.

It analyzes signal propagation delays through different timing paths without requiring simulation test vectors.

The purpose of pre-DFT STA is to identify timing issues in the synthesized design before inserting test structures.

Important timing concepts include:

**Setup Time:** The minimum time for which data must remain stable before the active clock edge.

**Hold Time:** The minimum time for which data must remain stable after the active clock edge.

**Critical Path:** The longest timing path that determines the maximum operating frequency of the circuit.

**Clock Constraint:** Defines clock characteristics such as period and timing relationships.

The following activities are performed:

- Clock definition.
- Timing constraint configuration.
- Setup timing analysis.
- Hold timing analysis.
- Critical path identification.
- Timing report generation.

OpenSTA is used to perform static timing analysis.

**Expected Output:**
- Setup timing reports.
- Hold timing reports.
- Critical path information.
- Timing violation reports.

### Step 6: Design for Testability (DFT)

Design for Testability is a methodology used to improve the ability to test an integrated circuit after manufacturing.

During semiconductor manufacturing, defects may occur in the fabricated chip. DFT techniques help identify such defects by providing better controllability and observability of internal circuit signals.

The major DFT activities include:

**1. Scan Chain Insertion**

Scan chains connect internal flip-flops in a serial structure. This allows test data to be shifted into and captured from internal registers.

**2. Automatic Test Pattern Generation (ATPG)**

ATPG generates test patterns designed to detect possible manufacturing faults in the circuit.

**3. Boundary Scan (JTAG)**

Boundary scan provides a mechanism for testing connections between integrated circuit pins and supporting board-level testing.

**4. Scan Chain Validation**

The inserted scan structures are checked to ensure that scan operations function correctly.

**5. Testbench Validation**

Simulation is used to verify the behavior of the inserted test logic.

The Fault framework is used for the DFT-related implementation in this project.

**Expected Output:**
- DFT-inserted netlist.
- Scan-related test structures.
- Generated test patterns.
- DFT validation results.

### Step 7: Post-DFT Static Timing Analysis

After inserting DFT structures, static timing analysis is performed again.

DFT insertion can introduce additional cells, connections and timing paths. Therefore, the modified design must be analyzed to ensure that timing requirements are still satisfied.

This stage checks:

- Setup timing violations.
- Hold timing violations.
- Scan-related timing paths.
- Clock-related timing behavior.
- Critical path changes.
- Overall timing performance.

The post-DFT STA results are compared with the pre-DFT STA results to understand the timing impact of DFT insertion.

**Expected Output:**
- Post-DFT timing reports.
- Setup and hold analysis.
- Updated critical path information.
- Timing verification results.

### Step 8: Physical Design – RTL to GDSII

Physical design converts the synthesized and timing-analyzed gate-level netlist into a physical layout that can be used for semiconductor fabrication.

This is one of the most important stages of ASIC implementation.

The physical design process includes the following activities:

**1. Floorplanning**

Floorplanning determines the overall chip area and the placement regions for different design components.

**2. Power Planning**

Power planning creates the power distribution network to deliver power and ground connections to the standard cells.

**3. Placement**

Placement determines the physical locations of standard cells within the defined core area.

**4. Clock Tree Synthesis (CTS)**

CTS creates a clock distribution network to deliver the clock signal to sequential elements while controlling clock skew and insertion delay.

**5. Routing**

Routing connects the placed standard cells using metal interconnect layers according to the technology design rules.

**6. Timing Optimization**

Optimization techniques are applied to improve timing performance and resolve setup or hold violations.

**7. Design Rule Checking (DRC)**

DRC verifies whether the physical layout satisfies the manufacturing rules defined by the technology.

**8. Layout Generation**

After physical implementation and verification, the final layout is exported in GDSII format.

OpenROAD is used for physical design implementation, while KLayout and Magic are used for layout inspection and physical verification.

**Expected Output:**
- Floorplan database.
- Placement database.
- Clock tree database.
- Routed design.
- DEF files.
- Physical design reports.
- Final GDSII layout.

### Step 9: Final Signoff and GDSII Generation

Signoff is the final verification stage before delivering the physical design for fabrication.

The design is checked to ensure that it meets the required physical and electrical constraints.

Important signoff checks include:

- Final timing verification.
- Setup and hold checks.
- Design Rule Checking.
- Layout inspection.
- Connectivity verification.
- Final GDSII validation.

The GDSII file contains the physical layout information of the integrated circuit and is used in the semiconductor manufacturing process.

**Final Output:** A physical layout of the 1×3 Router design in GDSII format.

---

## 7. Project Directory Structure

The repository is organized into separate directories for design files, verification, implementation scripts and reports.

```text
RTL-TO-GDSII/
│
├── RTL/
│   └── Verilog source files
│
├── Testbench/
│   └── Simulation testbenches
│
├── Specification/
│   └── Design specifications
│
├── Simulation/
│   └── Simulation instructions and scripts
│
├── SYNTHESIS/
│   └── Synthesis scripts and reports
│
├── PRE_DFT_STA/
│   └── Pre-DFT timing analysis
│
├── DFT/
│   └── DFT implementation and validation
│
├── POST_DFT_STA/
│   └── Post-DFT timing analysis
│
├── PD/
│   └── Physical design scripts and results
│
├── Makefile
│
└── README.md
```

---

## 8. Prerequisites

Before executing the project, ensure that the following environment is available:

- Ubuntu operating system.
- Icarus Verilog.
- GTKWave.
- Yosys.
- Fault.
- Quaigh.
- OpenSTA.
- OpenROAD.
- KLayout.
- Magic.
- Sky130 PDK.
- Git.
- Make utility.

All tools should be properly installed and configured before executing the complete implementation flow.

---

## 9. Installation Verification

Verify the availability of the required tools using their version or help commands.

```bash
iverilog -V
gtkwave --version
yosys -V
sta -version
openroad -version
klayout -v
magic --version
git --version
make --version
```

The Fault, Quaigh and Sky130 PDK installations should also be checked using their respective installation configurations and executable commands.

---

## 10. Getting Started

### Clone the Repository

Open the Ubuntu terminal and navigate to the directory where you want to store the project.

```bash
git clone https://github.com/inaved-semicon/RTL-TO-GDSII.git
cd RTL-TO-GDSII
```

### Clean Previous Outputs

The project includes a Makefile to remove generated outputs from previous executions.

Before starting a fresh implementation flow, execute:

```bash
make clean
```

This command removes generated files such as:

- Simulation outputs.
- Synthesized netlists.
- DFT outputs.
- Timing reports.
- Physical design databases.
- Generated layout files.

Source files, RTL code, testbenches, scripts and documentation are preserved according to the Makefile configuration.

Cleaning the working directory helps maintain a reproducible implementation environment.

---

## 11. Advantages of the Project

- Provides practical understanding of the complete ASIC design flow.
- Demonstrates the conversion of RTL into a physical chip layout.
- Uses open-source EDA tools.
- Helps understand functional verification and timing analysis.
- Introduces scan-based DFT methodologies.
- Provides experience with physical design implementation.
- Helps understand semiconductor technology libraries.
- Improves knowledge of Verilog and digital hardware design.
- Demonstrates an industry-relevant semiconductor implementation workflow.

---

## 12. Limitations

- The project uses a specific router architecture and target technology.
- Physical implementation depends on correct PDK and library configuration.
- Tool installation and environment setup can be complex.
- Timing and area results depend on design constraints and implementation settings.
- Open-source tools may have different capabilities compared with commercial EDA platforms.
- Final fabrication requires additional manufacturing and signoff requirements.

---

## 13. Applications

The concepts demonstrated in this project are useful in:

- Semiconductor chip design.
- Digital IC development.
- Network communication hardware.
- ASIC design and verification.
- VLSI implementation.
- Embedded hardware systems.
- Design for Testability.
- Physical design engineering.

---

## 14. Learning Outcomes

After completing this project, the following technical concepts can be understood:

1. Fundamentals of ASIC design.
2. RTL coding and functional verification.
3. Gate-level synthesis and technology mapping.
4. Static timing analysis.
5. Scan chain insertion and ATPG.
6. Floorplanning and power planning.
7. Standard-cell placement and clock tree synthesis.
8. Routing and physical optimization.
9. DRC and layout verification.
10. Final GDSII generation.

---

## 15. Conclusion

This project demonstrates an end-to-end ASIC implementation methodology for a 1×3 Router using open-source EDA tools and the Sky130 technology platform.

It covers the major stages of digital hardware development, including RTL design, simulation, synthesis, timing analysis, DFT implementation and physical design.

By completing this flow, the project provides practical exposure to the transformation of a hardware description into a physical semiconductor layout.

It also builds a foundation for understanding VLSI design, ASIC implementation, semiconductor verification and physical design engineering.

---

**Project Domain:** VLSI Design and ASIC Implementation

**Hardware Description Language:** Verilog

**Technology:** Sky130

**Implementation:** RTL to GDSII

**Operating System:** Ubuntu
