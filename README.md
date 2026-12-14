<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anshs527/anshs527/main/assets/field-notes-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/anshs527/anshs527/main/assets/field-notes-light.svg">
  <img alt="Ansh Shah, Math and Computer Science at UIUC, with a bear in a little woodland scene" src="https://raw.githubusercontent.com/anshs527/anshs527/main/assets/field-notes-light.svg" width="100%">
</picture>

I'm a Math & CS student at UIUC. I like building software, learning how things work, and making things that are useful. This is where I keep a few projects I'm proud of.

[Website](https://anshs.me) · [LinkedIn](https://linkedin.com/in/anshs527) · [Email](mailto:anshks2@illinois.edu)

## Lately

I've been working on a low-latency trading project in C++20 using Aeron and SBE. I'm also interested in applied ML, backend development, and the parts of software that make things reliable.

## Projects

**[group-02-aeron](https://github.com/anshs527/group-02-aeron)** [![CI](https://github.com/anshs527/group-02-aeron/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anshs527/group-02-aeron/actions/workflows/ci.yml)  
A C++20 electronic trading system with two trading clients, a gateway, matching engine, and market data over Aeron IPC. I've worked on order routing, market data publishing, and failure testing. CI checks Debug, Release, and ASan builds plus unit and native-driver IPC integration tests. The project does not publish performance benchmarks yet.

`C++20` · `Aeron` · `SBE`

**[rf-modulation-classifier](https://github.com/anshs527/rf-modulation-classifier)** [![CI](https://github.com/anshs527/rf-modulation-classifier/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/anshs527/rf-modulation-classifier/actions/workflows/ci.yml)  
A CNN that classifies 24 radio modulation types from raw IQ samples, with a C++ ONNX inference pipeline. It reaches about 92% accuracy above +10 dB SNR, with 775 μs mean latency, 1.7 ms p99 latency, and roughly 1,290 inferences per second in the documented Release benchmark.

`PyTorch` · `C++` · `ONNX Runtime`

**[stripe-hackathon](https://github.com/anshs527/stripe-hackathon)** [![CI](https://github.com/anshs527/stripe-hackathon/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anshs527/stripe-hackathon/actions/workflows/ci.yml)  
A fundraising app built with Stripe Connect. It handles payment flows, webhook settlement, and refunds. CI runs the test suite and production build without using live Stripe credentials. Our team placed 2nd in the hackathon.

`Next.js` · `TypeScript` · `Stripe Connect`

**[portfolio](https://github.com/anshs527/portfolio)** [![CI](https://github.com/anshs527/portfolio/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anshs527/portfolio/actions/workflows/ci.yml)  
My personal website, with a few more details about my projects and what I've been working on. CI runs ESLint and a production build.

`Next.js` · `React` · `TypeScript`

## A few project numbers

| Project | Measurement | Result |
|:--|:--|--:|
| RF classifier | Accuracy above +10 dB SNR | **~92%** |
| RF classifier | Mean / p50 / p99 inference latency | **775 / 725 / ~1,700 μs** |
| RF classifier | Throughput | **~1,290 inferences/s** |
| RF classifier | PyTorch / ONNX exact prediction parity | **1,000 / 1,000** |
| Aeron exchange | Replies verified in integration test | **513** |
| Stripe Fundraisers | Hackathon placement | **2nd** |

RF measurements are from the documented CPU Release benchmark. Aeron currently reports correctness tests, not performance benchmarks.

## GitHub activity

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=anshs527&show_icons=true&include_all_commits=true&hide_rank=true&bg_color=1F2D23&title_color=A8BE8B&text_color=C1C8B8&icon_color=D7AC7B&border_color=465747&custom_title=GitHub%20activity">
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=anshs527&show_icons=true&include_all_commits=true&hide_rank=true&bg_color=F4F1E8&title_color=496B4D&text_color=667363&icon_color=966C45&border_color=DCDCCF&custom_title=GitHub%20activity">
  <img src="https://github-readme-stats.vercel.app/api?username=anshs527&show_icons=true&include_all_commits=true&hide_rank=true&bg_color=F4F1E8&title_color=496B4D&text_color=667363&icon_color=966C45&border_color=DCDCCF&custom_title=GitHub%20activity" alt="GitHub activity statistics for Ansh Shah" width="49%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=anshs527&layout=normal&langs_count=6&card_width=420&bg_color=1F2D23&title_color=A8BE8B&text_color=C1C8B8&border_color=465747&custom_title=Languages%20across%20my%20repos">
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=anshs527&layout=normal&langs_count=6&card_width=420&bg_color=F4F1E8&title_color=496B4D&text_color=667363&border_color=DCDCCF&custom_title=Languages%20across%20my%20repos">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=anshs527&layout=normal&langs_count=6&card_width=420&bg_color=F4F1E8&title_color=496B4D&text_color=667363&border_color=DCDCCF&custom_title=Languages%20across%20my%20repos" alt="Most used programming languages across Ansh Shah's repositories" width="49%">
</picture>
</p>

## Tools I use

C++ · Python · TypeScript · Java · SQL · React · FastAPI · PostgreSQL · PyTorch · Linux

---

Thanks for stopping by. Feel free to say hi.
