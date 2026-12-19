# EMAIL TO CHUNSHAN LIN — READY TO SEND
### Send to: chunshan.lin@uj.edu.pl
### Verified from: JCAP author notes, UJ department directory, personal homepage

---

## 1. Before you send (2 minutes)

1. Upload the full project folder to a public link so he can click it:
   - GitHub repo, OR Zenodo, OR alphaXiv
   - This link goes in the PS line of the email. Do NOT send it without a working link.
2. Attach ONLY these 3 files (not all 11 — he will not open a large zip):
   - `PPB_CONCEPT_NOTE.md` — better: export to PDF if you can
   - `ppb_fig1_tongue.png` — the isotope tongue (your strongest figure)
   - `ppb_fig4_quantum.png` — the quantum entanglement result
3. Name the zip/code link clearly. Do not attach the .py files unless he asks — link to the repo instead.

---

## 2. COPY-PASTE EMAIL — DO NOT EDIT THE NUMBERS

**To:** chunshan.lin@uj.edu.pl
**Subject:** Your arXiv:2612.28316 mechanism translated to molecular vibrations — simulations attached

---

Dear Dr. Lin,

I read your paper "Gravitational Parametric Instability: A Dynamical Route towards Quantum Gravity" (arXiv:2612.28316) and was struck by the structure: a coherently driven pump amplifying a target mode inside a mass-dependent instability band, converting pump quanta into entangled pairs with vanishing back-reaction.

I have translated that exact structure to coupled molecular vibrations and built working simulations. I am not a gravitational physicist — I came to your paper looking for a new bond-activation mechanism — so I wanted to check the mapping with the author before I go further.

What the translation gives, in dimensionless units:

1. **Mass-dependent tongue = isotope selectivity.** Pumping at 2ω0 amplifies C–H (growth +0.0275 ω0) while the same pump leaves C–D stable (−0.0025 ω0), because the band shifts as 1/√μ. Fig. 1 attached.
2. **Pair conversion = Manley–Rowe stoichiometry.** At ωp = ω1+ω2, one pump quantum splits into one phase-locked quantum in each of two bonds (correlation 0.992, E2/E1 = 1.254 vs theoretical 1.250).
3. **Quantum version from vacuum.** A Lindblad master-equation model (10 quanta/mode) starting from |0,0> spontaneously creates entangled vibrational pairs: entanglement entropy plateau ≈ 0.87 nats (vs ≈0.18 off-tongue), two-mode squeezing to 0.45 (vacuum = 1.0), n2/n1 = 1.002. Fig. 4 attached. Null test (coupling = 0) stays exactly in vacuum.

I have written this up as a concept I call Parametric Pair Bonding — a transient bond carried by a parametrically generated excitation pair, cold/dark because the pump is undepleted. Full classical + quantum code is in the link below and runs as-is.

My specific question for you: **does the mapping of your "mass-dependent band + pair creation + logarithmic entanglement before back-reaction" to a driven two-mode vibrational system look correct to you, or am I forcing an analogy where the physics differs?**

I would value a short reply on that point more than anything else. If you think the analogy is sound, I would also welcome your view on whether a short joint note on the cross-domain mechanism would interest you — no pressure at all if not.

Code, figures, and 1-page concept note: [PASTE YOUR GITHUB/ZENODO LINK HERE]

Thank you for the paper — it is the first quantum-gravity paper I have been able to build something concrete on.

Kind regards,
[YOUR FULL NAME]
[Your city / country — no fake affiliation]
[Your email — same as sending address]
[Optional: ORCID / GitHub profile link]

---

## 3. WHAT NOT TO SEND

- Do NOT ask for money, a job, a letter, or a reference in the first email.
- Do NOT attach all 11 files. Busy PIs delete large attachments unread.
- Do NOT claim an affiliation you do not have.
- Do NOT send a 5-page essay. The email above is ~280 words on purpose.
- Do NOT say "collaborate with me?" as the main ask. Ask the one technical question first.

## 4. FOLLOW-UP EMAILS (copy-paste)

**Day 7–10 if no reply — Subject: Re: Your arXiv:2612.28316 mechanism translated to molecular vibrations**

> Dear Dr. Lin — just floating my note from last week up in your inbox. The one question I had was whether the mass-dependent band → pair-creation → entanglement mapping to driven vibrational modes looks sound to you. Simulations (classical + quantum, from vacuum) are in the linked repo if useful. Happy to take a one-line "analogy doesn't hold because X" too. Thank you again. — [Your Name]

**Day 20 if still no reply — STOP.** Do not send a third email. Move to the next target (Croshaw / Nishida / Bussmann in PPB_CONTACTS.md §6). Two polite touches is professional; three is spam.

## 5. IF HE REPLIES YES / INTERESTED

Reply within 24 hours with:
1. The GitHub/Zenodo link again (so he does not have to scroll).
2. One sentence: what you want next (e.g. "a 30-min call next week to walk through the mapping?").
3. Offer co-authorship properly: "Would you be willing to be a co-author on a short methods note if we write it together, with you as physics lead and me as chemistry lead?"

## 6. IF HE REPLIES NO / DOESN'T HOLD

Thank him, ask the one follow-up that matters most:
> "Thank you — that helps. Is the break in (a) the mass-band scaling, (b) the pair stoichiometry, or (c) the entanglement claim? I want to fix the right part."

Then update PARAMETRIC_PAIR_BONDING_PROPOSAL.md with his objection verbatim. That objection makes the concept stronger, not weaker.

## 7. SECOND RECIPIENTS (same email, change paragraph 1)

Use the identical structure for:
- **Jeremiah Croshaw** — croshaw@ualberta.ca — change ask to: "Is h_th reachable with your H-lithography STM + mid-IR?"
- **Jun Nishida** — nishida@ims.ac.jp — change ask to: "Is the squeezing/entropy signature measurable with your nano-FTIR?"
- **Brian O'Callahan** — brian.ocallahan@pnnl.gov — change ask to: "Would this fit an EMSL user proposal / LOI feedback?"
