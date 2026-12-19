# Parametric Pair Bonding (PPB)

**Quantum-controlled bond activation by instability-band engineering**

Steered from: C. Lin, *Gravitational Parametric Instability: A Dynamical Route towards Quantum Gravity*, arXiv:2612.28316 (2026).

A coherently driven pump mode parametrically amplifies coupled bond vibrations inside a **mass-dependent instability band**, converting one pump quantum into a **phase-locked excitation pair shared across two bonds** (Manley–Rowe stoichiometry), while the pump/bath stays cold. The transient excitation pair is the "pair bond" — neither a shared electron pair nor single-mode heating.

## Quick results (validated here)

- **Isotope tongue:** same pump amplifies C–H (+0.0275 ω₀) and leaves C–D stable (−0.0025 ω₀); band shifts as 1/√μ.
- **Pair generation:** fitted growth 0.0422 (theory 0.045); envelope correlation 0.992; E₂/E₁ = 1.254 vs Manley–Rowe 1.250.
- **Quantum (vacuum → entangled pairs):** Lindblad model, entanglement entropy ≈0.87 nats (on-tongue) vs ≈0.18 (off-tongue); two-mode squeezing to 0.45 (vacuum = 1.0); n₂/n₁ = 1.002.

## Repository map

| File | What it is |
|---|---|
| `PPB_CONCEPT_NOTE.md` | 1-page concept note for collaborators/funders |
| `PARAMETRIC_PAIR_BONDING_PROPOSAL.md` | Full proposal + literature-verification (prior-art delta) |
| `STM_VIBRATIONAL_LITHOGRAPHY_VALIDATION_PLAN.md` | Gate 0–3 experimental plan (H/Si hydrogen-resist platform) |
| `parametric_pair_bonding_demo.py` | Classical tongue / isotope / pair demo → Figs. 1–3 |
| `parametric_pair_bonding_quantum.py` | Quantum Lindblad model from vacuum → Fig. 4 |
| `diagnose_ppb_quantum.py` | Validation log (null test λ=0 stays vacuum) |
| `ppb_fig1_tongue.png` … `ppb_fig4_quantum.png` | Figures |
| `EMAIL_TO_CHUNSHAN_LIN.md`, `FIRST_WAVE_EMAILS.md` | Ready-to-send outreach drafts |
| `PPB_CONTACTS.md` | Verified public collaborator/funder contacts |

## Run it

```bash
pip install numpy scipy matplotlib
python parametric_pair_bonding_demo.py      # classical: Figs. 1-3
python parametric_pair_bonding_quantum.py   # quantum: Fig. 4 (takes a few minutes)
python diagnose_ppb_quantum.py              # validation checks
```

## Honest framing

Gravity itself is irrelevant at chemical scales (~10⁴⁰ too weak). What transfers is the *dynamical architecture* — driven pump, mass-dependent band, pair creation, vanishing back-reaction — which is universal Mathieu/Hill physics. Parametric vibrational excitation and polariton chemistry are established prior art; the contribution here is their integration as a bonding mechanism (tongue engineering + pair stoichiometry + cold/dark activation), documented with a full prior-art audit in the proposal.

## Key references

- Lin, arXiv:2612.28316 (seed mechanism)
- Dorlis, Mavromatos & Sarkar, arXiv:2612.28593 (non-classical witnesses)
- Feist et al., Phys. Rev. Lett. 117, 277401 (2016); arXiv:2410.11630; arXiv:2112.11608 (closest parametric-pair prior art)
- Ebbesen/Moran vibrational strong coupling; Zare/Crim mode-selective chemistry
