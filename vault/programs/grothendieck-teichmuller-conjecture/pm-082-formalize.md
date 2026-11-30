---
id: "pm-082-formalize"
type: step
program: "grothendieck-teichmuller-conjecture"
title: "Formalize Grothendieck–Teichmüller Conjecture in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/grothendieck-teichmuller-conjecture/#step-pm-082-formalize"
tags:
  - agihome/step
  - agihome/program/grothendieck-teichmuller-conjecture
  - agihome/status/verified
---

# Formalize Grothendieck–Teichmüller Conjecture in Lean 4

Program: [[programs/grothendieck-teichmuller-conjecture/index|Grothendieck–Teichmüller Conjecture]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Grothendieck–Teichmüller Conjecture: Let G_Q=Gal(Qbar/Q). Let GT-hat be Drinfeld's original profinite Grothendieck-Teichmuller group, including its standard commutator and invertibility conditions, not merely the pair-equation monoid, gentle GT, a pro-l or prounipotent version, or a higher-genus subgroup. Fix the standard Ihara embedding Ih:G_Q -> GT-hat specified by the Ihara splitting in Bortnovskyi-Dolgushev-Holikov-Pashkovskyi Section1.3, equations1.5-1.6: Ih(g)=((chi(g)-1)/2,f_g) in that source's coordinates, with chi the cyclotomic character, and associated action x -> x^chi(g), y -> f_g^(-1)y^chi(g)f_g on the profinite free group. The conjecture asserts that this actual continuous injective homomorphism is surjective, hence an isomorphism of profinite groups. The source's group law and fixed splitting are retained; formulas from an opposite composition convention are not mixed into this definition.

## Dependencies

### Unlocks

- [[programs/grothendieck-teichmuller-conjecture/pm-082-frontier|Map barriers, subcases & attack frontier for Grothendieck–Teichmüller Conjecture]]

<!-- agihome:end -->

## Notes
