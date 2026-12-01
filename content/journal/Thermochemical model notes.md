---
status: transient
---


1. [x] Disk physical params
2. Chemical params
3. Physical structure plots
4. Chemical abundance profiles (CO, N2H+, HCO+, H2CO, CH3OH, CCH, HC3N, HCN, CS) (r vs z)
5. Integrated column density profiles for above molecules (Ncol vs r)
6. Integrated flux and Moment-0 maps.
- [x] PRIMA Slides 📅 2026-07-07

# Runs to test
1. Pure Gas phase chemistry (1.5 hrs/global iteration)
2. Two phase chemistry (excluding type 14; only involving J species)
3. Two phase chemistry (including type 14; only involving J species)
4. Full three phase chemistry - (2-2.5 hrs/global iteration)
5. Equilibrium chemistry - Few minutes


z/r 3-4 PDR
z/r 1-3 Warm molecular layer
z/r <1 Cold mid-plane


- Try models with simple dust distribution to see how can we have UV flux reach midplane for UV photodesorption of molecules like Methanol.

- [ ] C/O -> Super-solar (>1) from CCH transitions (inheritance)
- [ ] CO, N2H+ 
- [ ] HCO+ ionization
- [ ] HD 1-0 for mass
- [ ] X-ray prescription
- [x] CR prescription from limulus
- [ ] Ice absorption SED from scorpia

# Follow up to `g4j`
- Have a bit more CO in gas phase -> 


# Draft
Methodology and Introduction

# g6 series (DCNO network) Atom4 9 hrs NEXus (6 global iterations). 12-15 Hrs
- Remove all `GRAIN-` reactions
- Increase eb for N2 and CO (eb of CO > N2): N2: 1200, 1400, 1600. CO: 1300, 1500, 1700

# Question after g6
- with isotopization only upto 3 atoms, we have an issue: DCNO -> [4,3,3,3]
- The deuterium chemistry has changed quite a bit because we no longer have CH2D+ in the new network. in the Deuterated network upto 4 atoms, we had CH2D+ which was major contributor in make D2. Then D2 would photodissociate to produce D, which will then convert HCO+ to DCO+. In the new network where we don't have CH2D+, we have much much less atomic D and almost no DCO+ (~240 times lesser).
- one way to fix deuterium problem would be to at least include all extra reactions
- i have a new feature called ⁠ reduce ⁠ in scorpia which can reduce network sizes while keeping the species we want. 
- so maybe what I can try is that have a DCNO network isotopized till 4 atoms (which will now include all Albertsson deuterium exchange reactions), and then run ⁠ reduce ⁠ on it to get rid of bunch of species which we do not want to keep the overall compute times manageable.
- but i dont know if removing GRAIN- reactions is a good idea. (N2H+ + GRAIN-)
- Further, specifically for HCO+ abundances: the new network led to further decrease in HCO+ flux (which was already quite less than observations). This is because removing GRAIN- also removes the neutral grain + electron recombination reaction: which means we have a lot of free electrons which destroy HCO+ much more efficiently. Removing GRAIN+ also means we can't neutralize some ions like S+ and H+ which lead to excess CS. Although I think I can fix this my decreasing volatile sulphur abundances (need some literature support for this though)
- The summary from the binding energy models is this:
- In inner disk N2H+ depends on CO binding energy 
- in outer disk, it is more related to ionization/electron balance (which is messed up as we removed GRAIN-)
- **X-ray ionization**: In the N2H+ layer, 97–98% of the ionization is from X-rays; cosmic rays (~1e-19 s⁻¹ there) contribute 2–3%. So the cosmic-ray rate is no longer a lever, and the outer N2H+ and HCO+ levels depend on the X-ray input (currently Cleeves+15).
- **Volatile sulfur**: S+ carries much of the extra electrons in g6. The published TW Hya values span about 2e-9 (Nomura+21) to 1e-8 (Cleeves+15); g6 uses 9e-9. Lowering S would cut S+, but inner CS is already 0.3–0.5× Teague+18's columns and would drop further.

1. JCH3OH -> CH3OH (KIDA)

JCH2DOH, JCH3OD

1. JCH2DOH -> CH2DOH
2. JCH2DOH -> CH3OD (wrong)
3. JCH3OD -> CH3OD

Network: DCNO-4333

Older network DCNO - 3333 (with bugs)
- HCO+ + e-: x0.1 x0.01 
	- HCO+ goes up ×2.7 and ×4.2, most strongly in the outer disk (×3.2 and ×5.3 beyond 90 au).
	- N2H+ goes down ×0.89 and ×0.75.
	- So HCO+ is limited by recombination. Matching it would need about ×2 in the total rate, somewhere between α ×1 and ×0.1,
- Higher Xray lum (same as top + this)
	- X-rays raise N2H+ 2–4× more than HCO+: at ×2.3, N2H+ goes up ×1.54 against HCO+ ×1.13. The same holds with GRAIN- reactions included.
	- Higher L_X can't bring HCO+ up without N2H+ overshooting.
	- CO is unchanged within 3%.

Effects of Depletion profile
and Depletion profile+recombination of HCO+
