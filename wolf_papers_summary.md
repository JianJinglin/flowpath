# Summary of the 3 Wolf et al. Papers

*Extracted from ChatGPT FlowPath project, which has the original PDFs uploaded.*

---

## 1) Wolf & Stock (2018) — Nonequilibrium Friction Correction for TMD Free Energies

### Full Citation

Steffen Wolf and Gerhard Stock. "Targeted Molecular Dynamics Calculations of Free Energy Profiles Using a Nonequilibrium Friction Correction." *Journal of Chemical Theory and Computation* **2018**, *14*, 6175–6182. DOI: 10.1021/acs.jctc.8b00835.

### Key Methods Used

- **Constraint-based targeted MD (TMD)** with a moving distance constraint to enforce progress along a 1D reaction coordinate x (chosen for the model system: NaCl ion-pair dissociation in water).
- **Thermodynamic goal:** compute the equilibrium free-energy profile ΔG(x) from nonequilibrium pulling trajectories.
- **Physics bridge:** combine (i) Jarzynski (and a second-order cumulant / Gaussian-work approximation) with (ii) a Langevin-theory analysis to express the dissipated work via a position-dependent friction.
- **Practical estimator:** compute a nonequilibrium friction coefficient Γ_NEQ(x) "on-the-fly" from constraint-force fluctuations, enabling accurate ΔG(x) even at high pulling speeds (within a regime where the work distribution remains close to Gaussian).

### Important Equations

1. **Equilibrium PMF from probability along RC** (Eq. 1):
   
   ΔG(x) = −k_B T ln[P(x)/P(x_A)]

2. **Second law inequality for pulling work** (Eq. 2):
   
   W ≥ ΔG

3. **Second-order cumulant expansion (Gaussian-work exactness)** (Eq. 5):
   
   ΔG ≈ ⟨W⟩ − (1/2k_BT)⟨δW²⟩, where δW = W − ⟨W⟩
   
   Implying W_diss = ⟨W⟩ − ΔG is tied to work variance under Gaussianity.

