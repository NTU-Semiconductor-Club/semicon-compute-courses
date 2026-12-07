# NTU Graduate Courses for Semiconductors and Compute

A curated list of NTU graduate-level courses for students who want to work on chips, fabs, embedded systems, or GPU and AI compute. The list uses the four pillars of the [NTU Semiconductor Club](https://github.com/NTU-Semiconductor-Club).

Source: [NTU-Graduate-Courses](https://github.com/666996/NTU-Graduate-Courses) (fork of [ldkong1205/NTU-Graduate-Courses](https://github.com/ldkong1205/NTU-Graduate-Courses)). This repo holds links only. It does not copy any course material.

> [!NOTE]
> The source list is from about 2020. Course codes, titles, and offerings change. Check the current NTU course catalogue before you plan your modules.
>
> - **EE** courses are from the School of Electrical and Electronic Engineering (EEE).
> - **NM** courses are from the MSc in Integrated Circuit Design (NTU and TUM Asia).
> - **AI** and **CE** courses are from the College of Computing and Data Science (CCDS, formerly SCSE). Newer CCDS courses can use different codes.

**Legend:** 📂 = materials are public (slides, tutorials, or syllabus). ⭐ = core course for the pillar.

---

## 1. 🎨 IC Design and Architecture

| Code | Course | Materials | Why it matters |
|:--|:--|:--|:--|
| NM6001 ⭐ | Digital IC Design | | CMOS logic, timing, and power. The base for all digital chip work. |
| EE6306 | Digital IC Design | | The EEE version of digital IC design. |
| NM6002 ⭐ | System-on-Chip Solutions and Architecture | | How CPUs, accelerators, memory, and buses fit on one die. |
| NM6004 ⭐ | Design Methodology and Automation | | The EDA flow: synthesis, place and route, and verification. |
| NM6008 | Digital Circuit Design Lab | | Hands-on RTL-to-layout practice. |
| NM6014 | Design for Testability of VLSI | | Scan chains, BIST, and ATPG. Needed for tape-out. |
| NM6003 ⭐ | Analog IC Design | | Amplifiers, current mirrors, and bias circuits. |
| EE6307 | Analog IC Design | | The EEE version of analog IC design. |
| NM6007 | Analog Circuit Design Lab | | Hands-on analog simulation and layout. |
| NM6006 | Mixed Signal Circuit Design | | ADCs, DACs, and PLLs. These connect analog and digital. |
| EE6128 | RF Circuits for Wireless Communications | | LNAs, mixers, and oscillators for RF ICs. |
| EE6303 | Electromagnetic Compatibility Design | | Noise and signal integrity at board and chip level. |

## 2. 🏭 Devices, Fabrication, and Packaging

| Code | Course | Materials | Why it matters |
|:--|:--|:--|:--|
| EE6601 ⭐ | Advanced Wafer Processing | [📂](https://github.com/NTU-CCA/EE6601) | Lithography, etch, deposition, and doping. The core fab course. |
| NM6012 ⭐ | Advanced MOSFETs and Novel Devices | [📂 Slides](https://github.com/666996/NTU-Graduate-Courses/tree/master/Courses/NM6012/Slides) · [📂 Tutorials](https://github.com/666996/NTU-Graduate-Courses/tree/master/Courses/NM6012/Tutorials) | Short-channel effects, FinFETs, and tunnel FETs. Includes a Silvaco TCAD tutorial. |
| EE6604 | Advanced Topics in Semiconductor Devices | | Device physics past the MOSFET. |
| EE6610 ⭐ | Integrated Circuit (IC) Packaging | | Wire bond, flip chip, and 2.5D/3D. Packaging is a large part of Singapore's industry. |
| NM6010 | IC Packaging | | The NM version of IC packaging. |
| EE6602 | Quality and Reliability Engineering | | Yield, failure analysis, and reliability tests. Used in every fab and OSAT. |
| EE6808 | LED Lighting and Display Technologies | | Compound semiconductors and optoelectronic devices. |
| EE6501 | Power Electronic Converters | | Where power semiconductors (SiC, GaN) are used. |

## 3. 💻 Embedded and Real-Time Systems

| Code | Course | Materials | Why it matters |
|:--|:--|:--|:--|
| EE6402 ⭐ | Real-Time DSP Design and Applications | | DSP on real hardware with hard deadlines. |
| EE6401 | Advanced Digital Signal Processing | [📂](https://github.com/NTU-CCA/EE6401) | Filter and transform theory for DSP firmware and hardware. |
| EE6203 | Computer Control Systems | [📂](https://github.com/NTU-CCA/EE6203) | Digital control loops on microcontrollers. |
| EE6223 | Computer Control Networks | [📂](https://github.com/NTU-CCA/EE6223) | Field buses and industrial networks. |
| EE6226 | Discrete Event Systems | [📂 Slides](https://github.com/666996/NTU-Graduate-Courses/tree/master/Courses/EE6226/Slides) | Automata and supervisory control. Used for fab tool scheduling (cluster tools). |
| EE6108 | Computer Networks | | Network stacks for connected devices. |

## 4. 🧠 GPU, AI, and Compute

| Code | Course | Materials | Why it matters |
|:--|:--|:--|:--|
| CE7490 ⭐ | Special Advanced Topic: Distributed Systems | | Scale work across many machines. The base for clusters and training jobs. |
| EE7201 ⭐ | Computational Methods in Engineering | [📂 Syllabus](https://github.com/666996/NTU-Graduate-Courses/tree/master/Courses/EE7201) | Linear algebra, Monte Carlo, and ODE solvers. These are the kernels that GPUs run. |
| AI6103 ⭐ | Deep Learning and Applications | | The workloads that AI accelerators are built for. |
| CE7454 | Deep Learning for Data Science | [📂](https://github.com/NTU-CCA/CE7454) | Deep learning with more hands-on code. |
| AI6102 | Machine Learning: Methodologies and Applications | | Classic ML. Also used for yield prediction and defect detection. |
| AI6104 | Mathematics for AI | | Linear algebra and optimization for ML. |
| CE7426 | Advanced Topic in Convex Optimization | | Optimization for ML training, EDA, and compilers. |
| EE6227 | Genetic Algorithms and Machine Learning | [📂](https://github.com/NTU-CCA/EE6227) | Search methods. Used in design-space exploration and placement. |
| EE6222 | Machine Vision | [📂](https://github.com/NTU-CCA/EE6222) | Vision for wafer and package inspection. |

## 🧮 Shared Foundations

| Code | Course | Materials | Why it matters |
|:--|:--|:--|:--|
| EE7401 | Probability and Random Processes | | Noise, yield statistics, and ML theory. |
| EE7204 | Linear Systems | | Base for circuits, control, and signal processing. |
| EE7205 | Research Methods | | Useful if you plan a research project or PhD. |

---

## Suggested Tracks

Pick 4 to 6 courses for one track. Take one foundation course if your basics are weak.

| Track | Target roles | Courses |
|:--|:--|:--|
| **Digital design** | RTL, ASIC, or physical design engineer | NM6001 → NM6004 → NM6002 → NM6014, with NM6008 lab |
| **Analog and mixed signal** | Analog or AMS design engineer | NM6003 → NM6006 → EE6128, with NM6007 lab |
| **Process and devices** | Process, integration, or device engineer | EE6601 → NM6012 → EE6604 → EE6602 |
| **Packaging and reliability** | Packaging, failure analysis, or OSAT engineer | EE6610 → EE6602 → EE6601 |
| **Embedded systems** | Firmware or embedded engineer | EE6402 → EE6401 → EE6203 → EE6223 |
| **AI accelerators** | Hardware architect for ML chips | NM6002 → NM6001 → AI6103 → CE7426 |
| **GPU and AI compute** | GPU kernel, ML systems, or inference engineer | EE7201 → AI6103 → CE7490 → AI6104 |

Pair the **GPU and AI compute** track with the club's [GPU workshop](https://github.com/NTU-Semiconductor-Club/gpu-workshop) (Triton kernels on AMD MI50).

---

## Contributing

Found a wrong code, a new course, or a public link to materials? Open an issue or a pull request. Only add links to material that the lecturer or NTU has made public.

All course materials are © Nanyang Technological University and their authors. This list only links to them.
