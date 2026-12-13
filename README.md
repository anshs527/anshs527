<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anshs527/anshs527/main/assets/signal-path-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/anshs527/anshs527/main/assets/signal-path-light.svg">
  <img alt="Ansh Shah | Systems, performance, applied ML" src="https://raw.githubusercontent.com/anshs527/anshs527/main/assets/signal-path-light.svg" width="100%">
</picture>

I'm a Mathematics & Computer Science student at UIUC. I like building software where performance and reliability can be measured, from low-latency systems to machine learning inference.

[LinkedIn](https://linkedin.com/in/anshs527) · [Email](mailto:anshks2@illinois.edu) · [Portfolio](https://github.com/anshs527/portfolio)

## What I'm working on

A C++20 electronic trading testbed using Aeron IPC and SBE. The local exchange path connects two trading clients through a gateway and matching engine. I'm now working toward cloud experiments and telemetry-driven configuration tuning.

## Projects

**[Autonomous Low-Latency Trading Infrastructure](https://github.com/anshs527/group-02-aeron)**

Integrated two C++20 trading clients with a simulated exchange over Aeron IPC, routing orders through a gateway and matching engine. Added sequenced order-book updates and snapshots using SBE, plus native-driver failure tests that trigger publication backpressure and verify all 513 replies.

`C++20` · `Aeron IPC` · `SBE` · `CMake`

**[RF Modulation Classifier](https://github.com/anshs527/rf-modulation-classifier)**

Trained a 2.2M-parameter CNN to classify 24 radio modulation types, reaching 92% held-out accuracy above +10 dB SNR. Exported it to ONNX and built a C++ inference pipeline: 1,000 CPU predictions averaged 775 μs (1.7 ms p99), with every predicted class matching PyTorch.

`PyTorch` · `ONNX Runtime` · `C++`

**[Stripe Fundraisers](https://github.com/anshs527/stripe-hackathon)**

Placed 2nd at the Stripe Hackathon with a Stripe Connect prototype for merchant-funded donations and customer round-ups. Implemented idempotent webhook settlement and full-refund transfer reversals, then tested cent-exact allocation across 896 input combinations and six settlement scenarios.

`TypeScript` · `Next.js` · `Stripe Connect` · `Prisma`

**[Portfolio](https://github.com/anshs527/portfolio)**

My personal site, built with Next.js. It has project write-ups, a resume page, and light and dark themes.

`Next.js` · `React` · `TypeScript` · `Tailwind CSS`

## Tools

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" alt="C++" width="28" height="28">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" width="28" height="28">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" alt="Linux" width="28" height="28">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" alt="TypeScript" width="28" height="28">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" alt="React" width="28" height="28">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pytorch/pytorch-original.svg" alt="PyTorch" width="28" height="28">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" width="28" height="28">
</p>

- **Systems:** C++20, Linux, CMake, Aeron, SBE
- **Backend:** Python, FastAPI, PostgreSQL
- **Machine learning:** PyTorch, ONNX Runtime
- **Web:** TypeScript, React, Next.js

---

[GitHub](https://github.com/anshs527) · [LinkedIn](https://linkedin.com/in/anshs527)
