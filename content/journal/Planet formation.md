---
status: transient
tags:
  - coursework
  - journal
---
# Chapter 3 (3.5-3.7)

**3.5 — Magnetohydrodynamic Angular Momentum Transport**

- **p. 109, Eq. 3.75:** Why does magnetic coupling change the stability criterion from a gradient in specific angular momentum to a gradient in angular velocity? What extra exchange between fluid elements becomes possible? **Confidence: 95%.**  
    **Reason:** The explanation is established. An exhaustive answer still needs to distinguish the assumptions behind the hydrodynamic and magnetic stability criteria.
    
- **pp. 109–111, weak-field limit:** Why does taking the magnetic field toward zero not recover the hydrodynamic stability criterion? Need to distinguish an arbitrarily weak field from exactly zero field, and check what happens to the growth rate. **Confidence: 95%.**  
    **Reason:** This is answerable analytically, but the limits of field strength, wavelength and growth time require careful handling.
    
- **p. 110, Eq. 3.83:** Need to derive these local equations explicitly. Where does the radial term involving (d\Omega^2/d\ln r) come from, and how does it compete with the Coriolis terms? **Confidence: 95%.**  
    **Reason:** This is a direct expansion of the equations of motion. The remaining uncertainty is algebraic bookkeeping and rotating-frame sign conventions.
    
- **pp. 111–113, magnetic tension:** The tension acts like a restoring force, so how does it produce an instability? Follow the angular momen tum gained or lost by the outer and inner fluid elements. **Confidence: 95%.**  
    **Reason:** The mechanism is well understood. I would check the torque and displacement signs to make the explanation complete and internally consistent.
    
- **p. 111, Eqs. 3.89–3.90:** Need to work through the dispersion relation. Why does this condition guarantee a negative root for (\omega^2)? **Confidence: 95%.**  
    **Reason:** The polynomial can be checked directly. The answer must state the background stability assumptions rather than present the criterion as universally applicable.
    
- **p. 112, Fig. 3.6:** The caption seems to reverse the statement about spatial scales. (k<k_{\rm crit}) means sufficiently **long wavelengths**, as stated in the paragraph below. **Confidence: 95%.**  
    **Reason:** This follows directly from (\lambda=2\pi/k). There is no substantive physical uncertainty here; 95% is simply a conservative verification margin.
    
- **pp. 112–113, Eqs. 3.92–3.94:** A stronger field eventually suppresses the MRI because no unstable wavelength fits vertically within the disk. Does the corresponding bound on (\beta) refer specifically to the vertical field, rather than the total field? **Confidence: 95%.**  
    **Reason:** The stated geometry makes this tractable. Extending the bound to mixed field geometries requires qualifications beyond this derivation.
    
- **p. 113, Eq. 3.96:** The fastest e-folding time is (4/(3\Omega)), about 0.21 orbital periods. Important to distinguish this linear growth time from the time needed to reach sustained turbulence. **Confidence: 95%.**  
    **Reason:** The time conversion is straightforward. The nonlinear saturation time, however, has no single universal value.
    
- **pp. 113–114, Eq. 3.97:** Why does outward angular momentum transport require a negative average (B_rB_\phi)? Need to check the signs of both the Maxwell and Reynolds stresses. **Confidence: 95%.**  
    **Reason:** This follows from angular momentum conservation and the stress tensor. I would verify the book’s stress and velocity-fluctuation conventions explicitly.
    
- **pp. 113–114, magnetic dynamo:** How can the turbulence maintain a magnetic field when there is no net vertical flux? Need to distinguish sustaining magnetic energy from generating net flux through the disk. **Confidence: 85%.**  
    **Reason:** The distinction is clear, but an exhaustive account of the nonlinear MRI dynamo depends on geometry, boundary conditions and numerical results.
    
- **p. 114, predicted (\alpha):** How does this stress-based (\alpha) relate to turbulence inferred from molecular line broadening? If Maxwell stress dominates, how directly do gas velocity fluctuations measure angular momentum transport? **Confidence: 85%.**  
    **Reason:** There is no universal conversion. Line emission samples particular heights and velocity components, while magnetic stresses are not measured directly by linewidths.
    

**3.6 — Effects of Partial Ionization and Dead Zones**

- **p. 114, coupling to neutrals:** How can such a tiny population of charged particles communicate magnetic forces to almost entirely neutral gas? Which collision timescale must be short compared with the orbital timescale? **Confidence: 95%.**  
    **Reason:** The coupling mechanism is established, but an exhaustive explanation must carefully distinguish collision frequencies from momentum-transfer rates for each species.
    
- **p. 115, Eqs. 3.103–3.106:** The long-wavelength MRI modes survive longest because growth scales as (k), while Ohmic damping scales as (k^2). Small-scale magnetic structure is therefore removed first. **Confidence: 95%.**  
    **Reason:** These scalings are straightforward within the stated limit. They should not be extended indiscriminately beyond that approximation.
    
- **p. 116, Eqs. 3.110–3.113:** We use an assumed (\alpha) to estimate the field strength when deciding whether MRI turbulence can exist. How sensitive is the result to this assumption? (x_{\rm crit}\sim10^{-12}) is a fiducial estimate, not a universal threshold. **Confidence: 90%.**  
    **Reason:** I can derive the parameter dependence, but a reliable physical threshold also depends on field geometry and the limitations of the Ohmic-only model.
    
- **p. 117, “dead zone”:** Dead with respect to which process? Suppressing MRI turbulence does not necessarily stop accretion. Could hydrodynamic instabilities or an organized magnetic torque still transport angular momentum here? **Confidence: 90%.**  
    **Reason:** The conceptual answer is firm. Determining which alternative actually operates requires the disk’s magnetic, thermal and dynamical conditions.
    
- **p. 117, three coupling regimes:** What precisely does “tied to the magnetic field” mean? Write down the comparisons between gyrofrequency and collision frequency for electrons and ions in each regime. **Confidence: 95%.**  
    **Reason:** The inequalities are standard. The remaining care concerns using the appropriate momentum-transfer frequency and stating the simplified species assumptions.
    
- **p. 117, neglected dust:** How much does including charged grains change this picture? Small grains also remove free electrons. Could grain growth or settling change the extent of the dead zone? **Confidence: 75%.**  
    **Reason:** Quantifying the effect requires grain sizes, abundances, charging chemistry and ionization sources. There is no generally valid numerical answer.
    
- **p. 118, Eq. 3.116:** Need to quantify the timescale separation that allows charged-particle inertia to be neglected. Where in the disk atmosphere might this approximation fail? **Confidence: 85%.**  
    **Reason:** I can derive the validity conditions, but locating their failure requires a specified atmospheric structure and relevant dynamical scales.
    
- **p. 119, Eq. 3.123:** Interesting that the bulk momentum equation has the ideal-MHD form even for weak ionization. The important difference is in how the magnetic field evolves relative to the neutral gas. **Confidence: 95%.**  
    **Reason:** This follows from the supplied derivation. An exhaustive explanation must retain its assumptions about negligible charged-species inertia and pressure.
    
- **p. 120, Eq. 3.127:** Keep the collision-frequency subscripts straight: an electron encounters many neutrals, while a neutral encounters very few electrons. The collision frequencies differ even though momentum exchange is equal and opposite. **Confidence: 95%.**  
    **Reason:** The distinction follows directly from the definitions. The remaining uncertainty is bookkeeping of densities, masses and momentum-transfer coefficients.
    
- **pp. 120–121, Eq. 3.128:** Why is the ion–neutral collision coefficient approximately independent of temperature? How does the long-range interaction change its cross-section compared with electron–neutral collisions? **Confidence: 90%.**  
    **Reason:** The underlying explanation is established, but the approximations and their accuracy depend on the interacting species and collision energies.
    
- **p. 123, Eq. 3.144:** Need a clearer physical interpretation of each term. Which species move together, and which drift relative to one another, in the Ohmic, Hall and ambipolar limits? **Confidence: 95%.**  
    **Reason:** The limiting regimes have clear interpretations. An exhaustive answer must also explain that intermediate conditions do not separate into perfectly distinct categories.
    
