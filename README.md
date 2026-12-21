<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/masthead-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/masthead-light.svg">
  <img alt="Yoshi Hyoda - Offline CI for robots and physical AI" src="./assets/masthead-dark.svg" width="100%">
</picture>

<br>

I build deterministic verification tools at [WorldFlux](https://worldflux.ai) so robotics teams can diff ROS 2 logs (`.mcap`, `.db3`, `.bag`) and LeRobot datasets (`.parquet`) inside GitHub Actions without sending telemetry to the cloud.

- [**worldflux-cli**](https://pypi.org/project/worldflux-cli/) (`v2.6.0`) - pure-Python offline log auditor and PR diff CLI (Apache-2.0, zero required runtime deps)
- [**safety-gate-action**](https://github.com/worldflux/safety-gate-action) (`@v1`) - GitHub Action CI gate wrapping `worldflux-cli`
- [**worldflux.ai/audit**](https://worldflux.ai/audit) - client-side browser inspector sharing bit-for-bit CLI SHA-256 digests
- [**WorldFlux/demo**](https://huggingface.co/spaces/WorldFlux/demo) - live CLI inspection Space on public LeRobot datasets

```sh
pip install worldflux-cli
wflux quickstart --demo --format text
```

Previously software engineer at **JPYC** (GCP automation, Solidity, Rust) and **JDSC** (Go, TypeScript, Python) while studying at Keio University. Moved from Tokyo to the Bay Area in late 2024.

<sub>[worldflux.ai](https://worldflux.ai) &nbsp;·&nbsp; [pypi](https://pypi.org/project/worldflux-cli/) &nbsp;·&nbsp; [huggingface](https://huggingface.co/WorldFlux) &nbsp;·&nbsp; [x](https://x.com/yoshi_flux) &nbsp;·&nbsp; [linkedin](https://www.linkedin.com/in/yoshi-hyoda) &nbsp;·&nbsp; [calendly](https://calendly.com/yoshihyoda/yoshitaka-30min-meeting)</sub>
