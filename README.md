### Hi, I'm Devang Kachhadiya

Research Fellow in **Applied Machine Learning & Scientific AI** at the **University of Duisburg-Essen (UDE)** (DFG CRC/TRR 196 MARIE, M05) and **M.Sc. Computational Mechanics** graduate. I translate physics, FEM simulations, and noisy experimental sensor data into end-to-end, GPU-accelerated ML pipelines alongside production desktop and systems engineering.

- **Research & Industrial AI** *(private / NDA / pre-publication)*:
  - **Physics-Guided Neural Networks (UDE):** Developed `DRSC-Net` and a differentiable PGNN coupling FFT and HITRAN physics priors with a 1D-CNN in a Python/TensorFlow GPU pipeline (up to 97% magnitude and 94% phase correction at high humidity), plus a climate-controlled TOPTICA THz-TDS demonstrator with Arduino/BME280 sensor acquisition.
  - **Deep Learning FEM Surrogates (FORVIA HELLA):** Converted nonlinear 2D Ansys Maxwell electromagnetic FEM simulations (1,880-simulation dataset) into custom Multi-Head Attention U-Net and Pix2Pix cGAN surrogates, achieving 40-60x faster inference (66-95 ms vs. 4 s) at 94-98% FEM accuracy.
  - **Reduced-Order Modeling (UDE):** Built Julia Autoencoder/VAE reduced-order models for FEM parameter identification with HPC hyperparameter sweeps and ParaView field validation.
- **Public Engineering Portfolio** *(below)*: Self-contained Windows desktop software demonstrating clean modular architecture, hardware/GPU telemetry, DST-safe scheduling, automated xUnit test suites, Docker test containers, GitHub Actions CI/CD, and Inno Setup packaging.

---

### Selected Public Repositories

| Project | Focus | Engineering Highlights |
| :--- | :--- | :--- |
| [**CrossSpace**](https://github.com/devangkachhadiya98/crossspace) | Hardware Telemetry, GPU Compute Stress & Diagnostics | `.NET 9`, WPF, WebView2 (zero-port IPC), SQLite WAL time-series store, Direct3D 11 compute shaders, NVML/WDDM/WMI collectors, 45 xUnit tests, CI/CD & Inno Setup |
| [**LongTimer**](https://github.com/devangkachhadiya98/long-timer) | Long-Horizon Scheduling, Layered Overlays & Trackers | `.NET 8`, WinForms, Win32 `UpdateLayeredWindow` alpha rendering, DST-safe scheduling, atomic XML persistence, 38 xUnit tests + 141 headless UI checks, Docker & CI/CD |
| [**PulseJiggler**](https://github.com/devangkachhadiya98/pulse-jiggler) | Windows Power Management & Input-Hook Utility | `.NET 8`, WinUI 3, Win32 `PowerCreateRequest` & low-level input hooks, closed-loop trajectory math, 52 xUnit tests + Win32 smoke suite, CI/CD & Inno Setup |

---

### Core Technical Stack

- **Programming:** Python (NumPy, SciPy, pandas, OpenCV), Julia, MATLAB, Fortran 90, C# / .NET 8-9
- **ML & Scientific AI:** PyTorch, TensorFlow/Keras, scikit-learn, Physics-Guided ML (PGNN), Surrogate & Reduced-Order Modeling (ROM), 1D-CNN, Attention U-Net, cGAN (Pix2Pix), Autoencoder/VAE
- **Simulation & Signals:** FEM/FEA, Ansys (Maxwell, APDL), Abaqus, ParaView, Signal & Time-Series Processing (FFT/IFFT), Sensor Acquisition (Arduino/BME280)
- **Software & Systems:** WPF, WinUI 3, WinForms, SQLite, Win32 Interop, Git, GitHub Actions (CI/CD & Build Attestations), Docker, xUnit, Inno Setup, HPC/GPU Clusters, Agentic Coding (Claude, Codex, Antigravity)

**Links & Languages:** [LinkedIn](https://de.linkedin.com/in/devang-keshavlal-kachhadiya) · Duisburg, Germany · German (B2 Goethe-Zertifikat) · English (C1)