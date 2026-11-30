---
id: "prog:grothendieck-teichmuller-conjecture"
type: program
slug: "grothendieck-teichmuller-conjecture"
title: "Grothendieck–Teichmüller Conjecture"
category: "Number theory & arithmetic geometry"
discipline: "Mathematics"
status: "live"
url: "https://agi.alignment.id/p/grothendieck-teichmuller-conjecture/"
repo: "https://github.com/AIignment/agiathome"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:ded17df0f7e16dc1e55a493ea1d18bcf78e8093fc1fdc76dcec56d005ecde480"
tags:
  - agihome/program
  - agihome/discipline/formal
  - agihome/status/live
---

# Grothendieck–Teichmüller Conjecture

Sector: [[disciplines/formal|Mathematics]] · [Open on AGI@home](https://agi.alignment.id/p/grothendieck-teichmuller-conjecture/)

Let G_Q=Gal(Qbar/Q). Let GT-hat be Drinfeld's original profinite Grothendieck-Teichmuller group, including its standard commutator and invertibility conditions, not merely the pair-equation monoid, gentle GT, a pro-l or prounipotent version, or a higher-genus subgroup. Fix the standard Ihara embedding Ih:G_Q -> GT-hat specified by the Ihara splitting in Bortnovskyi-Dolgushev-Holikov-Pashkovskyi Section1.3, equations1.5-1.6: Ih(g)=((chi(g)-1)/2,f_g) in that source's coordinates, with chi the cyclotomic character, and associated action x -> x^chi(g), y -> f_g^(-1)y^chi(g)f_g on the profinite free group. The conjecture asserts that this actual continuous injective homomorphism is surjective, hence an isomorphism of profinite groups. The source's group law and fixed splitting are retained; formulas from an opposite composition convention are not mixed into this definition.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/grothendieck-teichmuller-conjecture/pm-082-formalize|Formalize Grothendieck–Teichmüller Conjecture in Lean 4]] `verified` · w20
- [[programs/grothendieck-teichmuller-conjecture/pm-082-frontier|Map barriers, subcases & attack frontier for Grothendieck–Teichmüller Conjecture]] `verified` · w30

<!-- agihome:end -->

## Notes