4. **Friction-corrected free energy as work minus dissipated work** (Eq. 6, central relation):
   
   ΔG(x) = ⟨W(x)⟩ − ∫ Γ(x') v_c dx'
   
   Links dissipation to a position-dependent friction Γ(x).

5. **Equilibrium friction from constrained-force autocorrelation** (Eq. 12):
   
   Γ_eq(x) = (1/k_BT) ∫₀^∞ ⟨δf_c(t) δf_c(0)⟩_x dt

6. **Nonequilibrium friction from cumulant/Jarzynski recasting** (Eq. 14): expressed in terms of constraint-force correlations in the pulling ensemble (key idea: use a Gaussian-work/cumulant lens to define an effective Γ_NEQ).

7. **Velocity dependence / breakdown scale** (Eq. 18): phenomenological velocity dependence; interpret a critical velocity tied to solvent reorganization timescales.

### Main Findings / Conclusions

- The friction-correction framework yields accurate ΔG(x) from fast TMD trajectories, even when dissipation is large, provided the Gaussian-work assumption is not badly violated and thermostatting is adequate at high speeds.
- For their NaCl test case, using Γ_NEQ(x) gives excellent free energies up to high pulling velocities (success up to 50 nm/ns, with divergence at even higher speeds).
- They emphasize the **mechanistic interpretability** of the friction profile (e.g., decomposing force correlations into timescales; relating deviations to solvent-shell reorganization).
- They explicitly caution that more complex systems (e.g., ligand unbinding from pockets) may break assumptions due to **hidden RCs / multiple pathways**, leading to non-Gaussian work and overlapping dissipation profiles.

---

## 2) Wolf et al. (2019) — Mean Nonequilibrium Work as a Predictor of k_off (Hsp90 Libraries)

### Full Citation

Steffen Wolf; Marta Amaral; Maryse Lowinski; Francois Vallée; Djordje Musil; Jörn Güldenhaupt; Matthias K. Dreyer; Jörg Bomke; Matthias Frech; Jürgen Schlitter; Klaus Gerwert. "Estimation of Protein–Ligand Unbinding Kinetics Using Non-Equilibrium Targeted Molecular Dynamics Simulations." *Journal of Chemical Information and Modeling* **2019**, *59*, 5135–5147. DOI: 10.1021/acs.jcim.9b00592.

### Key Methods Used

- **Nonequilibrium targeted MD (TMD)** enforced unbinding for ligands bound to Hsp90 N-terminal domain, applied to two compound libraries, with comparison against SPR kinetics and X-ray crystallography data.
- **Primary computed observable:** mean nonequilibrium work ⟨W(x)⟩ as a function of pulling distance x, using ensembles of trajectories (N ~ 30 typical).
- They evaluate predictive power by:
  - Scanning Pearson R² vs pulling distance x
  - Fitting ⟨W⟩ vs k_off relationships
  - ROC-like screening curves / AUC for ranking slow unbinders
- They stratify by **binding mode / protein conformation** (e.g., helix vs loop binders) and examine **protonation states** as a confounder/mechanistic variable.

### Important Equations

1. **Jarzynski equality** (nonequilibrium work → free energy) (Eq. 4):
   
   e^(−βΔG) = ⟨e^(−βW)⟩

2. **Fast-growth estimator for Jarzynski exponential average** (Eq. 5):
   
   ⟨e^(−βW)⟩ ≈ (1/N) Σᵢ e^(−βWᵢ)

3. **Cumulant form separating mean work and dissipation** (Eq. 6):
   
   ΔG = ⟨W⟩ − W_diss

4. **Key postulate for kinetics connection near TS** (Eq. 7):
   
   ΔG‡ ≈ ⟨W⟩ − W_diss

5. **Eyring/Kramers-like mapping to k_off and resulting linear relation** (Eq. 8):
   
   β⟨W⟩ = −ln k_off + C
   
   where C collects prefactor/friction/dissipation terms (treated approximately as constant in some fits).

### Main Findings / Conclusions

- **Main practical result:** across Hsp90 compound sets, mean nonequilibrium work ⟨W⟩ from enforced unbinding trajectories is a promising predictor for slowly unbinding compounds (i.e., smaller k_off).
- Predictive power depends strongly on:
  - **Pulling distance x** (maximal R² appears after the TS region)
  - **Compound subset / binding mode stratification**
  - **Protonation state handling**, which can change correlations and AUC ranking performance
- **Mechanistic interpretation:** nonbonded interactions (electrostatics / vdW) and ligand conformational changes along the path can modulate residence time; electrostatics can have dual effects (locking the ligand vs facilitating a contracted escape state).
- **Caveats / failure modes** spelled out clearly:
  - Biased runs must start from a representative equilibrium ensemble (Jarzynski premise)
  - Overly flexible proteins / complex pathways (e.g., multiple intermediate sites) can break the relationship
  - Force-field/protonation/charge assignment errors can materially affect outcomes

---

## 3) Wolf (2023) — Perspective on Biased-MD Kinetics + Coarse-Grained (ΔG, Γ) Dynamics

### Full Citation

Steffen Wolf. "Predicting Protein–Ligand Binding and Unbinding Kinetics with Biased MD Simulations and Coarse-Graining of Dynamics: Current State and Challenges." *Journal of Chemical Information and Modeling* **2023**, *63*, 2902–2910. DOI: 10.1021/acs.jcim.3c00151.

### Key Methods / Scope (Perspective Article)

This article is a **field-level synthesis** rather than a single new benchmark. It:

- Summarizes theory for coarse-graining kinetics onto a CV x
- Reviews biased-MD families for predicting rates (absolute vs relative/ranking)
- Highlights **dissipation-corrected targeted MD + Langevin coarse-graining** as the author's approach
- Enumerates current challenges (pathway problem, friction estimation, TS accuracy, benchmarking gaps)

### Important Equations / Theoretical Backbone

1. **Markovian Langevin dynamics along a CV** (Eq. 1): coarse-grained (Markovian) Langevin equation along x, under time-scale separation assumptions. Key structural elements:
   - A free-energy gradient term dG/dx
   - A friction term (position-dependent)
   - Thermal noise consistent with fluctuation–dissipation

2. **Workflow emphasis: ΔG(x) + Γ(x) → kinetics:** They explicitly connect biased MD to extracting free energy and friction profiles and then running Langevin simulations as a coarse-grained kinetics engine.

3. **Empirical/ranking approaches vs absolute-rate approaches:** Several methods rank compounds via biased unbinding metrics (e.g., required work/potential) at much lower cost, but converting biased rates to unbiased rates is not generally established; these can still be valuable for screening libraries (analogy to docking vs absolute free energies).

### Main Findings / Conclusions (Perspective Takeaways)

- **Core message:** Kinetics prediction is harder than free energies because it requires (i) the correct pathway(s), (ii) high accuracy in barrier heights, and (iii) realistic friction/dynamics under coarse-graining; computational costs for absolute rates remain high in practice.
- **Positioning of approaches:**
  - "Absolute" approaches (explicitly compute k) are powerful but expensive
  - "Empirical" biased approaches (work-/potential-based ranking) are orders of magnitude cheaper and currently more practical for compound-series comparison, but are system- and scaffold-dependent
- **Friction is the hard part:** while ΔG(x) estimation is comparatively mature, estimating Γ(x) reliably is much more difficult and is central to turning free-energy landscapes into rates.
- **Benchmarking challenge:** the field lacks broadly agreed procedural standards and benchmark sets; the Perspective argues this is a major impediment to progress and highlights the need for better reference datasets.