- **pp. 123–124 and 127, field polarity:** Why does reversing the field change Hall-dominated evolution? What makes alignment with the disk angular momentum physically different from anti-alignment? **Confidence: 90%.**  
    **Reason:** The symmetry argument is firm, but the resulting instability and transport depend on field geometry and the balance of non-ideal terms.
    
- **pp. 124–125, Figs. 3.7–3.8:** Being the largest non-ideal term does not necessarily mean it is important compared with induction. Also, how much do these boundaries move when the assumed magnetic field strength changes? **Confidence: 85%.**  
    **Reason:** I can derive changes within the book’s parameterization. Actual spatial boundaries require a disk structure, field distribution and charge-carrier model.
    
- **p. 126, Eqs. 3.151–3.152:** How do the Elsasser criteria connect to the earlier magnetic Reynolds criterion? With these definitions, (\Lambda_{\rm O}=(v_A/c_s)\mathrm{Re}_M), so the numerical thresholds cannot simply be interchanged. **Confidence: 95%.**  
    **Reason:** The relation is algebraically exact with these definitions. The physical thresholds remain approximate and depend on the characteristic scales and field geometry.
    
- **p. 126, outer-disk ambipolar diffusion:** Why can magnetic coupling become poor at low density even where ionizing radiation penetrates more easily? Need to separate the ionization fraction from the rate of momentum exchange with neutrals. **Confidence: 95%.**  
    **Reason:** The physical distinction is well established. Care is needed to separate changes in ionization fraction from changes in the absolute ion density.
    
- **p. 126, nondissipative Hall effect:** How can the Hall term modify or generate an instability without dissipating energy? Where does the growing disturbance obtain its energy? **Confidence: 95%.**  
    **Reason:** The absence of direct Hall dissipation is demonstrable analytically. A complete instability explanation also requires tracking energy exchange with differential rotation.
    
- **pp. 117–127, connection to substructure:** Could a transition in magnetic transport cause gas to accumulate and form a pressure maximum? Would this connect dead-zone boundaries to dust rings, particle trapping, and possibly the Rossby wave instability? **Confidence: 80%.**  
    **Reason:** This is a plausible mechanism, not an automatic outcome. Accumulation, pressure maxima and RWI each require additional conditions on transport and disk structure.
    

**3.7 — Disk Winds**

- **p. 127, Eq. 3.153:** Why does the surface torque depend on (B_zB_\phi)? Need to derive the factor of (2\pi), counting both disk surfaces, and check which field orientation removes angular momentum. **Confidence: 95%.**  
    **Reason:** The stress-tensor derivation is standard. The surface normals, field signs and counting of both surfaces require explicit checking.
    
- **p. 128, Eq. 3.156:** Where does the enhancement by (r/h) come from physically? Why does making the disk thinner favor a wind torque over internal angular momentum transport? **Confidence: 95%.**  
    **Reason:** The geometric scaling is derivable. Its interpretation must preserve the assumptions about comparable surface and interior magnetic stresses.
    
- **p. 128, ideal-MHD assumption:** The preceding section describes a poorly ionized disk. Where must ideal MHD apply for this launching model to work—at the surface, throughout the interior, or along the entire accelerating flow? **Confidence: 85%.**  
    **Reason:** A satisfactory answer must connect an idealized wind to a non-ideal disk. That connection depends on vertical coupling and magnetic-field slippage.
    
- **p. 129, Eq. 3.159:** How can the field be approximately force-free and still exert the torque needed for accretion? Which departure from the force-free approximation transfers angular momentum? **Confidence: 85%.**  
    **Reason:** The apparent contradiction can be resolved, but quantifying the small departure requires a consistent wind solution rather than the force-free approximation alone.
    
- **pp. 129–130, bead-on-wire analogy:** The magnetic force has no component along the field, yet the field enables acceleration. Is the energy ultimately extracted from disk rotation through the torque enforcing corotation? **Confidence: 95%.**  
    **Reason:** The energy source is established. A complete explanation needs careful distinctions between inertial and rotating frames, magnetic work and motion along the field.
    
- **pp. 130–131, Eqs. 3.161–3.163:** Need to work through this derivative. Why is the launching criterion based on the second derivative? Does the first derivative at the footpoint vanish for every inclination because the disk is Keplerian? **Confidence: 95%.**  
    **Reason:** This is a direct calculus exercise within the stated model. The remaining care concerns the assumptions and the marginal case at the critical angle.
    
- **p. 131, critical angle:** The (30^\circ) condition applies to a cold, ideal-MHD wind. How does thermal support change the launching condition? Could heating allow escape along a more nearly vertical field? **Confidence: 80%.**  
    **Reason:** There is no single replacement angle. The answer depends on heating, field geometry, mass loading and the wind’s critical-point conditions.
    
- **pp. 131–132, Eqs. 3.164–3.165:** What determines the Alfvén radius and the magnetic lever arm? Need to understand the factor of two, whether the mass flow rates are local or integrated, and how the angular momentum initially carried by escaping gas is counted. **Confidence: 80%.**  
    **Reason:** The Alfvén radius requires a global wind solution, while the rate relation needs careful interpretation of local quantities and wind angular-momentum accounting.
    
- **p. 132, Eq. 3.166:** Where is the mass actually lost in the wind? This equation includes radial advection caused by the wind torque but no explicit mass-loss sink. Are we assuming the escaping mass is negligible? **Confidence: 95%.**  
    **Reason:** The missing explicit sink is directly identifiable. The small uncertainty concerns the author’s intended approximation, which is not fully spelled out there.
    
- **p. 132, disk contraction:** Why must a wind-driven disk shrink? Does “radius” mean the position of gas parcels, a characteristic radius, or an observed outer edge? Could gas and dust radius measurements give different impressions? **Confidence: 80%.**  
    **Reason:** The outcome depends on the radial torque profile and radius definition. Observed gas and dust edges introduce additional transport and emission effects.
    
- **p. 132, laminar accretion:** So an accretion rate does not uniquely determine the turbulence level. Can a disk accrete efficiently while retaining a strongly settled dust layer? An effective accretion (\alpha) need not describe dust diffusion. **Confidence: 90%.**  
    **Reason:** The distinction between accretion stress and dust diffusion is firm. Quantitative settling also depends on grain properties, vertical motions and wind entrainment.
    
- **p. 132, Eq. 3.167:** Over what surface, and under which boundary conditions, is net magnetic flux conserved? A local dynamo can maintain magnetic fields, but changing the disk’s net flux requires transport through its boundaries. **Confidence: 95%.**  
    **Reason:** The conservation argument is established. It requires precise specification of the integration surface and whether its boundary moves with the fluid.
    
- **p. 133, Eq. 3.168:** Need to derive the extra (h/r) in the outward flux-diffusion timescale. Also, is assuming (\eta\sim\nu) justified for the almost-laminar wind-driven disk described on the preceding page? **Confidence: 85%.**  
    **Reason:** The thin-disk estimate is explainable, but flux transport depends on vertical structure, and the turbulent (\eta\sim\nu) assumption does not automatically apply to laminar accretion.


# Chapter 4 

**Chapter opening, pp. 141–142**

- **p. 141, characteristic masses.** Following up on “Why Earth mass?” Which comparison of forces or timescales would tell me that a growing body has entered a new regime? If I moved the same body from 1 to 30 AU, which of these mass boundaries would move? **90%** — The relevant scalings can be derived. Numerical boundaries require a disk model and a choice of which physical effect marks the transition.
    

**4.1 · Aerodynamic Drag on Solid Particles**

- **§4.1.1, pp. 142–143, Eqs. 4.2–4.5.** The grain is struck by molecules on both sides even when it is stationary. If I subtract the two momentum fluxes, which terms cancel, and why does the surviving force scale as (v_{\rm th}v_{\rm rel})? **99%** — The cancellation and sign can be worked out directly. The exact coefficient requires averaging over the molecular velocity distribution.
    
- **§4.1.1, p. 143, subsonic assumption.** A grain at 1 AU travels around the star much faster than the sound speed. Which velocity should actually enter the Mach number? How eccentric would its orbit have to be before the subsonic Epstein formula becomes questionable? **95%** — The reference frame is unambiguous. The eccentricity estimate depends on orbital phase, gas motion and disk temperature.
    
