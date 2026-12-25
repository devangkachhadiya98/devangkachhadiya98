### Devang Keshavlal Kachhadiya

**Applied ML & Scientific AI · Computational Mechanics · Duisburg, Germany**

Researcher at the University of Duisburg-Essen (DFG-SFB/TRR 196 MARIE). I build physics-guided machine learning models, numerical surrogates, and tested software systems in Python, Julia, and C#.

[LinkedIn](https://de.linkedin.com/in/devang-keshavlal-kachhadiya) · German (B2) · English (C1)

---

### Featured Project: SurroGuard

[![SurroGuard Streamlit Cockpit](https://raw.githubusercontent.com/devangkachhadiya98/surroguard/main/reports/figures/streamlit_cockpit.png)](https://github.com/devangkachhadiya98/surroguard)

Risk-gated neural PDE surrogate serving with a monotone zero-label conformal gate (`r_jac`, `uq_rel`, `Ridge(positive=True)`), hard Dirichlet BCs, automatic exact SciPy fallback, and SQLite OOD capture queue.

`val Rel L2 0.0193` · `Jacobi residual Spearman 0.956` · `15.0% ID fallback at 96.0% coverage` · `0.00% Far-OOD violations` · `16.2x GPU / 4.0x CPU at 256x256`

[Repository](https://github.com/devangkachhadiya98/surroguard) · [Release v0.2.0](https://github.com/devangkachhadiya98/surroguard/releases/tag/v0.2.0) · [Architecture](https://github.com/devangkachhadiya98/surroguard/blob/main/docs/architecture.md) · [Benchmarks](https://github.com/devangkachhadiya98/surroguard/blob/main/docs/results.md)

---

### Public Projects

| Project | Focus | Stack | Latest |
| :--- | :--- | :--- | :--- |
| **[SurroGuard](https://github.com/devangkachhadiya98/surroguard)** | Risk-gated neural PDE surrogate serving with monotone conformal fallback | Python, PyTorch, ONNX, FastAPI | [v0.2.0](https://github.com/devangkachhadiya98/surroguard/releases/tag/v0.2.0) |
| **[CrossSpace](https://github.com/devangkachhadiya98/crossspace)** | Offline Windows hardware telemetry, GPU compute stress lab & thermal analytics | C#, .NET 9, WPF, WebView2, SQLite | [v1.0.1](https://github.com/devangkachhadiya98/crossspace/releases/tag/v1.0.1) |
| **[PulseJiggler](https://github.com/devangkachhadiya98/pulse-jiggler)** | WinUI 3 power-request manager, closed-loop pointer motion & scheduler | C#, .NET 8, WinUI 3, Win32 | [v1.0.0](https://github.com/devangkachhadiya98/pulse-jiggler/releases/tag/v1.0.0) |
| **[LongTimer](https://github.com/devangkachhadiya98/long-timer)** | Long-horizon countdowns, DST-safe schedules, alpha overlays & trackers | C#, .NET 8, WinForms, Win32 | [v1.0.0](https://github.com/devangkachhadiya98/long-timer/releases/tag/v1.0.0) |

---

### Applied ML & Simulation Research *(Private / Academic)*

- **THz-TDS Physics-Guided Neural Network (UDE, 2026-Present):** GPU-accelerated Python/TensorFlow CLI and Arduino/BME280 logger correcting water-vapor artifacts; **up to 96.3% lower magnitude error and 93.5% lower phase error** on held-out 4-mm polystyrene.
- **Deep Learning FEM Surrogates (FORVIA HELLA, M.Sc. Thesis 1.3):** Two-stage Attention U-Net and Pix2Pix cGAN trained on 1,880 Ansys Maxwell runs; **40-60x faster inference** (66-95 ms vs. 4 s) at **94-98% FEM accuracy**.
- **Reduced-Order Modeling for Structural FEM (UDE Research Assistant):** Julia Autoencoder/VAE surrogates for parameter identification with HPC sweeps and analytical derivative checks.

---

### Core Stack

- **Scientific ML & Simulation:** Python (PyTorch, TensorFlow, ONNX Runtime, SciPy, scikit-learn), Julia, MATLAB, Fortran 90, Ansys Maxwell/APDL, Abaqus, ParaView
- **Systems & Desktop:** C# (.NET 8/9), WPF, WinUI 3, WinForms, WebView2, SQLite WAL, Win32 Interop, FastAPI, Streamlit, Prometheus
- **Engineering & Delivery:** Git, GitHub Actions (CI/CD & Attestations), Docker, Pytest, xUnit, Inno Setup, LaTeX
