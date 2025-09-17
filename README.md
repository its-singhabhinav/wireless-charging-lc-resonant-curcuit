# Wireless Charging LC Resonant Circuit — Electric Vehicle Technology (EEE633)

> Simulation & documentation of a **series–series compensated inductive power transfer (IPT)** system for EV wireless charging (≈100 kHz). This repository collects the report PDF, schematic/waveform images, and reproducible simulation notes so others can study or extend the model.

---

## 🔎 Overview

The system uses primary and secondary **LC tanks** tuned to the same resonant frequency and coupled magnetically (transformer model). The secondary AC is **full‑bridge rectified** and filtered to provide DC to a battery‑equivalent load. Waveforms demonstrate resonance, coupling and the effect of load changes (e.g., 5 Ω → 2.5 Ω).

**Resonance:** \( f_0 = \frac{1}{2\pi\sqrt{LC}} \)

---

## 🗂️ Repository Structure

```
wireless-charging-lc-resonant/
├─ docs/                     # GitHub Pages site (Markdown)
│  └─ index.md               # Copy of this README for the site
├─ sim/                      # LTspice / PSpice / Multisim files (optional)
│  ├─ ltspice/               # .asc, .asy, .net
│  └─ pspice/                # .dsn, .opj
├─ images/                   # Schematics & waveforms for docs
├─ report/
│  └─ EVT_Project.pdf        # Course report PDF
├─ LICENSE
└─ README.md
```

---

## ▶️ Reproducing the Simulation

Use any SPICE-compatible tool (**LTspice / PSpice / Multisim / PSIM**).

1. **Transformer model:** primary `L1`, secondary `L2`, coupling `K L1 L2 k` (start `k = 0.85…0.98`). Set turns ratio as needed.
2. **Tune tanks:** choose `Cp`, `Cs` so both sides resonate at ~100 kHz (use formula above).
3. **Drive primary:** sinusoidal source at `f0`; probe `Ipri`, `V_Cp`.
4. **Rectify & filter:** full‑bridge diodes → `Co` → `Ro` (battery equivalent).
5. **Transient run:** long enough for the DC node to settle.
6. **Load sweep:** compare `Ro = 5 Ω` vs `2.5 Ω`; expect higher current and a slower voltage rise at 2.5 Ω.

**Waveforms to capture**
- `Ipri`, `Isec` (sinusoidal at resonance)  
- `V_Cp`, `V_Cs` (large oscillations at `f0`)  
- `Vout` and `I(Ro)` (charging behaviour)

---

## ✅ How to Use This Repo

1. Put your **report** at `report/EVT_Project.pdf`.
2. Add **schematic/waveform images** under `images/`.
3. (Optional) Add raw **simulator files** under `sim/`.
4. Update this README with **actual component values** you used.

```bash
git add .
git commit -m "Add EV wireless charging LC resonant project (report, images, notes)"
git push
```

---

## 🌐 Publish Docs with GitHub Pages

1. Create `docs/index.md` and paste the Overview + Simulation steps (or simply copy this README):
   ```bash
   mkdir -p docs
   cp README.md docs/index.md
   git add docs/index.md
   git commit -m "Publish docs site"
   git push
   ```
2. On GitHub: **Settings → Pages → Build and deployment**  
   **Source:** *Deploy from a branch* · **Branch:** `main` · **Folder:** `/docs` → **Save`**  
3. Your site will be live at: `https://<your-username>.github.io/<repo-name>/`

---

## ⬆️ Uploading Files (quick options)

### A) Web (no tools)
- Open your repo → **Add file ▾ → Upload files** → drag‑drop folders like `report/`, `images/`, `sim/` → **Commit changes**.  
- Browser uploads fail above **100 MB**.

### B) Command line (recommended for many/binary files)
```bash
# in your project folder
git init
git lfs install
git lfs track "*.opj" "*.dsn" "*.asc" "*.bmp" "*.png" "*.bin"
git add .gitattributes .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

---

## 📄 License & Acknowledgements

- Add a license (MIT recommended for docs/sims).  
- Acknowledge your department/institution and course (EVT / EEE633).

---

## 📬 Contact

For clarifications or collaboration, open an **Issue** in this repository.