- **§4.1.2, p. 143, your note on Eq. 4.7.** Why use the particle diameter (2s), the gas–particle relative speed and the _molecular_ viscosity in this Reynolds number? What flow are we describing when we form (\mathrm{Re}=2sv/\nu_m)? **98%** — Each quantity follows from the flow around one particle. The diameter is also the convention used to calibrate the quoted drag coefficients.
    
- **§4.1.2, pp. 143–144, Eqs. 4.6–4.10.** The Stokes drag expression looks quadratic in velocity, yet at low Reynolds number the force is linear. Substitute (C_D=24/\mathrm{Re}) explicitly. If both Epstein and low-Reynolds-number Stokes drag are linear, how could I distinguish them by their dependence on particle size? **99%** — Both velocity and size dependences follow directly for the spherical grains assumed here.
    

**4.2 · Dust Settling**

- **pp. 144–145, terminal velocity.** Dust and gas feel the same stellar gravity. Why does only the dust settle relative to the gas? Also, the terminal velocity tends to zero as (z\to0). When quoting a “settling time,” are we timing arrival at the midplane or a reduction in height by a specified factor? **98%** — The force balance and the distinction between the two times are explicit. A numerical settling time depends on how the stopping time varies with height.
    
- **§4.2.1, pp. 146–147, Eqs. 4.20–4.22 and Fig. 4.1.** Grains starting two orders of magnitude apart in size reach nearly the same final size. Can I explain the convergence by dividing (dm/dt) by (dz/dt) and asking how much dust column each grain sweeps through? **99%** — The settling speed cancels in this model. The remaining qualification is the assumption that every intercepted small grain sticks.
    
- **§4.2.2, pp. 147–149, turbulent settling.** What quantity does turbulence mix toward uniformity: dust density or dust-to-gas ratio? Check the limiting case of perfectly coupled grains in a vertically stratified gas column. **98%** — The diffusion equation and the perfectly coupled limit give a direct check. A height-dependent diffusion coefficient matters for the general solution.
    
- **§4.2.2, pp. 148–149, dust-layer thickness.** Could a geometrically thin millimeter dust layer tell us whether a disk midplane is magnetically dead? What else would we need to know about stopping times and vertical diffusion to interpret that measurement? **85%** — The settling model identifies what the thickness constrains. Inferring the source of turbulence adds degeneracies in grain properties, gas density and the height traced by emission.
    

**4.3 · Radial Drift of Solid Particles**

- **pp. 149–151, origin of drift.** The headwind acts mainly in the azimuthal direction. How does an azimuthal drag force produce _radial_ migration? Follow the change in the particle’s specific angular momentum before looking at its radial equation of motion. **98%** — The angular momentum argument gives the sign directly. The exact speed also requires the coupled radial and azimuthal equations.
    
- **pp. 151–153, Figs. 4.2–4.3.** Why is drift fastest at (\Omega t_{\rm fric}\simeq1)? At a different radius, would the fastest-drifting object still be a meter across? **98%** — The maximum follows from the drift law. Its conversion to a physical size requires local gas properties and the appropriate drag regime.
    
- **§4.3.1, pp. 153–154, drift with coagulation.** Sweeping up one’s own mass sounds sufficient for growth. How much does that actually increase the radius of a compact particle? Is that enough to carry it past the fastest-drift size before it is lost? **93%** — The radius change is exact at fixed material density. Survival requires integrating growth and drift together with a sticking prescription.
    
- **§4.3.2, pp. 154–155, pressure maxima.** Draw the gas and Keplerian orbital speeds on both sides of a pressure maximum. On which side does a pebble feel a tailwind? If the gas itself is accreting, does the radius of zero _net_ pebble velocity still coincide with the pressure peak? **95%** — The sign change and the effect of gas inflow follow analytically. An exact trapping location needs the pressure profile and particle stopping time.
    
- **§4.3.3, pp. 155–156, pile-up.** Can solids pile up even if every particle is moving inward and there is no pressure maximum? I want to check the radial derivative of the _mass flux_ (2\pi r\Sigma_d v_{r,d}). Looking at drift speed alone seems insufficient. **99%** — The continuity equation gives the local condition directly, provided particle sources and sinks are specified.
    
- **§4.3.4, pp. 156–158, Fig. 4.5.** Some material released in the inner disk reaches larger radii while the mean gas flow is inward. Does that require any outward mean gas velocity? What changes in the figure if I hold viscosity fixed and increase the Schmidt number? **98%** — Both questions can be answered from the advection–diffusion model and the book’s definition of the Schmidt number. Quantitative transport distances depend on the disk profiles.
    

**4.4 · Diffusion of Large Particles**

- **pp. 158–159, notation.** The previous section compared viscosity with tracer diffusivity. Here we compare gas diffusivity with particle diffusivity. If two papers quote the same “Schmidt number,” what exactly must I check before putting their values on the same plot? **99%** — The quantities being compared are explicitly defined. The remaining step for any particular paper is checking its convention and diffusion direction.
    
- **pp. 159–160, Eqs. 4.57–4.61.** Why do the velocity kicks add as (\sqrt N)? Which part of (D/D_p\sim1+\tau_{\rm fric}^2) follows from the large-particle random walk, and which part is an interpolation between limits? **98%** — The limiting argument and interpolation can be identified separately. The coefficient depends on the eddy model and the component of diffusion.
    

**4.5 · Particle Growth via Coagulation**

- **§4.5.1, pp. 160–162, collision velocities.** For two equal-sized grains at the same position, which sources of relative velocity survive? Two grains can both be drifting rapidly while having little radial velocity _relative to one another_. How does the answer change for unequal sizes? **95%** — Brownian motion and differential drift are tractable. Turbulent relative velocities also depend on how strongly the two particle motions are correlated.
    
- **§4.5.2, pp. 162–163, collision outcomes.** Why can a porous aggregate stick in a collision where a compact grain of the same mass would bounce? Where can the impact energy go, and which properties of a laboratory sample would I need before applying its threshold to a disk? **88%** — The energy budget and dissipation mechanisms are explainable. Experimental thresholds depend on composition, porosity, mass ratio and impact geometry.
    
- **§4.5.3, pp. 163–165, coagulation equation.** Why is there a factor of (1/2) in the gain term? As a check, integrate over all masses twice: once counting particles, then weighting by mass. Which integral must be conserved if every collision produces one merged particle? **99%** — Pair counting and mass conservation give independent checks. The derivation assumes pure sticking and a closed mass range.
    
- **§4.5.4, pp. 165–166, fragmentation limit.** If grains become larger just outside a snow line, how would I tell whether the fragmentation threshold increased or the local turbulence weakened? Both changes seem capable of allowing larger grains to survive. **85%** — The size scaling exposes the degeneracy. Distinguishing the causes observationally requires independent constraints on gas, turbulence and grain properties.
    

**4.6 · Gravitational Collapse of Planetesimals**

- **§4.6.1, pp. 167–170, razor-thin sheet.** Where does the (|k|) in the self-gravity term come from? Work through the potential above and below the sheet and integrate Poisson’s equation across (z=0). Why must changing the sign of (k) leave the gravitational response unchanged? **99%** — The boundary condition and the symmetry fix the result for a razor-thin sheet.
    
- **§4.6.1, pp. 170–171, Eq. 4.109 and Fig. 4.6.** If self-gravity favors collapse, why are both the longest and shortest wavelengths stable in the case with a finite unstable band? Identify the stabilizing term at each end before minimizing (\omega^2(k)). **98%** — The answer follows directly from the dispersion relation. The numerical threshold depends on the fluid treatment of the particle layer.
    
- **§4.6.2, pp. 172–174, Goldreich–Ward scenario.** Settling raises the midplane dust _volume_ density while leaving the dust _surface_ density unchanged in a vertical column. How, then, does settling help the layer reach (Q<1)? Which velocity dispersion enters (Q), and which one sets the layer thickness? **95%** — The two dispersions and the surface density are well defined. Relating radial and vertical dispersions requires an assumption about their anisotropy.
    
- **§4.6.3, pp. 173–176, Fig. 4.8.** Can a magnetically dead midplane generate its own turbulence as dust settles? Why does adding dust make the midplane mixture rotate closer to Keplerian speed, and where does the resulting vertical shear become strongest? **93%** — The source of shear follows from pressure support and dust loading. The instability threshold and saturated layer thickness depend on stratification, rotation and particle coupling.
    

