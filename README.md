<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="Yoshi Hyoda - Founder at WorldFlux" src="./assets/hero-dark.svg" width="100%">
</picture>

Building [WorldFlux](https://worldflux.ai) full-time in the Bay Area: offline regression CI for ROS 2 logs (`.mcap`, `.db3`, `.bag`) and LeRobot datasets (`.parquet`). Teams run diffs inside GitHub Actions to catch timestamp gaps and behavior regressions without uploading logs anywhere.

### Shipped

| Project | What it does | Link |
|---|---|---|
| `worldflux-cli` (`v2.6.0`) | Pure-Python offline log auditor and PR diff CLI (Apache-2.0, zero required runtime deps) | [PyPI](https://pypi.org/project/worldflux-cli/) |
| `safety-gate-action` (`@v1`) | GitHub Action CI gate wrapping `worldflux-cli` | [GitHub](https://github.com/worldflux/safety-gate-action) |
| `worldflux.ai/audit` | Client-side browser inspector sharing bit-for-bit CLI SHA-256 digests | [Live](https://worldflux.ai/audit) |
| `WorldFlux/demo` | Live CLI inspection on public LeRobot datasets | [HF Space](https://huggingface.co/spaces/WorldFlux/demo) |

### Quickstart

```bash
pip install worldflux-cli
wflux quickstart --demo --format text
wflux diff ./main.mcap ./pr.mcap --fail-on regression-or-incomparable
```

### Background

- **WorldFlux**: Founder (Dec 2024 - present, Bay Area)
- **JPYC**: Software Engineer (GCP workflow automation, Solidity, Rust/Solana, TypeScript)
- **JDSC**: Software Engineer (Go, TypeScript, Python production systems) · Keio University (B.A. 2022)

---

[worldflux.ai](https://worldflux.ai) · [PyPI](https://pypi.org/project/worldflux-cli/) · [Hugging Face](https://huggingface.co/WorldFlux) · [X](https://x.com/yoshi_flux) · [LinkedIn](https://www.linkedin.com/in/yoshi-hyoda) · [Calendly](https://calendly.com/yoshihyoda/yoshitaka-30min-meeting)
