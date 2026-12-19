# FIRST WAVE OUTREACH — READY TO SEND
### Parametric Pair Bonding (PPB) — send in this order, one per subfield

**Before ANY email:** upload the whole `parametric_pair_bonding` folder to GitHub/Zenodo and paste that link into every `https://github.com/danielosinor123-gif/parametric-pair-bonding` placeholder below.

**Golden rules for all 5 emails:**
- Attach ONLY the 3 files listed for that person. Never all 11.
- One specific, answerable question per email. Never "would you collaborate?"
- No money/job/reference ask in email #1.
- No fake affiliation. Use: Full name / City, Country / Email.
- Send ONE per subfield now. If no reply in 20 days, switch to the alternate in `PPB_CONTACTS.md` (e.g. Tal if van Ruitenbeek silent).
- Day 7–10: ONE short follow-up. Day 20: STOP.

Order: 1 Croshaw (STM-H platform) → 2 Nishida (nano-FTIR measurement) → 3 O'Callahan (facility / independent route) → 4 Bussmann (Sandia APAM user access) → 5 van Ruitenbeek (Gate-3 noise witness). Lin is already drafted separately in `EMAIL_TO_CHUNSHAN_LIN.md` — send Lin first.

---

## 1. JEREMIAH CROSHAW — `croshaw@ualberta.ca`
**Why him:** Listed correspondence author on automated hydrogen-lithography work (Wolkow group). Junior enough to actually reply. He owns your Gate 0–2 platform.
**Attach:** `PPB_CONCEPT_NOTE.md` (PDF), `STM_VIBRATIONAL_LITHOGRAPHY_VALIDATION_PLAN.md`, `ppb_fig1_tongue.png`
**Your one question:** Is the pump threshold reachable, and which Si:H surface fits automated HL best?

**Subject:** Parametric (non-thermal) H-desorption idea for Si:H — tongue selectivity simulations

> Dear Dr. Croshaw,
>
> I have built simulations of a parametric alternative to current-driven hydrogen depassivation on Si:H, motivated by a recent quantum-gravity paper on parametric instability (arXiv:2612.28316). I am writing because your automated hydrogen-lithography work is the natural platform to test it, and I wanted a feasibility check from someone who runs it before I go further.
>
> The idea in brief: instead of injecting current at the tip, modulate the Si–H stiffness at 2ω0 with a pulsed mid-IR tip field. Above a threshold pump depth h_th, the stretch amplitude grows exponentially — but only inside a narrow detuning tongue whose position scales as 1/√μ. In my dimensionless model the same pump amplifies Si–H / C–H (growth +0.0275 ω0) and leaves the deuterated bond stable (−0.0025 ω0). Fig. 1 (attached) is the tongue map. Anharmonicity caps the amplitude at a controllable level before scission, which would give a thresholded, cold-bath desorption instead of a purely current/thermal one.
>
> My specific questions:
> 1. For Si(100)-2×1:H (your HL surface), is the relevant pump depth reachable with realistic mid-IR tip fields, in your judgment?
> 2. Does in-situ H/D contrast (TERS/IETS) exist in your setup well enough to run the isotope-tongue test?
>
> I have a 1-page concept note and a gate-by-gate validation plan attached, plus runnable classical/quantum code here: https://github.com/danielosinor123-gif/parametric-pair-bonding. A one-line "threshold unreachable because X" would be as valuable as a yes.
>
> Thank you for the automated-HL papers — they made this look testable rather than speculative.
>
> Kind regards,
> [YOUR FULL NAME]
> [City, Country]
> [Your email]

Follow-up (day 7–10): "…floating this up. My one question was whether the 2ω0 pump threshold looks reachable on Si(100):H in your judgment. Simulations: https://github.com/danielosinor123-gif/parametric-pair-bonding."

---

## 2. JUN NISHIDA — `nishida@ims.ac.jp`
**Why him:** Corresponding author on single-molecule nano-FTIR (sub-tip-radius near-field interactions, Nano Lett. 2024). He is the measurement expert for your Gate 2/readout.
**Attach:** `PPB_CONCEPT_NOTE.md` (PDF), `ppb_fig1_tongue.png`, `ppb_fig4_quantum.png`
**Your one question:** Can nano-FTIR / anti-Stokes readout resolve the tongue/valleys in practice at single-bond scale?

**Subject:** Can nano-FTIR resolve a parametric tongue in a single bond? — simulations attached