**4.7 · Streaming Instability**

- **§4.7.1, pp. 176–177, gas and particle momentum equations.** Drag dissipates relative motion. How can it also participate in an instability? What maintains the background drift, and what happens to the feedback if particles feel gas drag but the gas is prevented from responding to the particles? **95%** — The energy source and role of drag backreaction follow from the coupled equations. Quantitative growth rates require specifying the mode and particle loading.
    
- **§4.7.2, pp. 177–179, Roche density and Fig. 4.9.** Three thresholds appear close together: linear instability, strong particle clumping and gravitational collapse. Which one does (Z_{\rm crit}) in Fig. 4.9 describe? Also, (Z) is a column ratio, whereas the Roche condition uses a local volume density. How do simulations connect them? **90%** — The quantities and the figure’s stated meaning are identifiable. The mapping from column abundance to peak clump density is a nonlinear simulation result.
    
- **§4.7.2, pp. 177–179, tidal argument.** Why does the estimated Roche density depend on orbital frequency but lose its explicit dependence on clump radius? If a clump crosses this density only briefly, what timescale would I compare with its lifetime? **95%** — The radius cancellation and collapse timescale follow analytically. The lifetime of a turbulent concentration requires dynamical information.
    

**4.8 · Pathways to Planetesimal Formation**

- **pp. 178–180, Fig. 4.10 and chapter synthesis.** Which step actually creates a bound object? A pressure trap can collect pebbles, streaming can concentrate them further, and self-gravity can bind a clump. If I observe a bright dust ring, which of those steps can I infer from the ring alone? **88%** — The physical distinction is clear. The inference from a particular ring depends on optical depth, grain properties and gas kinematics.
    
- **p. 180, transition to Chapter 5.** The next chapter starts with a smooth radial distribution of planetesimals. What if they formed mainly in narrow rings? At fixed total solid mass, which quantity in the subsequent growth calculation would change first? **90%** — The immediate change in local planetesimal surface density is straightforward. Later growth depends on how rapidly the ring spreads and embryos stir it.
    

**4.9 · Further Reading**

- **p. 180, reading note.** When comparing Blum & Wurm, Chiang & Youdin, and Johansen et al., keep track of what each result measures: a collision outcome in an experiment, the onset of a linear instability, or the appearance of a bound clump in a simulation. Which evidence supports each step in Fig. 4.10? **90%** — The evidence types can be distinguished. An exhaustive comparison would require tracing the reviews back to individual experiments and simulations.

1. **§4.2.2, pp. 147–149 · Settling and dead zones.** Suppose we could measure the dust-layer thickness for several grain sizes at the same radius. Could we distinguish a genuinely quiet midplane from one intermittently stirred by the active layers above it? Could both produce the same size-dependent thicknesses but very different grain collision speeds?  
    **Confidence 65%.** A thickness measurement constrains the accumulated effect of vertical transport. Recovering the timing and spatial correlations of the motions that produced it is a much harder inverse problem.
    
2. **§§4.3.2–4.3.4, pp. 154–158 · Identifying a dust trap.** If a bright dust ring lies at a _measured gas-pressure maximum_, what observation would tell us that pebbles are currently converging there? Could an old concentration remain visible after the pressure maximum has weakened enough for pebbles to leak through?  
    **Confidence 65%.** The pressure profile constrains the direction of pressure-driven drift. Establishing the present pebble flux also requires gas advection, diffusion, particle sizes and some constraint on the ring’s history.
    
3. **§4.5.2, pp. 162–163 · Rare collisions.** Could two dust populations with the same mean collision speed and the same nominal fragmentation threshold have opposite outcomes, with one remaining near the fragmentation barrier while the other produces a few much larger seeds? How well would we need to know the tails of the collision-speed distribution to tell which outcome to expect?  
    **Confidence 65%.** I can explain how rare collisions could matter. Predicting whether even one seed survives requires both the probability of a favorable collision sequence and the number of particles that get to attempt it.
    
4. **§§4.6.3–4.7, pp. 173–178 · Which instability acts first?** As a dust layer settles in an otherwise quiet disk, it builds vertical shear and increases the midplane dust-to-gas ratio at the same time. Can we predict whether Kelvin–Helmholtz stirring halts settling before streaming instability produces dense filaments, or whether both develop together?  
    **Confidence 60%.** Comparing linear growth rates is a starting point. Each instability changes the vertical structure and particle concentration that determine the growth of the other, so their nonlinear competition matters.
    
5. **§4.7.2, pp. 177–179 · What should count toward \(Z_{\rm crit}\)?** Figure 4.9 gives a threshold as a function of stopping time. Suppose most of the solid mass is in tightly coupled grains, with a small fraction in larger pebbles. Which mass should I count when placing that disk on the figure? Could two disks with the same total \(Z\) and the same mass-weighted stopping time fall on opposite sides of the clumping threshold?  
    **Confidence 65%.** The figure gives a specific simulation-based criterion. Reducing a full size distribution to one representative stopping time can discard the relative drift and backreaction of the different particle populations.
    
6. **§§4.7.2–4.8, pp. 177–180 · What sets a planetesimal’s birth mass?** The Roche-density argument tells us how dense a clump must be to resist stellar tides, but its radius cancels out. **Where does a preferred mass enter?** Is it set by the spacing of streaming filaments, fragmentation along a filament, or the later collapse and breakup of an individual cloud?  
    **Confidence 60%.** I can show exactly why a density threshold supplies no mass scale. Identifying which length scale survives into the birth-mass distribution requires following concentration, self-gravity and collapse across different scales.
7. **§§4.3.2 and 4.7, pp. 154–155, 176–179. Where in a pressure trap should the first planetesimals form?**  
    At the center of the trap, pebbles accumulate, but the radial pressure gradient passes through zero. On the flanks, the pressure gradient still drives relative motion between gas and solids, but the pebble concentration may be lower. **Would the first bound clumps appear at the pressure peak or offset from it?** For a smooth, long-lived bump fed by inward-drifting pebbles, I’m unsure even which location I would predict first.
    
8. **§§4.5.2–4.5.4, pp. 162–166. Does making aggregates stickier always help the _first_ large seed form?**  
    Imagine that a fraction of the collisions that used to bounce now stick, with everything else about the collision model held fixed. My first instinct is that this should shorten the wait for a large seed. But those extra mergers also change the population of small projectiles available for the largest aggregates to sweep up. **Could increasing the sticking probability actually delay the first body to cross a chosen size in a finite annulus?** I’m unsure whether that reversal is physically possible here or whether my reservoir argument is misleading.
    
9. **§§4.6.2 and 4.7.2, pp. 172–173, 177–179. After a pebble cloud becomes bound, what decides whether it makes one planetesimal or a binary?**  
    Imagine two bound clouds with the same mass, radius and total angular momentum. In one, most of the angular momentum resides in the outermost pebbles. In the other, it is distributed throughout the cloud. **Is the first cloud more likely to shed its outskirts and leave a single body, while the second forms a binary?** I’m unsure whether that intuition survives angular momentum redistribution during collapse. This is the question I find most interesting immediately after Armitage’s Roche-density argument.

# Chapter 5

**5.1 · Physics of Collisions**

- **§5.1.1, pp. 182–183, gravitational focusing.** Which speed goes into the focusing factor: the approach speed far from the pair, or the impact speed at contact? Derive the grazing impact parameter using energy and angular momentum conservation. Where do the _sum of the masses_ and the _sum of the radii_ enter? **99%** — The isolated two-body calculation fixes all four quantities. The result applies while stellar tides can be neglected during the encounter.
    
- **§5.1.2, pp. 183–185, Hill velocity.** Why do we compare the random encounter speed with (v_H=\Omega r_H) to decide whether shear matters, but compare it with (v_{\rm esc}) to estimate gravitational focusing? Could an encounter be dispersion dominated and still strongly focused? **98%** — These speed scales come from different physical comparisons. The transition near (v_H) is gradual.
    
- **§5.1.2, pp. 185–186, Fig. 5.3.** Why can a planetesimal starting almost on the protoplanet’s orbit turn around on a horseshoe trajectory, while one starting farther away enters the Hill sphere? Small initial separation in semimajor axis seems like a poor proxy for collision probability. **95%** — The behavior follows from the rotating three-body dynamics. Exact encounter boundaries generally require integrating trajectories.
    
