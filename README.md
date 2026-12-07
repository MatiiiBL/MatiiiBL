<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Matías Blanco. Computer Engineering at Columbia University. I build fast, verified systems from scratch: a RISC-V SoC, driverless racing, a tensor compiler." src="assets/banner-light.svg" width="100%">
</picture>

I'm a Computer Engineering student at Columbia (AI minor, class of 2029), originally from Montevideo. I like problems where the system has to be fast *and* right, from RTL and robotics to ML compilers and LLM pipelines. I profile before I optimize, check every fast path against a slow reference, and benchmark against the libraries people already use.

Outside class I'm on **Columbia Formula Racing**.

**Looking for a summer 2027 research internship** in computer architecture, robotics or ML systems.

[matiiibl.github.io/myportfolio](https://matiiibl.github.io/myportfolio/) · [LinkedIn](https://www.linkedin.com/in/matias-blanco-uy/) · [matias.blancobalaguer@columbia.edu](mailto:matias.blancobalaguer@columbia.edu)

### Selected work

| Project | What it is | Headline result |
|---|---|---|
| [Pulse](https://github.com/MatiiiBL/riscv-npu-soc) | RISC-V SoC + INT8 systolic NPU, SystemVerilog | MNIST 115× faster on the NPU than the CPU; 2.86 CoreMark/MHz (RTL simulation) |
| [Apex](https://github.com/MatiiiBL/apex-driverless) | Formula Student Driverless stack and its simulator, C++20 | 33/33 ten-lap runs starting with no map, no cone hit; MPC 358 µs p99 |
| [vecdex](https://github.com/MatiiiBL/HNSW_vector_search) | HNSW vector search, C++20 | 18,000 QPS at 96.4% recall@10 on SIFT1M, 1.78× FAISS HNSW |
| [minillm](https://github.com/MatiiiBL/LLM-inference-engine) | Llama-architecture inference engine, C++20 | Greedy tokens match PyTorch exactly; Q8_0 weights 3.8× smaller |
| [minillm-metal](https://github.com/MatiiiBL/minillm-metal) | Metal GPU backend for minillm | 512-token BF16 prefill 3.48× faster than the CPU engine |
| [Tessera](https://github.com/MatiiiBL/tessera) | Tensor compiler for Apple silicon | GPT-2 1.56× faster than PyTorch MPS on the M4 GPU |
| [Précis](https://github.com/MatiiiBL/precis) | Parallel LLM paper-verification pipeline | 166 papers/min under simulated rate limits, with stand-in models |


<a href="https://github.com/MatiiiBL/riscv-npu-soc">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/pulse-dark.svg">
    <img alt="Pulse: a RISC-V SoC in SystemVerilog, a 5-stage RV32IM CPU driving an 8×8 INT8 systolic-array NPU. In cycle-accurate RTL simulation MNIST runs 115× faster on the NPU than on the CPU, the NPU reaches up to 58.9 of 64 MACs per cycle on a tile whose operands are already in its buffers, and the CPU scores 2.86 CoreMark/MHz; the FPGA build meets timing at 40 MHz on an ECP5 but has not run on a board yet." src="assets/pulse-light.svg" width="100%">
  </picture>
</a>

<a href="https://github.com/MatiiiBL/apex-driverless">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/apex-dark.svg">
    <img alt="Apex: an autonomous Formula Student Driverless stack in C++20 and the simulator it races in. Starting with no map, lap 1 maps a cone track with LiDAR, camera and EKF-SLAM; laps 2 to 10 race a minimum-curvature raceline with MPC. 33 of 33 ten-lap runs on eleven tracks finished with no cone hit (each run starts with no map, but the tracks are not held out from tuning), the map is accurate to 1.4 cm (median), and the MPC runs in 358 microseconds at p99." src="assets/apex-light.svg" width="100%">
  </picture>
</a>

<a href="https://github.com/MatiiiBL/HNSW_vector_search">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/vecdex-dark.svg">
    <img alt="vecdex: HNSW vector search in C++20. 18,000 queries/s at 96.4% recall@10 on SIFT1M, 1.78× FAISS HNSW with the same parameters, and a 1M-vector build in 28 s on 10 threads." src="assets/vecdex-light.svg" width="100%">
  </picture>
</a>

<a href="https://github.com/MatiiiBL/LLM-inference-engine">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/minillm-dark.svg">
    <img alt="minillm: a from-scratch Llama-architecture inference engine in C++20 running SmolLM2-135M. Greedy tokens match PyTorch exactly; Q8_0 weights are 3.8× smaller." src="assets/minillm-light.svg" width="100%">
  </picture>
</a>

<a href="https://github.com/MatiiiBL/minillm-metal">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/minillm-metal-dark.svg">
    <img alt="minillm-metal: a Metal GPU backend for minillm, every kernel of SmolLM2-135M's forward pass checked against minillm's reference and PyTorch and measured against the M4's own ceilings. On an M4 MacBook Air a 512-token BF16 prefill runs 3.48× faster than minillm's CPU engine, at 55% of the GPU's measured MMA ceiling on execution time; greedy tokens match the CPU engine exactly over 9 prompts of 96 tokens; decoding one sequence is a tie in BF16 and a loss in Q8_0." src="assets/minillm-metal-light.svg" width="100%">
  </picture>
</a>

<a href="https://github.com/MatiiiBL/tessera">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/tessera-dark.svg">
    <img alt="Tessera: a tensor compiler for Apple silicon that compiles ONNX models through graph fusion, a TensorIR-style loop IR and a learned-cost-model autotuner to C (NEON and SME) or Metal. On the M4 GPU it beats eager PyTorch (CPU and MPS) and ONNX Runtime (CPU) on ResNet-50, MobileNetV2, BERT and GPT-2 (GPT-2 1.56 times faster than PyTorch MPS), with outputs within 3e-6 of ONNX Runtime." src="assets/tessera-light.svg" width="100%">
  </picture>
</a>

<a href="https://github.com/MatiiiBL/precis">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/precis-dark.svg">
    <img alt="Précis: a pipeline built for LLM agents to read and check thousands of research papers in parallel. Measured offline with stand-in models, not a real LLM: 166 papers/min under simulated API rate limits and no request paid twice after a SIGKILL. 2,896 arXiv papers parsed." src="assets/precis-light.svg" width="100%">
  </picture>
</a>

<a href="https://github.com/MateoVidalS/makecu-guante">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/memo-dark.svg">
    <img alt="memo, AI category winner at makeCU: a tendon-driven stroke-rehab glove. I owned the webcam hand tracking." src="assets/memo-light.svg" width="100%">
  </picture>
</a>

<a href="https://github.com/MatiiiBL/housing-energy-assistance">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wattsgood-dark.svg">
    <img alt="WattsGood, 1st place at an 8-hour hackathon: a bilingual web app where Claude and web search match NYC households to energy assistance programs." src="assets/wattsgood-light.svg" width="100%">
  </picture>
</a>

<a href="https://github.com/MatiiiBL/ShellC">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/shellc-dark.svg">
    <img alt="ShellC: a small Unix shell in C with cd and exit built in and no heap allocation; no pipes or redirection." src="assets/shellc-light.svg" width="100%">
  </picture>
</a>

### Experience

**Forva Systems** · AI Engineer · New York · Dec 2025 – Oct 2026<br>
AI backend of an EMS platform for EMTs and paramedics. I designed the anti-hallucination guardrails for clinical LLM extraction (schema-constrained outputs, verbatim-quote provenance, gap-aware context windows, human sign-off on every medication) and a dev/held-out eval harness that scores word error rate, medical-term survival and number grounding.

**Y Combinator Startup School** · Selected participant · San Francisco · Jul 2026<br>
Picked from 30,000+ applicants. In the 48-hour build sprint I wrote an agentic Python pipeline that runs parallel LLM summarization over 2,000+ research PDFs.

**AdAstra** · Software Engineer Intern · Montevideo · Sep – Dec 2024<br>
Full-stack social platform in C#, React, PostgreSQL and Python. Deployed Gemma on-premise to flag AI-generated images and stop fraud.

### Toolbox

**Hardware** &nbsp; `SystemVerilog` `RISC-V` `Verilator` `cocotb` `Yosys / nextpnr` `ECP5 FPGA`<br>
**Robotics** &nbsp; `EKF-SLAM` `MPC` `QP solvers` `motion planning` `Eigen`<br>
**Systems** &nbsp; `C++20` `C` `CMake` `NEON / SME SIMD` `POSIX` `Linux`<br>
**Correctness** &nbsp; `ASan` `UBSan` `TSan` `libFuzzer` `Valgrind` `GitHub Actions`<br>
**ML** &nbsp; `PyTorch` `ONNX` `Metal` `NumPy` `pybind11` `MediaPipe` `LLM agents & evals`<br>
**Product** &nbsp; `TypeScript` `React` `Node.js` `C# / ASP.NET Core` `PostgreSQL` `Flutter`

Spanish (native) · English (fluent) · Portuguese (advanced) · Chinese (learning)

<sub>The graphics on this page are drawn by <a href="scripts/render.py">scripts/render.py</a>; the vecdex, minillm-metal and Tessera charts plot each project's benchmark results, and the Apex track is one of its evaluation circuits, drawn with the simulated lap-1 map and planned raceline from its planning benchmark. To redraw them: <code>python3 -m venv .venv &amp;&amp; .venv/bin/pip install -r scripts/requirements.txt &amp;&amp; .venv/bin/python scripts/render.py</code> (the fonts download on the first run).</sub>
