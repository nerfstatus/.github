# NerfStatus

<div align="center">
  <img src="https://github.com/nerfstatus/assets/blob/main/branding/nerfstatus_eclipse_logo.png" alt="The Solar Eclipse" width="128">
  <br>
  <b>Scientific LLM Degradation Detection</b>
</div>

---

## 🔭 The Problem

**Models rot.** Quantization errors, silent degradation, and "drift" can destroy your AI product's reliability overnight. You need a smoke detector.

**NerfStatus** is the a scientifically grounded suite of probes to detect when a model is losing its edge.

---

## 📦 The Toolkit

| Component | Description |
| :--- | :--- |
| **[nerfprobe](https://github.com/nerfstatus/nerfprobe)** | **The Python Library**. `pip install nerfprobe`. 17 research-backed instruments (Math, Code, JSON, Style, Fact). |
| **[nerfstatus-core](https://github.com/nerfstatus/nerfstatus-core)** | **Shared Logic**. Core scoring algorithms and probe definitions. |
| **[hf-space](https://huggingface.co/spaces/skew202/nerfstatus-hf-monitor)** | **HuggingFace NerfStatus**. Inference Quality Monitor. |

---

## 🔬 Methodology

We don't just use vibes. We use **Instruments**:
- **Math Probe**: arithmetic consistency.
- **JSON Probe**: syntax validity under stress.
- **Fingerprint Probe**: detecting model identity masquerading.
- **Timing Probe**: latency and token generation diagnostics.

---

## 🔗 Connect

- **Live Dashboard**: [nerfstatus.com](https://nerfstatus.com)
- **Maintainer**: [@skew202](https://github.com/skew202) (Stefan Wiest)