- **§5.1.3, pp. 186–189, Figs. 5.4–5.5.** What is the difference between shattering a target and dispersing its fragments? If an impact breaks the entire target but gravity reassembles most of its mass, which threshold has the impact crossed? Why does the disruption curve have a minimum with size? **95%** — The definitions and the competition between strength and gravity are clear. The location of the minimum depends on material and impact conditions.
    

**5.2 · Statistical Models of Planetary Growth**

- **pp. 190–191, Eqs. 5.18–5.22.** Why do eccentricity and inclination have Rayleigh distributions while the random velocity components can be Gaussian? And when the text gives several definitions of “random velocity,” which one should enter a collision between _two_ moving planetesimals? **96%** — The distributions follow from the assumed component statistics. Pairwise encounter speeds also depend on the orbital distributions of both populations.
    
- **§5.2.1, pp. 191–192, Eq. 5.28.** I would expect faster planetesimals to hit a protoplanet more often. In the geometric part of the accretion rate, where did the explicit encounter speed go? Check how increasing the velocity dispersion also changes the layer thickness and midplane number density at fixed (\Sigma_p). **98%** — The cancellation can be derived under the assumed relation between vertical and encounter speeds. An anisotropic swarm changes that relation.
    
- **§5.2.1, pp. 192–193, comparing two growing bodies.** A larger body gaining more kilograms per year does not by itself show runaway growth. Does its _fractional_ growth rate also increase with mass? What was held fixed about the surrounding planetesimals when deriving that result? **98%** — Comparing (d\ln M/dt) for the two bodies answers this within the model. Self-consistent stirring changes the velocity dispersion used in the comparison.
    
- **§5.2.2, pp. 193–195, Eqs. 5.40–5.43.** What fraction of the material that flows _into the Hill sphere_ actually hits the protoplanet? Keep three quantities separate in the derivation: the feeding-zone width, the incoming mass flux, and the probability of collision after entry. **95%** — The model separates these steps explicitly. A precise collision probability depends on the incoming trajectories and inclinations.
    
- **§5.2.2, pp. 195–197, Fig. 5.7.** As the planetesimal layer becomes thinner, when does an encounter rate based on a three-dimensional cross-section cease to work? Which length should be compared with the layer thickness: the body’s physical radius, the focused collision radius, or the Hill radius? **95%** — The relevant comparison can be identified for each step of the encounter. The crossover requires more care than the limiting scalings.
    
- **§5.2.3, pp. 197–198, isolation mass.** Why does (M_{\rm iso}) scale as (\Sigma_p^{3/2}) rather than linearly with the available surface density? The feeding-zone width itself grows with embryo mass. How would this argument change for the narrow planetesimal ring considered at the end of Chapter 4? **95%** — The standard exponent follows from a short self-consistency calculation. A finite ring requires specifying its width and whether material can enter it.
    

**5.3 · Velocity Dispersion**

- **pp. 198–199, equilibrium assumption.** Before setting stirring equal to damping, should I compare their relaxation time with the protoplanet’s growth time? If the embryo doubles its mass before the swarm adjusts, which velocity dispersion belongs in the accretion rate? **95%** — The timescale test is well defined. The actual dispersion away from equilibrium requires solving its time evolution.
    
- **§5.3.1, pp. 199–201, viscous stirring.** How can gravitational encounters heat a swarm when gravity conserves energy? Follow the energy source back to differential orbital motion. Also, why do many distant encounters enter through a Coulomb logarithm, and what sets its upper and lower impact parameters in a disk? **95%** — The energy source and logarithmic integral are derivable. The physical cutoffs depend on disk thickness, encounter speed and the validity of the weak-scattering approximation.
    
- **§5.3.2, pp. 202–203, Fig. 5.10.** Can gravitational scattering increase the random energy of the population while reducing the velocity dispersion of its most massive members? In the figure, what would count as evidence for _full_ energy equipartition rather than simply slower motion of the heavier bodies? **96%** — Stirring and energy exchange between mass groups can be distinguished analytically. How closely the swarm approaches equipartition depends on its evolution.
    
- **§5.3.3, pp. 203–204, gas drag.** If drag has already damped a planetesimal’s eccentricity and inclination almost to zero, what relative velocity with the gas remains? Connect this limit to the headwind and radial drift in §4.3. **98%** — The residual velocity follows from gas pressure support. The numerical damping and drift rates depend on particle size and the drag law.
    
- **§5.3.4, pp. 204–205, Eqs. 5.75–5.77.** The criterion for collisional damping to beat gas drag contains (\Sigma_p/\Sigma). Does the numerator count _all_ solids, or only the planetesimals participating in these collisions? Could concentrating planetesimals in a ring, or removing gas, reverse the ordering of the two damping times? **96%** — The surface densities and scaling are explicit. Applying the criterion requires checking the assumed velocity distribution and weak gravitational focusing.
    
- **§5.3, p. 205, final paragraph before §5.4.** A large planetesimal can couple weakly to gas through aerodynamic drag and still be stirred by the _gravity_ of gas-density fluctuations. In an MRI-quiet midplane, what determines whether fluctuations from elsewhere in the disk can excite its eccentricity? **85%** — The forcing mechanism is clear. Its strength depends on the amplitude, spatial scale and lifetime of the gas-density fluctuations.
- **§5.1.3, pp. 186–189 · Does a disruptive impact actually remove mass from a growing embryo’s reservoir?** The disruption criterion uses the mass of the largest remnant. If much of the remaining debris stays on nearby stellar orbits, when will it be reaccreted, and when will gas drag carry it out of the feeding zone first? Could an initially disruptive collision ultimately _accelerate_ growth by producing easier-to-accrete fragments?  
    **Confidence 65%.** The immediate collision outcome and the eventual fate of the debris are different calculations. Predicting the latter requires the fragment size and velocity distributions, gas drag and the probability of subsequent capture.
    
8. **§§5.2.1–5.2.3, pp. 191–198 · Isolation mass in a birth ring.** Suppose streaming instability makes planetesimals in a ring narrower than an embryo’s nominal feeding zone. The ring’s mass gives an obvious upper bound for a closed reservoir. **What determines whether one embryo acquires most of that mass or several embryos divide it?**  
    **Confidence 60%.** The standard isolation-mass calculation counts accessible material. It does not determine how competing embryos partition that material as they stir the ring, scatter bodies and modify one another’s feeding zones.
    
9. **§§5.2.1 and 5.3.2, pp. 191–193 and 202–203 · Which relative velocities control growth?** If two planetesimal swarms have the same rms eccentricity and inclination, could their embryo growth rates differ substantially because one has more _low-speed encounters_? How could we tell when inserting a single rms speed into the gravitational-focusing factor gives a misleading accretion rate?  
    **Confidence 68%.** I can derive how encounter speeds are weighted in the dispersion-dominated limit. The slow encounters that make this question interesting can enter the shear-dominated regime, where encounter geometry and orbital correlations also affect the answer.
    
10. **§5.3, pp. 198–205 · Can planetesimal stirring reveal a magnetically quiet midplane?** If gas drag is damping eccentricities but planetesimals remain dynamically excited, could we distinguish stirring by embedded embryos from gravitational forcing by gas-density fluctuations? Would their dependence on planetesimal size or height above the midplane leave distinguishable signatures?  
    **Confidence 60%.** Both mechanisms can contribute to the same velocity dispersion, and size-dependent damping reshapes either signal. A convincing diagnostic would require predictions for a population of bodies across sizes and heights.
11. **§§5.1.3, 5.2.1 and 5.3.2, pp. 186–193, 202–203. In a dynamically cold planetesimal ring, does starting slightly larger actually make a body more likely to become the first embryo?**  
    Consider two seeds in the same narrow ring. One is slightly more massive, but the smaller one starts on a more circular, coplanar orbit. Mass favors stronger gravitational focusing. A colder orbit can favor slower encounters and more time in the dense planetesimal layer. **If the smaller seed initially accretes faster, does dynamical friction tend to erase that advantage before the mass ranking reverses, or can the initially smaller seed overtake and retain the lead?** I’m unsure which feedback wins, even qualitatively, for two nearly equal seeds.