> Dear Dr. Nishida,
>
> Your nano-FTIR work on single proteins / sub-tip-radius near-field interactions is, as far as I can tell, the closest existing measurement to what I need for a project I have simulated from scratch.
>
> The project: Parametric Pair Bonding. Starting from a quantum-gravity parametric-instability paper (arXiv:2612.28316), I translated "pump amplifies a mode inside a mass-dependent tongue, creating entangled pairs with no back-reaction" to coupled molecular vibrations. Classical and quantum (Lindblad, from vacuum) simulations are done and runnable: the pump at ω1+ω2 creates phase-locked pairs across two bonds (Manley–Rowe E2/E1 = 1.252 vs 1.250), entropy plateau ≈0.87 nats vs ≈0.18 off-tongue, squeezing to 0.45.
>
> What I cannot judge without you is the readout. My Gate-0/1 test is: sweep the mid-IR carrier across the tongue (H vs D shifted by √2) and read out scission / anti-Stokes population with the same tip.
>
> My specific question: **at single-bond / monolayer scale, can nano-FTIR (or your anti-Stokes scheme) resolve a tongue-shaped resonance of width ~h/4, or would the near-field averaging wash it out?**
>
> Concept note + Figs. 1 & 4 attached; code here: https://github.com/danielosinor123-gif/parametric-pair-bonding. A short "washes out because…" is genuinely useful to me.
>
> Kind regards,
> [YOUR FULL NAME]
> [City, Country]
> [Your email]

Follow-up (day 7–10): "…my one question was whether nano-FTIR at this scale can resolve a ~h/4-wide tongue, or near-field averaging kills it. Simulations: https://github.com/danielosinor123-gif/parametric-pair-bonding."

---

## 3. BRIAN O'CALLAHAN — `brian.ocallahan@pnnl.gov` (+ staff inbox `emsl@pnnl.gov` if he redirects)
**Why him:** Operator of the EMSL nano-FTIR user facility. Staff scientists answer prospective users and give LOI feedback. Highest structural reply probability after Lin. ALSO your honest independent-researcher route (DOE user facilities accept unaffiliated proposers) — if mission fits.
**Attach:** `PPB_CONCEPT_NOTE.md` (PDF), `ppb_fig1_tongue.png`
**Your one question:** Is this in EMSL/BER mission scope for a user proposal, or should I go elsewhere?

**Subject:** New user question — nano-FTIR parametric vibrational excitation: EMSL fit?

> Dear Dr. O'Callahan,
>
> I am an independent researcher (no university affiliation) developing a concept called Parametric Pair Bonding, derived from a parametric-instability mechanism in arXiv:2612.28316, and I am trying to determine the right facility route before writing anything formal.
>
> In simulations (classical Mathieu + quantum Lindblad, code linked below), a pulsed mid-IR tip field at ~ω0 modulates a bond stretch at 2ω0 and amplifies it only inside a mass-dependent tongue — H activated, D untouched under the same pump. The readout I would need is exactly tip-enhanced mid-IR / anti-Stokes at monolayer scale, which is why EMSL's nano-FTIR capability stood out.
>
> I understand EMSL's mission is DOE Biological & Environmental Research and that user projects are merit-reviewed through open calls. So my specific question is simply: **could a proposal on parametric vibrational excitation / isotope-selective surface chemistry be in scope for an EMSL call (e.g. Exploratory Research), or is it clearly out of mission and I should not take your time?**
>
> Attached: 1-page concept note + tongue figure. Code/simulations: https://github.com/danielosinor123-gif/parametric-pair-bonding. If a short LOI conversation is the right next step, I am happy to follow your process.
>
> Thank you for considering it,
> [YOUR FULL NAME]
> [City, Country]
> [Your email]

Follow-up (day 10–14): "…staff guidance appreciated — in scope for an EMSL LOI, or redirect me elsewhere? Concept note attached previously."

---

## 4. EZRA BUSSMANN — `ebussma@sandia.gov` (alt listed: `arjames@sandia.gov`)
**Why him:** Sandia APAM capability contact; LANL/Sandia page explicitly offers user research support for atomic-precision STM + SiGe MBE. Best US facility route for Gates 0–2 if Croshaw path stalls.
**Attach:** `PPB_CONCEPT_NOTE.md` (PDF), `STM_VIBRATIONAL_LITHOGRAPHY_VALIDATION_PLAN.md`, `ppb_fig1_tongue.png`
**Your one question:** Is there a user-proposal route for an unaffiliated proposer to test parametric H-desorption on your APAM STM?

**Subject:** APAM user question — parametric H-desorption on Si:H (simulations attached)

