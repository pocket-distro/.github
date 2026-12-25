# Pocket Models (`pocket-distro`)

**One shared local AI layer for your Mac — free, open source, and built for 16 GB Apple Silicon.**

Open-source local AI apps are great, until you run two or three of them at once. Each app downloads its own copy of Whisper or an LLM, loads its own runtime into memory, and competes for the same unified RAM.

`pocket-distro` fixes that with a shared local model folder, shared speech and LLM engines, and a single shared RAM ceiling — so your Mac's memory and disk aren't duplicated across every app you use.

Website & docs: **[pocket.dhruvbhavsar.in](https://pocket.dhruvbhavsar.in)**

---

## Repositories

| Repository | Purpose | Status |
| :--- | :--- | :--- |
| [`lms-core`](https://github.com/pocket-distro/lms-core) | Local Model Spec core package (shared store, runtime engines, RAM budget) | Active foundation |
| [`web`](https://github.com/pocket-distro/web) | Homepage and documentation for [pocket.dhruvbhavsar.in](https://pocket.dhruvbhavsar.in) | Live |

### Upcoming Adapted Builds

We are adapting three open-source macOS AI apps to share `lms-core` cleanly, with full credit to every upstream author and license:

| Planned Repo | Upstream Project | Upstream License |
| :--- | :--- | :--- |
| `lms-hex-rust` | [`anomalyco/hex`](https://github.com/anomalyco/hex) | MIT |
| `lms-skyfall` | [`PycKamil/skyfall`](https://github.com/PycKamil/skyfall) | MIT |
| `lms-jan` | [`janhq/jan`](https://github.com/janhq/jan) | Apache-2.0 |

Our goal is to keep patches small and clean so upstream projects can adopt `lms-core` natively if they choose.

---

## Before & After Benchmarks First

We measure before and after on real hardware — never guesses or hype.

**Verified early speech-sharing measurements (16 GB Apple Silicon Mac):**
- **Client RAM overhead:** `7 MB`
- **Warm speech latency:** `~160 ms`
- **Concurrency stress test:** `120/120` concurrent clips passed

> **Note:** Full 3-app before/after benchmarks (disk footprint, idle/active unified RAM, and LLM + speech turn-taking across Hex, Skyfall, and Jan) are currently **in progress**.

---

## Project Status

`pocket-distro` is in an **early foundation** stage — **not accepting PRs yet** while the core architecture stabilizes. See [CONTRIBUTING.md](../CONTRIBUTING.md) for details.