## §5.4 · Regimes of Planetesimal-Driven Growth

**1. pp. 206–207, Fig. 5.11.** Suppose I have the mass of every body at every simulation output. What would I actually plot to identify the transition from runaway to oligarchic growth? The largest embryo can keep pulling ahead of the typical *planetesimal* even while a smaller *embryo* starts catching up with it. Comparing the leader with the median body and comparing it with the runner-up might tell different stories. **Confidence 90%.**

A *planetesimal* is a member of the population of small solid bodies available for accretion. An *embryo* is a body that has grown massive enough for its gravity to influence encounters with that population. The relevant measure of growth is the fractional rate, $\dot M/M$. A body that gains twice as much mass per orbit as another body will still fall behind in relative terms if it started out ten times more massive.

For two bodies, the exact diagnostic is
$$
\frac{d}{dt}\ln\frac{M_1}{M_2}
=\frac{\dot M_1}{M_1}-\frac{\dot M_2}{M_2}.
$$
I would plot that quantity for **neighboring embryos**, and separately plot each embryo’s mass relative to the typical planetesimal mass in its feeding zone. In runaway growth, a leader’s fractional advantage amplifies the initial mass difference. In oligarchic growth, embryos dominate their local surroundings and their gravity stirs the remaining planetesimals. The resulting increase in encounter speed weakens gravitational focusing. Thus a leading embryo can continue pulling away from the swarm while its mass ratio to a neighboring embryo declines. To identify *why* the transition happened, I would also plot the local planetesimal velocity dispersion. [Kokubo & Ida 1998](https://scixplorer.org/abs/1998Icar..131..171K)

**2. p. 207, local stirring.** Imagine two embryos close enough to stir the same planetesimals but far enough apart to accrete mostly from separate feeding zones. Does the larger embryo suppress its neighbor’s growth before its own growth becomes self-limiting? **Confidence 60%.**

A *feeding zone* contains orbits from which an embryo can accrete material. Gravitational stirring has a different requirement: a passing body only needs to be deflected. A planetesimal can therefore acquire eccentricity from one embryo and later encounter another. This matters because the approximate gravitational-focusing factor for an isolated two-body encounter is $1+v_{\rm esc}^2/v_\infty^2$, where $v_\infty$ is the relative speed before close approach and $v_{\rm esc}$ is the mutual escape speed at contact. Stirring increases $v_\infty$, reducing the cross section for collision.

The uncertainty is **which embryo encounters the stirred bodies next**. A larger embryo can scatter many planetesimals yet continue accreting from a relatively cold population, or it can repeatedly encounter the very bodies it heated. Two local measurements of surface density would not distinguish those histories. I’m unsure whether the neighboring embryo or the larger embryo would experience the first appreciable reduction in growth in the configuration posed here.

## §5.5 · Coagulation Equation

**3. p. 208, Eqs. 5.80–5.81.** What exactly is $f$ a fraction *of*? Setting $k=1$ gives $n_1/n_0=f^2$, while summing the geometric series gives $N/n_0=f$, where $N=\sum_k n_k$. So $n_1/N=f$ as well. The fraction of the *current population* that consists of untouched monomers and the fraction of the *original monomers* that remain untouched are different. Which does the sentence below Eq. 5.81 intend? **Confidence 99%.**

A *monomer* here is one original body of mass $m_1$. A body in bin $k$ has mass $km_1$, and $n_k$ is the number of such bodies. The model starts with $n_0$ monomers and allows only mergers. Every collision reduces the total number of bodies by one while conserving total mass. An object in the smallest bin must therefore be an original monomer that has never collided.

The printed solution is $n_k=n_0 f^2(1-f)^{k-1}$. Setting $k=1$ gives $n_1=n_0f^2$. Summing over $k$ gives $N=n_0f$. For a concrete example, take $n_0=100$ and $f=1/2$. The solution then describes **50 current bodies, of which 25 are untouched monomers**. Half of the current bodies are untouched monomers, while one quarter of the original monomers survive untouched. The equation settles the interpretation: $f$ is correct with the *current total count* in the denominator. If the sentence is read as referring to the survival fraction of the initial monomers, the expression is $f^2$.

**4. pp. 207–210, footnote 4 and Fig. 5.13.** Suppose the high-mass tail assigns an expected $0.1$ bodies to an annulus above some embryo mass. Does that tail describe one unusually massive body in a few systems, or several massive bodies in still fewer systems? Would the distinction change when we expect the *first* embryo to appear? **Confidence 65%.**

An *annulus* is a radial band of the disk. The *high-mass tail* is the sparsely populated end of its mass distribution. The coagulation equation represents the population continuously, so a fractional count is permissible even though a particular annulus contains an integer number of bodies. Footnote 4 flags precisely where this approximation becomes delicate.

Let $X$ denote the number of bodies above a threshold at a given time. Two illustrative populations give the same $\langle X\rangle=0.1$. In the first, 10% of annuli contain one embryo and the rest contain none. In the second, 1% contain ten and the rest contain none. The probability that an annulus already contains an embryo differs by a factor of ten. These examples make a mathematical point; neither is a prediction for disks. To obtain the first-embryo time one needs the probability that the threshold has been crossed by each time. A mean mass spectrum alone does not supply that probability.

## §5.6 · Pebble Accretion

**5. §5.6.1, pp. 212–213, Fig. 5.15.** The approach speed due to shear depends on impact parameter $b$. Can close encounters with one planet be headwind dominated while more distant encounters with the *same* planet are shear dominated? When we assign a whole planet to one regime, are we evaluating the two speeds at the largest $b$ that still allows capture? **Confidence 95%.**

The *impact parameter* $b$ is the incoming trajectory’s offset from the planet before strong deflection. The *headwind* arises because an outward gas-pressure force lets the gas orbit more slowly than a body on a circular Keplerian orbit. A tightly coupled pebble shares much of that gas motion. *Keplerian shear* adds a second relative velocity because material orbiting at a different radius has a different angular frequency.

In Armitage’s local estimate, the shear speed has magnitude $3\Omega_{\rm K}|b|/2$, while $v_{\rm hw}$ is approximately constant across the encounter region. The two are equal at
$$
|b|=\frac{2v_{\rm hw}}{3\Omega_{\rm K}}.
$$
Thus the **same planet** can experience both kinds of encounter. When estimating its accretion rate, the relevant comparison is at the characteristic capture width: trajectories much farther out contribute little even if their approach is strongly shear dominated. This is how a statement about the velocity of individual trajectories becomes a statement about a planet’s accretion regime. [Ormel & Klahr 2010](https://scixplorer.org/abs/2010A%26A...520A..43O)

**6. §5.6.2, pp. 213–215, especially Eq. 5.94.** Why can *stronger* gas drag make a pebble harder to accrete? A shorter stopping time helps the pebble dissipate its encounter energy, yet it also lowers the terminal speed at which it can settle toward the planet. For a fixed incoming trajectory, is there a range of stopping times for which both requirements are satisfied? **Confidence 95%.**

The *stopping time* $t_{\rm fric}$ measures how rapidly drag damps the pebble’s velocity relative to the gas. The *encounter time* $t_{\rm enc}\simeq 2b/v_\infty$ is the time available for substantial deflection. Here *settling* means motion toward the **planet** through the surrounding gas. At distance $b$, planetary gravity gives an acceleration $GM_p/b^2$. Balancing that acceleration against linear drag gives a terminal settling speed $v_{\rm settle}\simeq (GM_p/b^2)t_{\rm fric}$.

Armitage requires both $t_{\rm fric}<t_{\rm enc}$ and $b/v_{\rm settle}<t_{\rm enc}$. At fixed $b$ and $v_\infty$, these give the approximate window
$$
\frac{b^3}{GM_p\,t_{\rm enc}}<t_{\rm fric}<t_{\rm enc}.
$$
Above the upper bound, drag has too little time to alter the encounter. Below the lower bound, the pebble follows the passing gas so closely that gravity cannot move it across the required distance before it is swept away. If the lower bound exceeds the upper one, that trajectory admits no settling-assisted capture in this estimate. [Ormel & Klahr 2010](https://scixplorer.org/abs/2010A%26A...520A..43O)

**7. §5.6.3, p. 216, Eq. 5.108.** The three-dimensional rate contains the local pebble *volume density*. If I let the pebble layer settle while keeping its surface density fixed, that formula predicts faster and faster growth. At what thickness does the planet already intercept the full vertical layer, and how should the rate behave beyond that point? **Confidence 98%.**

Surface density $\Sigma_{\rm peb}=\int \rho_{\rm peb}\,dz$ measures the total pebble mass per unit disk area. Settling puts that mass into a thinner layer of scale height $H_{\rm peb}$, increasing the midplane volume density. If the capture radius $b$ is small compared with $H_{\rm peb}$, a midplane planet samples a nearly uniform density over its capture cross section. Its rate is approximately $\pi b^2v_\infty\rho_{\rm peb}(0)$.

For $H_{\rm peb}\ll b$, the full vertical column already fits inside the capture region near its center. Seen from upstream, the planet intercepts a strip of width approximately $2b$, giving $\dot M_p\simeq 2b\,v_\infty\Sigma_{\rm peb}$. **At fixed $b$, $v_\infty$ and $\Sigma_{\rm peb}$, further settling no longer appreciably increases the rate.** The crossover is smooth because the column has a vertical density profile and the capture cross section has a curved edge. [Ormel & Klahr 2010](https://scixplorer.org/abs/2010A%26A...520A..43O)

**8. §5.6.4, pp. 216–217, pebble isolation.** An outer planet produces a pressure maximum while a smaller embryo continues growing interior to it. Which pebbles provide the inner embryo’s *last substantial mass supply*: the larger pebbles already interior to the new trap, or smaller grains that cross it and grow again? **Confidence 55%.**

*Pebble isolation* occurs when a growing planet perturbs the surrounding gas sufficiently to create a pressure maximum exterior to its orbit. Pebbles drifting through the disk tend to converge toward that maximum. The efficiency of the barrier depends on particle coupling and diffusion. This leaves two distinct sources of solids for an interior embryo: a **finite stock** already inside the trap when it forms, and a **continuing flux** of particles able to cross it. [Lambrechts, Johansen & Morbidelli 2014](https://scixplorer.org/abs/2014A%26A...572A..35L)

The quantity to compare is the mass **actually captured by the inner embryo** from each source. A large interior stock can drift past a small embryo with little capture. Conversely, a modest but persistent leakage flux can matter if the particles grow into efficiently captured sizes before they reach the embryo. Their ordering in radius matters: regrowth that occurs only *after* particles have passed the embryo contributes nothing to its growth on that passage. I’m unsure which source supplies the larger integrated mass.

## §5.7 · Final Assembly

**9. pp. 217–219, Fig. 5.16.** The onset of orbit crossing is linked to depletion of the small planetesimals that provide dynamical friction. Could the first disruptive embryo–embryo collision replenish that population enough to *postpone the next giant impact*? Or would its debris be reaccreted by the same pair too quickly to damp the wider system? **Confidence 55%.**

*Dynamical friction* is the systematic change in a massive body’s random velocity through gravitational encounters with a population of smaller bodies. An embryo on an excited orbit can transfer random kinetic energy to that population. Damping embryo eccentricities can reduce the radial overlap between neighboring orbits. *Orbit crossing* permits close encounters, although two crossing orbits need not put both bodies at their intersection simultaneously. [Kokubo & Ida 1998](https://scixplorer.org/abs/1998Icar..131..171K)

For impact-generated fragments to delay the next giant impact, they must survive long enough **and** occupy orbits that exchange momentum with the embryos at risk of colliding. A large debris mass confined near the impact remnant could have little effect on a neighboring pair. Debris spread across several embryo orbits could play a different role. The uncertain prediction is the sign of the effect on the **waiting time to the next impact**, which also depends on the orbital changes the first impact gives the survivors.

**10. pp. 218–219, Fig. 5.16.** How much radial mixing can I actually infer by looking at the sequence of orbital snapshots? An eccentric orbit can visit a wide range of radii while keeping the same semimajor axis. To establish where a final planet’s mass came from, would I need to tag each accreted body by its *initial* semimajor axis? **Confidence 98%.**

Three radii are easy to conflate here. The **instantaneous stellar distance** changes as a body moves along its orbit. The **semimajor axis** $a$ describes orbital energy and stays fixed on an unperturbed Keplerian orbit, even as the body travels from $a(1-e)$ to $a(1+e)$. The **origin radius** labels where a constituent of the final planet began. Fig. 5.16 uses semimajor axis on its horizontal axis. Its water-content shading adds compositional information, but several mixtures of source radii can have the same final water fraction.

A direct provenance diagnostic would assign each initial body a radial label and carry that label, weighted by mass, through every merger. For each final planet one could then plot the fraction of its mass contributed per interval of initial semimajor axis. A snapshot can show that the system’s orbital architecture changed. The provenance distribution answers the stronger question of **which material moved where**.

## §5.8 · Further Reading

**11. p. 219, reading note.** When comparing a coagulation calculation with an $N$-body calculation of the same annulus, look for a case where they agree on mean embryo mass. Do they also agree on the *scatter in the time of first runaway*? I’d like to know whether agreement on the mean survives this more demanding comparison. **Confidence 60%.**

A *coagulation calculation* evolves the abundance of bodies in mass bins using collision rates. A direct *$N$-body calculation* follows individual bodies and their gravitational encounters. Even with the same initial size distribution and surface density, changing the initial orbital phases can change the sequence of encounters. The first body to pull ahead samples an extreme of that sequence.

There is a practical issue in framing this comparison. One must define an event both calculations can identify, such as first crossing a specified mass threshold or first reaching a specified leader-to-background mass ratio. A deterministic coagulation calculation with identical inputs returns one crossing time. To compare scatter, its statistical formulation must also predict fluctuations, or it must be paired with a stochastic sampling scheme. I’m unsure whether such matched calculations agree on the distribution of first-runaway times. Agreement in mean embryo mass alone cannot decide it.

## Chapter 6 opening and §6.1 · Core Accretion

**12. pp. 220–223, Fig. 6.1.** This returns to your earlier “Why Earth mass?” question. At what point would we say an object has *started core accretion*? The first bound gas, an envelope containing a chosen fraction of the core mass, and the onset of rapid gas growth mark three different events. Which of them, if any, should appear as a recognizable transition in a planet’s mass history? **Confidence 90%.**

*Core accretion* names a formation pathway that begins with solid growth. The core can begin perturbing and binding nearby gas while the gas contributes very little to the planet’s mass. Armitage estimates this first condition by comparing the core’s surface escape speed with the disk sound speed. By contrast, calling an envelope “substantial” requires a convention such as choosing a particular $M_{\rm env}/M_{\rm core}$. Crossing that chosen fraction need produce no feature in a mass-versus-time curve.

*Hydrostatic* describes instantaneous force balance between gravity and a pressure gradient. A hydrostatic envelope can still gain mass slowly by cooling and contracting through a sequence of equilibria. Accelerating gas accretion is the event most naturally sought in the slope of $M_{\rm env}(t)$. Plotting core mass, envelope mass and their individual growth rates would distinguish these stages more clearly than plotting total mass alone. [Pollack et al. 1996](https://scixplorer.org/abs/1996Icar..124...62P)

**13. pp. 223–224, Eqs. 6.8–6.9.** The text says most of the envelope mass lies in a shell close to the core, then estimates it as $(4\pi/3)R_s^3\rho(R_s)$. Why does a *thin shell* give a volume of order the *whole core volume*? Starting from Eq. 6.8, I get a density scale height at the surface of $H_\rho=c_s^2R_s^2/(GM_p)$. Should the shell estimate be $4\pi R_s^2H_\rho\rho(R_s)$ when $H_\rho\ll R_s$? **Confidence 98%.**

Here $R_s$ is the solid-core radius, $c_s$ is the isothermal sound speed, and $M_p$ is treated as the constant mass sourcing gravity. Define $R_B=GM_p/c_s^2$. The printed profile has $\ln\rho=\mathrm{constant}+R_B/r$. The *density scale height* is the distance over which density changes by a factor of approximately $e$ locally. At the surface,
$$
H_\rho=\left|\frac{d\ln\rho}{dr}\right|^{-1}_{R_s}
=\frac{R_s^2}{R_B}.
$$

There is a direct check. Write $r=R_s+x$. If $H_\rho\ll R_s$, then over a few scale heights, $r^2\simeq R_s^2$ and $\rho\simeq\rho(R_s)e^{-x/H_\rho}$. The mass integral over that inner region becomes
$$
M_{\rm inner}\simeq
4\pi R_s^2\rho(R_s)\int_0^\infty e^{-x/H_\rho}\,dx
=4\pi R_s^2H_\rho\rho(R_s).
$$
**Yes: this is the leading thin-shell estimate under the stated assumptions.** The use of infinity in the integral extends the *local exponential approximation* after its contribution has become negligible. To identify $M_{\rm inner}$ with the entire envelope mass, one must still check the large volume of lower-density gas farther out. If the inner shell dominates, Eq. 6.9 exceeds its mass estimate by a factor $R_s/(3H_\rho)$. That factor can be large in the very limit invoked to motivate a thin shell.

**14. pp. 224–225, Fig. 6.2.** The two curves compare an isolation mass with the mass needed to sustain a substantial envelope. Where does *time* enter this plot? Even if the feeding zone contains enough solids, could the core reach the crossing mass only after the gas has dispersed? **Confidence 98%.**

The classical planetesimal *isolation mass* estimates how massive an embryo could become by consuming the solids accessible in its feeding zone. That is a local inventory calculation. It differs from the **pebble isolation mass** in §5.6.4, which concerns the planet’s ability to alter the gas pressure profile and filter drifting pebbles. The other curve in Fig. 6.2 comes from an envelope structure calculation at assumed disk conditions. Neither ordinate is a growth rate.

Where $M_{\rm iso}$ exceeds the envelope threshold, the solid inventory passes a necessary budget test *within this model*. The timing test is separate: integrate $dM_{\rm core}/dt$ until the core reaches the relevant mass, while allowing the disk conditions and available gas to evolve. Two disks could give the same pair of curves at one epoch but deliver solids at very different rates. The snow-line crossing in the figure therefore has a narrower interpretation than a predicted boundary between terrestrial and giant planets. [Pollack et al. 1996](https://scixplorer.org/abs/1996Icar..124...62P)

**15. pp. 221–225, connection to §5.6.4.** Could an *exterior* planet reaching pebble isolation help an *interior* core begin rapid gas accretion? Cutting off pebbles deprives the inner core of mass, but it also removes a source of heat from its envelope. For a core that already has substantial gas, I’m unsure which consequence matters first. **Confidence 55%.**

Accreting solids add gravity and supply heat. If material falls to a core of mass $M_{\rm core}$ and radius $R_s$, its available gravitational energy per unit mass is of order $GM_{\rm core}/R_s$. The corresponding accretion luminosity is $L_{\rm solid}\simeq GM_{\rm core}\dot M_{\rm core}/R_s$ when most energy is deposited near the core. An envelope must transport this energy outward. Reducing the solid supply can therefore reduce the heat input while leaving the already assembled core in place. Models have examined how shutting off pebble accretion changes the thermal evolution of the planet that reaches pebble isolation. [Lambrechts, Johansen & Morbidelli 2014](https://scixplorer.org/abs/2014A%26A...572A..35L)

The question adds a second planet. The outer planet sets the filtering time, while the inner planet has its own core mass, envelope entropy, and remaining local solids at that instant. If the inner envelope was already receiving little heat from pebbles, filtering removes little heat. If pebble deposition dominated its luminosity, the same decline in flux could matter greatly. I’m unsure whether an exterior planet can advance the onset of rapid gas growth for an interior neighbor under plausible conditions.

## §6.1.1 · Core/Envelope Structure

**16. pp. 226–227, Eqs. 6.14–6.15.** The argument on p. 226 draws attention to the large radiative flux near the core, $L/(4\pi r^2)$. But the explicit $r^{-2}$ disappears from $\nabla_{\rm rad}$ when the temperature equation is divided by hydrostatic balance. Can I infer that convection starts near the core from the flux argument alone? Which radial profiles actually decide where $\nabla_{\rm rad}$ first exceeds $\nabla_{\rm ad}$? **Confidence 98%.**

Luminosity $L(r)$ is the energy per unit time passing through a sphere. Flux is that luminosity per unit area. If the luminosity originates at the core, the same power passes through smaller areas deeper in the envelope. Radiative diffusion then requires a steeper dimensional temperature gradient $|dT/dr|$, all else equal. Convective stability, however, compares the temperature change **per pressure change** with that of an adiabatically displaced parcel. Gravity also steepens the pressure gradient inward.

Dividing the diffusion equation by hydrostatic balance gives Armitage’s Eq. 6.15,
$$
\nabla_{\rm rad}
=\frac{3\kappa_R L(r)P(r)}
{64\pi\sigma_{\rm SB}G M(r)T(r)^4}.
$$
Here $\kappa_R$ is the Rosseland mean opacity, $M(r)$ the enclosed mass, and $\sigma_{\rm SB}$ the Stefan–Boltzmann constant. For uniform composition, one compares this quantity with the local adiabatic gradient from the equation of state. **The small area near the core, by itself, cannot locate the onset of convection.** The radial changes in opacity, pressure, temperature, luminosity and enclosed mass determine the comparison. [Rafikov 2006](https://scixplorer.org/abs/2006ApJ...648..666R)

**17. pp. 227–229, Fig. 6.3 and Eq. 6.22.** Suppose incoming solids dissolve over a narrow range of depths. They deposit heat there and change the molecular-weight profile there. Could the *same deposition layer* develop a convective region on one side and a compositionally stable boundary on the other? If it does, which boundary moves as more solids arrive? **Confidence 60%.**

The parcel in Fig. 6.3 is displaced slowly enough to reach pressure balance with its surroundings, but quickly enough to exchange little heat and retain its composition. Its density at the new pressure depends on both its temperature and its mean molecular weight $\mu$. At equal pressure and temperature, a parcel with larger $\mu$ is denser. Consequently, heavy material concentrated deeper in the envelope can stabilize a layer against overturning.

In the book’s notation, the threshold for overturning is
$$
\nabla_T>\nabla_{\rm ad}+\frac{\phi}{\delta}\nabla_\mu,
\qquad
\nabla_\mu=\frac{d\ln\mu}{d\ln P}.
$$
Pressure increases inward. Imagine, specifically, a **local peak in $\mu$** at the deposition depth. Approaching the peak from outside, $\mu$ increases inward, so $\nabla_\mu>0$ and the composition gradient stabilizes the outer flank. Continuing inward past the peak, $\mu$ falls, so the composition term changes sign. This gives a concrete reason the two flanks could respond differently even before accounting for deposited heat. What I’m unsure of is whether continuing deposition maintains that peak once one flank starts mixing, and hence which boundary would migrate.

**18. pp. 229–230, Eqs. 6.28–6.30.** When measuring envelope mass in a three-dimensional simulation, should I count every gas parcel inside $\min(r_{\rm acc},r_H)$? Suppose that mass stays constant over many orbits, but tracer particles show that most of the gas has been replaced. Would a hydrostatic model using that enclosed mass predict the cooling of the gas that the planet *retains*? **Confidence 65%.**

The accretion or Bondi radius $r_{\rm acc}=GM_p/c_s^2$ compares planetary gravity with the disk gas’s thermal energy scale. The Hill radius $r_H=a(M_p/3M_\star)^{1/3}$ compares planetary gravity with the stellar tide. Armitage takes the smaller radius as the location where a spherical structure model matches the nebular pressure and temperature. That choice specifies **where to impose boundary conditions**. A three-dimensional fluid calculation can also measure **who crosses that boundary**. [Ormel, Shi & Kuiper 2015](https://scixplorer.org/abs/2015MNRAS.447.3512O)

Counting every cell inside the radius gives a well-defined *instantaneous enclosed mass*. Equal inflow and outflow can keep it constant while replacing the gas. Tracers supply the missing *residence times*. For cooling, the important comparison is between the exchange time at each depth and the time the gas there needs to lose thermal energy. Rapid replacement confined to a tenuous exterior can coexist with a slowly cooling, persistent interior. Exchange reaching the depths that control the heat loss would change the interpretation of the same enclosed mass. **The diagnostic I would want is a residence-time profile alongside an entropy profile**: together they ask whether the gas losing entropy is still part of the envelope later.