> Dear Dr. Bussmann,
>
> I found your center's Atomic Precision Advanced Manufacturing capability page (STM lithography + SiGe MBE, user research support) while designing the experimental test for a concept I have simulated end-to-end in code.
>
> The concept, Parametric Pair Bonding (from arXiv:2612.28316), proposes replacing/augmenting current-driven H depassivation with a pulsed mid-IR tip pump at 2ω0 stiffness modulation. The signature to test is a mass-dependent tongue: thresholded, exponential growth on-resonance, H selectively activated while D stays stable under the identical pump (√μ shift). My validation plan is gate-structured (tongue scan → isotope contrast → bitmap patterning → cold-bath controls).
>
> I am an independent researcher without a university affiliation, so my specific question is: **does Sandia APAM accept external user proposals (including from unaffiliated proposers) for STM lithography time, and if so what is the entry step?** If the answer is "only via a university partner," that is also a complete answer for me.
>
> Attached: concept note, validation plan, tongue figure. Runnable simulations: https://github.com/danielosinor123-gif/parametric-pair-bonding.
>
> Kind regards,
> [YOUR FULL NAME]
> [City, Country]
> [Your email]

Follow-up (day 7–10): "…my one question was the user-proposal entry route for an unaffiliated proposer on the APAM STM. Simulations: https://github.com/danielosinor123-gif/parametric-pair-bonding."

---

## 5. JAN VAN RUITENBEEK — `ruitenbeek@physics.leidenuniv.nl`
**Why him:** Invented MCBJ; PRL 108, 146602 (2012) on vibration-mode scattering in shot noise — the exact Gate-3 witness you need. Senior/famous = lower reply odds, so send LAST and expect silence; Tal (`oren.tal@weizmann.ac.il`) is the alternate.
**Attach:** `PPB_CONCEPT_NOTE.md` (PDF), `ppb_fig3_pair.png`, `ppb_fig4_quantum.png`
**Your one question:** Could inelastic shot-noise cross-correlation between two vibrational channels witness parametric pair creation?

**Subject:** Shot-noise witness for parametric vibrational pair creation? — MCBJ guest question

> Dear Prof. van Ruitenbeek,
>
> I am writing about a possible measurement, prompted by your group's work on vibration-mode contributions to shot noise in break junctions (e.g. PRL 108, 146602 (2012)).
>
> I have simulated (Lindblad master equation, from vacuum) a system I call Parametric Pair Bonding: a pump at ω1+ω2 down-converts into one phase-locked quantum in each of two coupled bond modes (Manley–Rowe n2/n1 = 1.002; two-mode squeezing to 0.45; entanglement entropy ≈0.87 nats on-tongue vs ≈0.18 off-tongue). The classical correlation is 0.992.
>
> The experiment I cannot design alone is Gate 3: in a two-mode molecular junction, would **cross-correlated inelastic shot noise between the two channels** distinguish true parametric pair creation from ordinary vibrational heating/current-driven excitation — and exceed a classical bound?
>
> My specific question: **is that witness feasible in your MCBJ noise setup (higher-bias/higher-frequency as in your current programme), or would heating swamp the pair correlation beyond recovery?**
>
> Concept note + pair/quantum figures attached; runnable code: https://github.com/danielosinor123-gif/parametric-pair-bonding. I completely understand if this is too far from your programme — a one-line feasibility judgment would still help enormously.
>
> With thanks for the MCBJ method itself,
> [YOUR FULL NAME]
> [City, Country]
> [Your email]

Follow-up (day 10–14, ONE only): "…my one question was feasibility of a pair-correlation shot-noise witness in MCBJ. Simulations: https://github.com/danielosinor123-gif/parametric-pair-bonding. Thank you for considering it."

---

## SEND ORDER & TRACKER

| # | Who | Email | Send date | Reply? | Follow-up date |
|---|---|---|---|---|---|
| 0 | Chunshan Lin | chunshan.lin@uj.edu.pl | ____ | ____ | ____ |
| 1 | Jeremiah Croshaw | croshaw@ualberta.ca | ____ | ____ | ____ |
| 2 | Jun Nishida | nishida@ims.ac.jp | ____ | ____ | ____ |
| 3 | Brian O'Callahan | brian.ocallahan@pnnl.gov | ____ | ____ | ____ |
| 4 | Ezra Bussmann | ebussma@sandia.gov | ____ | ____ | ____ |
| 5 | Jan van Ruitenbeek | ruitenbeek@physics.leidenuniv.nl | ____ | ____ | ____ |

Tip: send Lin + Croshaw on day 1 (both author-linked, highest reply odds). Send 2–4 a few days later. Send 5 last. Staggering also avoids looking like a mass blast if anyone compares notes.
