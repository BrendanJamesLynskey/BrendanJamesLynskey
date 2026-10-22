# Brendan Lynskey

A staff-level engineer across hardware (RTL and FPGA, DSP, signal integrity), software and agentic AI. More than 25
years in hardware; for the last two years, almost entirely software (agentic AI in Python).

**[Home →](https://brendan-lynskey.vercel.app/)** · [Portfolio](https://brendan-lynskey.vercel.app/sites/) · [CV](https://brendan-lynskey.vercel.app/cv/) · [How I check the numbers](https://brendan-lynskey.vercel.app/checks/) · [Hardware, DSP and signal integrity](https://brendan-lynskey.vercel.app/sites/#hardware)

## Sixteen interactive sites, in four tracks

Each site is computed and animated by a tested model, and each is checked against something independent of it.

| Track | Sites |
|---|---|
| **Foundations**: one small model, end to end | [Decoder](https://transformer-decoder-explained.vercel.app/) · [Training](https://transformer-training-explained.vercel.app/training) |
| **Hardware**: the machines underneath, chip to rack | [Kernels](https://gpu-kernels-explained.vercel.app/) · [Systolic](https://systolic-arrays-explained.vercel.app/) · [Accelerators](https://ai-accelerators-explained.vercel.app/) · [Racks](https://ai-racks-explained.vercel.app/) |
| **Inference**: serving models at scale | [Serving](https://llm-inference-explained.vercel.app/) · [Architectures](https://llm-architectures-explained.vercel.app/) · [Numerics](https://numerics-explained.vercel.app/) · [Trade-offs](https://inference-tradeoffs-explained.vercel.app/) |
| **Agents**: building on models | [Harnesses](https://agent-harnesses-explained.vercel.app/) · [Protocols](https://agent-protocols-explained.vercel.app/) · [Context](https://agent-context-explained.vercel.app/) · [Orchestration](https://agent-orchestration-explained.vercel.app/) · [Evals](https://agent-evals-explained.vercel.app/) · [Security](https://agent-security-explained.vercel.app/) |

## Browse the library

The slide-deck series behind the sites, by subject (also on the [home page](https://brendan-lynskey.vercel.app/library/)). Each index lists
everything in it; each series hub lists its decks in reading order.

| Index | Series hubs |
|---|---|
| **[LLMs](https://brendanjameslynskey.github.io/LLMs/)** | [Transformer Architecture](https://github.com/BrendanJamesLynskey/LLM_Hub_Transformer_Architecture) · [Transformer Training](https://brendanjameslynskey.github.io/LLM_Hub_Transformer_Training/) · [Modern Architectures](https://github.com/BrendanJamesLynskey/LLM_Hub_Modern_Architectures) · [NVIDIA GPUs](https://github.com/BrendanJamesLynskey/LLM_Hub_NVIDIA_GPUs) · [Google TPUs](https://github.com/BrendanJamesLynskey/LLM_Hub_Google_TPUs) · [Inference Simulators](https://github.com/BrendanJamesLynskey/LLM_Hub_Inference_Simulators) · [Agents & Orchestration](https://github.com/BrendanJamesLynskey/LLM_Hub_Agents) · [Model Context Protocol](https://github.com/BrendanJamesLynskey/LLM_Hub_MCP) · [all 34 →](https://brendanjameslynskey.github.io/LLMs/#series-in-this-index) |
| **[Hardware](https://brendanjameslynskey.github.io/Hardware/)** | [Signal Integrity](https://brendanjameslynskey.github.io/Signal_Integrity/) · [Silicon Photonics](https://brendanjameslynskey.github.io/Optical_Hub_Silicon_Photonics/) · [Optics for Data Centres](https://brendanjameslynskey.github.io/Optical_Hub_Data_Centres/) · [FHE Accelerator Simulators](https://brendanjameslynskey.github.io/FHE_Hub_Accelerator_Simulators/) · [Simulation Engineering Toolkit](https://brendanjameslynskey.github.io/SimEng_Hub_Toolkit/) · [Arm Cortex-M](https://brendanjameslynskey.github.io/Cortex_M/) · [Arm AMBA](https://brendanjameslynskey.github.io/AMBA/) · [Modern SoC Design](https://github.com/BrendanJamesLynskey/SoC) · [all 15 →](https://github.com/BrendanJamesLynskey/Hardware#series-in-this-index) |
| **[Software](https://brendanjameslynskey.github.io/Software/)** | [Identity & Authorisation](https://brendanjameslynskey.github.io/SW_Hub_Identity_Authorisation/) · [CI/CD & DevOps](https://brendanjameslynskey.github.io/SW_Hub_CI_CD_DevOps/) · [Web Development](https://brendanjameslynskey.github.io/SW_Hub_Web_Development/) · [Algorithms & Data Structures](https://brendanjameslynskey.github.io/SW_Hub_Algorithms_Data_Structures/) · [Compilers](https://brendanjameslynskey.github.io/Compilers/) · [Cloud *aaS](https://github.com/BrendanJamesLynskey/Cloud_aaS_Hub) · [all 8 →](https://brendanjameslynskey.github.io/Software/#series-in-this-index) |
| **[Mathematics](https://brendanjameslynskey.github.io/Mathematics/)** | [Cryptography](https://brendanjameslynskey.github.io/Cryptography/) · [Coding Theory](https://brendanjameslynskey.github.io/Coding/) · [Quantitative Finance](https://brendanjameslynskey.github.io/Wilmott_QF_Hub/) · [Maths for ML](https://brendanjameslynskey.github.io/MML_Hub/) · [Historical Mathematicians](https://brendanjameslynskey.github.io/Historical_Mathematicians/) · [Historical Physicists](https://brendanjameslynskey.github.io/Historical_Physicists/) |
| **[DSP & Music](https://github.com/BrendanJamesLynskey/DSP_and_Music)** | [Neural Sound Synthesis](https://brendanjameslynskey.github.io/Neural_Sound_Synthesis/) · [Audio Plugins](https://brendanjameslynskey.github.io/Audio_Plugins/) · [J. O. Smith companions](https://github.com/BrendanJamesLynskey/DSP_and_Music/blob/main/JOS_Companions.md) |
| **[Miscellaneous](https://github.com/BrendanJamesLynskey/Miscellaneous)** | [Interview Preparation](https://brendanjameslynskey.github.io/Interview_Prep_Hub/) · [Psychology & Philosophy](https://brendanjameslynskey.github.io/Psychology_Philosophy/) · [Early Music](https://brendanjameslynskey.github.io/Early_Music/) |

## Featured

| | What | Checked against |
|---|---|---|
| [Systolic Arrays Explained](https://systolic-arrays-explained.vercel.app/) | Inside a matrix engine, cycle by cycle | A SystemVerilog array in Verilator: 613 values, 0 mismatches |
| [HW Design-Space Agent](https://hw-design-space-agent.vercel.app/) | A LangGraph agent that explores hardware trade-offs down a fidelity ladder to synthesis | Every number from a recorded run of the agent |
| [Signal Integrity](https://brendanjameslynskey.github.io/Signal_Integrity/) | 17 decks, 188 slides, from transmission lines to channel operating margin | 20 cross-checks against published results, largest difference 2.44 % |
| [Agent Orchestration Explained](https://agent-orchestration-explained.vercel.app/) | Graphs, multi-agent patterns and durability | Real LangGraph 1.2.14: 39 sessions, checkpoint history equal after every one of 71 operations |
| [Transformer Decoder Explained](https://transformer-decoder-explained.vercel.app/) | How one forward pass works, live in the browser | PyTorch, operation by operation, to within 1e-5 |
| [Transformer decoder in RTL](https://github.com/BrendanJamesLynskey/LLM_Transformer_Decoder_RTL) | A synthesisable SystemVerilog pre-norm decoder block with a KV cache, in Q8.8 fixed point | 84 passing tests: 54 bit-accurate against a Python golden model, 30 RTL simulations |

<sub>Built with Claude Code as an agentic engineering workflow: I specify the work, set the verification rules and
check the numbers; commits made this way carry a Co-Authored-By line. More on the [portfolio](https://brendan-lynskey.vercel.app/sites/#built).</sub>
