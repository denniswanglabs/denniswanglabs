# Dennis Wang

**Mechanical engineer: thermal-fluid science, instrumentation and test rigs, and AI tooling built on first principles.**

Ann Arbor, MI · M.S.E. Mechanical Engineering, University of Michigan (2026–2028, expected)

[![Portfolio](https://img.shields.io/badge/Portfolio-chienyinwang.vercel.app-0A0A0A?style=flat-square&logo=googlechrome&logoColor=white)](https://chienyinwang.vercel.app)
[![Resume](https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF-B7410E?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://chienyinwang.vercel.app/resume.pdf)

---

## Walk Agent — Winner, NVIDIA Agent Hackathon (GTC Taipei 2026)

An autonomous web agent on the NVIDIA stack. Selected by NVIDIA judges for "innovation and technical use of NemoClaw."

- **Sandboxed discovery, host-side performance.** The Nemotron 3 Super 120B agent is isolated in a NemoClaw sandbox under seccomp and network-policy guardrails. A sandboxed discovery pass logs actions that a host-side performer replays, so untrusted page content never reaches the host.
- **Measured, not asserted.** A 12-target evaluation suite with independent grading raised task success from about 58% to about 92% and cut mean run time 46%.

[![Repo](https://img.shields.io/badge/Repo-promo--agent-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/denniswanglabs/promo-agent)
[![Demo](https://img.shields.io/badge/Demo-video-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/g-LlnJyLMzc)

`promo-agent` is the hackathon entry, frozen at tag `v1.0-gtc-taipei-winner`. [`walk`](https://github.com/denniswanglabs/walk) is the productized line of Walk Agent.

---

## Engineering

Detail and figures: [chienyinwang.vercel.app](https://chienyinwang.vercel.app/#engineering)

- **[Diamond-grain extraction from grinding-wheel scans](https://chienyinwang.vercel.app/#engineering)** — per-grain base-line detection on Keyence VK-X110 laser-scan height maps, a solid-closure rule that adds no unmeasured surface, and STEP export of grain solids for contact simulation; plus a browser review tool to adjust each base line, record accept/reject verdicts, and drive the CAD bake.
- **[Sliding Stretch-Bending](https://chienyinwang.vercel.app/#engineering)** — a wire-forming process that makes multi-radius TAVI wires in a single draw, reducing manufacturing time. First-author poster, PRESM 2025 (Chiang Mai).
- **[Instrumentation and test rigs](https://chienyinwang.vercel.app/#engineering)** — Python control of a Zaber stage with Arduino load-cell force feedback and data logging; a cantilever rig with laser displacement sensing that measures wire tip stiffness at 0.05 N per gram.
- **[Expandable pVAD mechanism](https://chienyinwang.vercel.app/#engineering)** — prototyped 80% radial compression of a 14 mm impeller; Nitinol shape-memory actuation via controlled heating, with stress–strain analysis of the impeller.
- **[Autoinjector failure diagnostics](https://chienyinwang.vercel.app/#engineering)** — a non-destructive framework built from high-speed video of stopper–drug air-compression dynamics, detecting plunger-actuation failures and needle blockages; co-developed a first-principles extended-Bernoulli model of injection time across design and fluid parameters.
- **[Wire straightening at 0.1 mm](https://chienyinwang.vercel.app/#engineering)** — extended straightening capability from 0.2 mm to 0.1 mm wires through reduced curvature radii; magnetic oil-filtration system and robotic-arm components in Inventor that automate wire welding.

---

## Software

- **[Filmo](https://github.com/denniswanglabs/filmo)** (MIT) — an agentic launch-film producer, live at [filmo.dev](https://filmo.dev). Reads a live product page, diagnoses the conversion gap, plans and prices the cut, gates production on credits, and renders 1080p output from a curated scene library on a Railway worker behind automated delivery checks.
- **Delimar** — bilingual company website for a seafood processor, Next.js, 248 static routes, live at [delimarcr.com](https://delimarcr.com). Also an AI retouching pipeline turning phone photos into 25+ retail-grade 2K packshots, behind an exact-logo QA gate.
- **Luceo Studio** — founded Apr 2026: an AI production toolchain of Claude Code agent skills that chain web research and Remotion rendering. 10+ technical explainer and product films shipped, three sold to paying clients. [luceostudio.com](https://luceostudio.com)
- **[dennis-portfolio](https://github.com/denniswanglabs/dennis-portfolio)** — source of the personal site (Next.js), live at [chienyinwang.vercel.app](https://chienyinwang.vercel.app).

[![Filmo repo](https://img.shields.io/badge/Repo-filmo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/denniswanglabs/filmo)
[![Portfolio repo](https://img.shields.io/badge/Repo-dennis--portfolio-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/denniswanglabs/dennis-portfolio)

---

## Tools

**Thermal and Analysis** — heat transfer and thermal-fluids, finite element analysis, Python (NumPy/SciPy), MATLAB

**Instrumentation and Data Acquisition** — load cells, laser displacement sensors, Zaber stages, Arduino, high-speed video, logging

**CAD** — Inventor, AutoCAD, CadQuery/STEP, Blender for technical renders

**Software and AI Tooling** — TypeScript/React/Next.js, Postgres, Playwright, Remotion; Claude Code agents; NVIDIA NIM, NemoClaw

**Languages** — English (fluent), Spanish (fluent), Chinese (fluent)
