# Model limits — LAB 26 Mechanical Vibrations & Rotordynamics Lab

Developer: MURTAZA — المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

Educational only. No real measurements are claimed; the CSV sample is explicitly labelled synthetic, and user CSV data is analysed locally on the device only.

- **SDOF / harmonic / base**: linear spring, viscous damping, lumped mass. Settling time ts ≈ 4/(ζωn) is a labelled 2% approximation. Transmissibility formulas assume steady-state harmonic motion; isolation (TR<1) requires r>√2.
- **2DOF**: undamped modal analysis of a 2-mass chain (k1 to ground, k2 coupling). Den Hartog absorber tuning is a labelled simplified approximation for an undamped main system under harmonic excitation.
- **Beams**: Euler–Bernoulli, slender uniform beam, no shear deformation, rotary inertia, axial load or damping. βL values are the exact characteristic roots listed in the page. Static stiffness: cantilever tip 3EI/L³, simply supported centre 48EI/L³, fixed–fixed centre 192EI/L³, fixed–pinned centre 768EI/(7L³).
- **Jeffcott rotor**: labelled simplified model — rigid disc, massless shaft, isotropic supports, external viscous damping, small eccentricity. Not a bearing, gyroscopic, seal, or instability analysis. The ±20% separation band is a labelled rule of thumb, not a certified criterion.
- **Balancing**: influence-coefficient method assuming linearity, constant speed and one consistent phase reference; two-plane version is labelled simplified. Verify instrument angle conventions before fitting masses on real machines.
- **CSV analysis**: assumes one dominant mode and clean positive peaks. ζ from log-peak regression; decay-fit RMSE uses A·e^(−ζωn·t)·cos(ωd·t) anchored at the first peak. Acceleration input yields valid fn/ζ but displacement amplitude is not inferred. Strict validation: strictly increasing time, finite bounded values, well-formed quoting, ≤20000 rows.
