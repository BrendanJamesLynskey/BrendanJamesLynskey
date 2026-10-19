# Brendan Lynskey

A staff-level engineer across hardware (RTL and FPGA, DSP, signal integrity) and agentic AI. More than 25 years in
hardware, and I write the software too.

**[Home →](https://brendan-lynskey.vercel.app/)** · [Portfolio](https://brendan-lynskey.vercel.app/sites/) · [CV](https://brendan-lynskey.vercel.app/cv/) · [How I check the numbers](https://brendan-lynskey.vercel.app/checks/) · [Hardware, DSP and signal integrity](https://brendan-lynskey.vercel.app/sites/#hardware)

## Sixteen interactive sites, in four tracks

Each site is computed and animated by a tested model, and each is checked against something independent of it.

| Track | Sites |
|---|---|
| **Foundations**: one small model, end to end | [Decoder](https://transformer-decoder-explained.vercel.app/) · [Training](https://transformer-training-explained.vercel.app/training) |
| **Hardware**: the machines underneath, chip to rack | [Kernels](https://gpu-kernels-explained.vercel.app/) · [Systolic](https://systolic-arrays-explained.vercel.app/) · [Accelerators](https://ai-accelerators-explained.vercel.app/) · [Racks](https://ai-racks-explained.vercel.app/) |
| **Inference**: serving models at scale | [Serving](https://llm-inference-explained.vercel.app/) · [Architectures](https://llm-architectures-explained.vercel.app/) · [Numerics](https://numerics-explained.vercel.app/) · [Trade-offs](https://inference-tradeoffs-explained.vercel.app/) |
| **Agents**: building on models | [Harnesses](https://agent-harnesses-explained.vercel.app/) · [Protocols](https://agent-protocols-explained.vercel.app/) · [Context](https://agent-context-explained.vercel.app/) · [Orchestration](https://agent-orchestration-explained.vercel.app/) · [Evals](https://agent-evals-explained.vercel.app/) · [Security](https://agent-security-explained.vercel.app/) |

## Featured

| | What | Checked against |
|---|---|---|
| [Systolic Arrays Explained](https://systolic-arrays-explained.vercel.app/) | Inside a matrix engine, cycle by cycle | A SystemVerilog array in Verilator: 613 values, 0 mismatches |
| [HW Design-Space Agent](https://hw-design-space-agent.vercel.app/) | A LangGraph agent that explores hardware trade-offs down a fidelity ladder to synthesis | Every number from a recorded run of the agent |
| [Signal Integrity](https://brendanjameslynskey.github.io/Signal_Integrity/) | 17 decks, 188 slides, from transmission lines to channel operating margin | 20 cross-checks against published results, largest difference 2.44 % |
| [Agent Orchestration Explained](https://agent-orchestration-explained.vercel.app/) | Graphs, multi-agent patterns and durability | Real LangGraph 1.2.14: 39 sessions, checkpoint history equal after every one of 71 operations |
| [Transformer Decoder Explained](https://transformer-decoder-explained.vercel.app/) | How one forward pass works, live in the browser | PyTorch, operation by operation, to within 1e-5 |
| [LLMs index](https://brendanjameslynskey.github.io/LLMs/) | 41 sub-hubs listing 275 decks | The deck library behind the sites |

<sub>Built with Claude Code as an agentic engineering workflow: I specify the work, set the verification rules and
check the numbers; commits made this way carry a Co-Authored-By line. More on the [portfolio](https://brendan-lynskey.vercel.app/sites/#built).</sub>
