<p align="left">
  <a href="https://github.com/tapan-04">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=2800&pause=1000&color=2DD4BF&background=00000000&vCenter=true&width=720&lines=Tapan+Damisetty;RTL+Design+%26+Functional+Verification;Verilog+HDL+%E2%80%A2+SystemVerilog+%E2%80%A2+Lint+%E2%80%A2+Synthesis" alt="Typing SVG" />
  </a>
</p>

<p align="left">
  <a href="https://www.linkedin.com/in/damisettytapan/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-161B22?style=for-the-badge&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" /></a>
  <a href="mailto:damisettytapan@gmail.com" target="_blank"><img src="https://img.shields.io/badge/Email-161B22?style=for-the-badge&logo=gmail&logoColor=F87171" alt="Email" /></a>
  <a href="https://edaplayground.com/" target="_blank"><img src="https://img.shields.io/badge/EDA_Playground-161B22?style=for-the-badge&logo=codepen&logoColor=FB923C" alt="EDA Playground" /></a>
</p>

<img src="./divider.svg" width="100%" height="3" />

## ⚡ Engineering Focus

Hardware design and functional verification workspace dedicated to **synthesizable RTL**, **self-checking testbench architecture**, **static lint hygiene**, and **waveform-verified sign-off**.

```systemverilog
package dv_workspace_pkg;

  typedef enum {
    ARCH_SPEC,      // Block diagrams & timing specs (draw.io)
    RTL_DESIGN,     // Synthesizable Verilog / SystemVerilog
    LINT_CHECK,     // Static RTL sign-off (Synopsys SpyGlass)
    SIM_VERIFY,     // Waveform & self-checking debug (QuestaSim / EDA Playground)
    SYNTHESIS       // Gate-level mapping (Quartus Prime / dc_shell)
  } flow_stage_e;

  typedef struct {
    string hdls;
    string eda_flow;
    string env;
  } stack_t;

  localparam stack_t WORKSPACE = '{
    hdls     : "Verilog HDL | SystemVerilog",
    eda_flow : "QuestaSim | SpyGlass | Design Compiler | Quartus Prime | Virtuoso",
    env      : "Linux CLI | draw.io | Git"
  };

endpackage
