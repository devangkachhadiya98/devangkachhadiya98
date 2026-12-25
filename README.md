# Devang Keshavlal Kachhadiya

**Computational Mechanics · ML & Physics-Guided AI · Simulation**

M.Sc. Computational Mechanics focused on Applied ML & Scientific AI at the **University of Duisburg-Essen (DFG-SFB/TRR 196 MARIE, M05)**. I develop and validate ML models in Python from simulation or experimental measurement datasets all the way to tested, installable software packages.

[LinkedIn](https://de.linkedin.com/in/devang-keshavlal-kachhadiya) · Duisburg, Germany · German (B2 Goethe-Zertifikat) · English (C1)

---

### End-to-End Engineering Workflow

```mermaid
flowchart LR
    Data["Simulation & Lab Sensors<br/>Ansys FEM · THz-TDS · BME280"] --> Model["Physics-Guided ML & Surrogates<br/>PGNN · Attention U-Net · cGAN · VAE"]
    Model --> Eval["Rigorous Validation<br/>Held-Out OOD · Uncertainty · Convergence"]
    Eval --> Ship["Tested Software Delivery<br/>CLI / Desktop · CI/CD · Docker"]
```

---

### Applied ML & Simulation Highlights *(Private / NDA / Pre-Publication)*

| Domain & Role | Problem & Architecture | Verified Impact |
| :--- | :--- | :--- |
| **Physics-Guided Neural Network (PGNN)**<br/>*Researcher · University of Duisburg-Essen (2026-Present)* | Corrects water-vapor artifacts in Terahertz (THz-TDS) measurements. Built as a GPU-accelerated Python/TensorFlow installable CLI package with automated tests, reproducible evaluation reports, and an Arduino/BME280 live dashboard + data logger on a TOPTICA TeraFlash setup. | Validated on a held-out 4-mm polystyrene sample: **up to 96.3% lower magnitude error and 93.5% lower phase error**, with dry reference spectra unchanged. |
| **Deep Learning FEM Surrogates**<br/>*M.Sc. Thesis (Grade 1.3) · FORVIA HELLA E-LAB* | Replaced nonlinear 2D Ansys Maxwell electromagnetic FEM simulations with a two-stage Multi-Head Attention U-Net and Pix2Pix cGAN (custom layers, Mish/Swish, hybrid losses) trained on 1,880 automated FEM runs. | **40-60x faster inference** (66-95 ms vs. 4 s) while preserving **94-98% FEM accuracy** for virtual variant studies. |
| **Reduced-Order Modeling (ROM)**<br/>*Research Assistant · UDE Structural Statics & Dynamics* | Built Julia Autoencoder/VAE reduced-order models for FEM parameter identification, paired with automated HPC hyperparameter sweeps, ParaView field evaluation, and analytical vs. numerical derivative checks. | Documented accuracy and convergence benchmarks across cluster runs. |

---

### Public Software Repositories

<table>
  <tr>
    <td valign="top">
      <a href="https://github.com/devangkachhadiya98/surroguard">
        <img src="https://raw.githubusercontent.com/devangkachhadiya98/surroguard/main/reports/figures/example_far_ood_fallback.png" alt="SurroGuard Far-OOD Fallback Verification" />
      </a>
      <p><strong><a href="https://github.com/devangkachhadiya98/surroguard">SurroGuard</a></strong> <em>(Featured Scientific ML Project)</em><br/>
      Risk-gated neural PDE surrogate serving with zero-label discrete PDE residual, 3-seed U-Net ensemble UQ, split conformal error bounds, automatic exact SciPy sparse fallback, and SQLite OOD capture queue.</p>
      <p><strong>Highlights:</strong> 2nd-order MMS solver (<code>2.0007</code>, <code>2.0002</code>) · Hard-BC ONNX ensemble (val Rel L2 <code>0.0193</code>, parity <code>3.58e-07</code>) · Jacobi residual Spearman <code>0.956</code> · ID fallback <code>15.0%</code> at <code>96.0%</code> coverage &amp; <code>0.00%</code> Far-OOD SLA violations across all tolerances · <code>16.21x</code> GPU / <code>3.99x</code> CPU speedup at <code>256x256</code>.</p>
      <p><code>Python</code> · <code>PyTorch</code> · <code>ONNX Runtime</code> · <code>SciPy</code> · <code>Split Conformal</code> · <code>FastAPI</code> · <code>Streamlit</code> · <code>Docker</code><br/>
      15 Pytest + MMS checks · CI/CD · MIT</p>
      <p><a href="https://github.com/devangkachhadiya98/surroguard">Code</a> · <a href="https://github.com/devangkachhadiya98/surroguard/blob/main/docs/architecture.md">Architecture</a> · <a href="https://github.com/devangkachhadiya98/surroguard/blob/main/docs/model_card.md">Model Card</a> · <a href="https://github.com/devangkachhadiya98/surroguard/blob/main/docs/results.md">Results</a> · <a href="https://github.com/devangkachhadiya98/surroguard/releases/tag/v0.2.0">v0.2.0 Release</a></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/devangkachhadiya98/crossspace">
        <img src="https://raw.githubusercontent.com/devangkachhadiya98/crossspace/main/docs/screenshots/hero-showcase.png" alt="CrossSpace Hardware Telemetry Dashboard" />
      </a>
      <p><strong><a href="https://github.com/devangkachhadiya98/crossspace">CrossSpace</a></strong><br/>
      Offline-first hardware telemetry, GPU compute stress lab & thermal analytics suite.</p>
      <p><code>.NET 9</code> · <code>WPF</code> · <code>WebView2</code> · <code>SQLite WAL</code> · <code>D3D11</code><br/>
      69 xUnit tests · CI/CD · Inno Setup</p>
      <p><a href="https://github.com/devangkachhadiya98/crossspace">Code</a> · <a href="https://github.com/devangkachhadiya98/crossspace/blob/main/docs/ARCHITECTURE.md">Architecture</a> · <a href="https://github.com/devangkachhadiya98/crossspace/releases/tag/v1.0.1">v1.0.1 Release</a></p>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/devangkachhadiya98/long-timer">
        <img src="https://raw.githubusercontent.com/devangkachhadiya98/long-timer/main/docs/screenshots/hero-showcase.png" alt="LongTimer Desktop Studio and Overlays" />
      </a>
      <p><strong><a href="https://github.com/devangkachhadiya98/long-timer">LongTimer</a></strong><br/>
      Long-horizon countdowns, DST-safe recurring schedules, alpha overlays & trackers.</p>
      <p><code>.NET 8</code> · <code>WinForms</code> · <code>Win32 Alpha</code> · <code>Docker</code><br/>
      38 xUnit + 141 UI checks · CI/CD</p>
      <p><a href="https://github.com/devangkachhadiya98/long-timer">Code</a> · <a href="https://github.com/devangkachhadiya98/long-timer/blob/main/docs/ARCHITECTURE.md">Architecture</a> · <a href="https://github.com/devangkachhadiya98/long-timer/releases/tag/v1.0.0">v1.0.0 Release</a></p>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/devangkachhadiya98/pulse-jiggler">
        <img src="https://raw.githubusercontent.com/devangkachhadiya98/pulse-jiggler/main/docs/screenshots/hero-showcase.png" alt="PulseJiggler WinUI 3 Studio" />
      </a>
      <p><strong><a href="https://github.com/devangkachhadiya98/pulse-jiggler">PulseJiggler</a></strong><br/>
      Windows power-request manager, closed-loop pointer trajectories & weekly scheduler.</p>
      <p><code>.NET 8</code> · <code>WinUI 3</code> · <code>Win32 Hooks</code> · <code>xUnit</code><br/>
      52 xUnit + Win32 smoke · CI/CD</p>
      <p><a href="https://github.com/devangkachhadiya98/pulse-jiggler">Code</a> · <a href="https://github.com/devangkachhadiya98/pulse-jiggler/blob/main/docs/ARCHITECTURE.md">Architecture</a> · <a href="https://github.com/devangkachhadiya98/pulse-jiggler/releases/tag/v1.0.0">v1.0.0 Release</a></p>
    </td>
  </tr>
</table>

---

### Technical Stack

| Area | Tools & Methods |
| :--- | :--- |
| **Programming** | Python (NumPy, SciPy, pandas, OpenCV), Julia, MATLAB, Fortran 90, C# (.NET 8/9) |
| **ML & Scientific AI** | TensorFlow/Keras, PyTorch, ONNX Runtime, scikit-learn, Physics-Guided Neural Networks (PGNN), Surrogate Modeling, Reduced-Order Modeling (ROM), 1D-CNN, Attention U-Net, Pix2Pix cGAN, Autoencoder/VAE |
| **Validation & HPC** | Split Conformal Prediction, Model Selection, Hyperparameter Optimization, Stratified Cross-Validation, Convergence & Error Analysis, Uncertainty Estimation, GPU Training on HPC Clusters |
| **Simulation & Measurement** | FEM/FEA, Ansys Maxwell, Ansys APDL, Abaqus, ParaView, Time-Series & FFT/IFFT Signal Processing, THz-TDS, Arduino / BME280 |
| **Software & Delivery** | Git, GitHub Actions (CI/CD & Build Attestations), Docker, FastAPI, Streamlit, Prometheus, Conda, xUnit, WPF / WinUI 3 / WinForms, SQLite, Win32 Interop, Inno Setup, LaTeX, Agentic Coding (Claude, Codex, Antigravity) |
