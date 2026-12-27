## Procedure

1. Open the **Half-wavelength Capacitively Coupled Microstrip Linear Resonator** simulation. Review **Concept**, **Formulas** and **Why 50 Ω?**, then select **Design and Simulation**.

2. In **Design Parameters**, click **Reset** to restore the default values. Keep resonator width (W) at 3 mm, length (L) at 22 mm, substrate height (h) at 1.6 mm, relative permittivity (εᵣ) at 9.8, loss tangent (tan δ) at 0.002, coupling gap (g) at 0.4 mm, feed line width (Wf) at 1.6 mm and feed line length (Lf) at 10 mm. Keep the frequency sweep at 0.5–6 GHz with 201 points.

3. Examine **3D View**, **Top View** and **Cross-section** under **Geometry preview**. Identify the central resonator, the two feed lines, the coupling gaps, the substrate and the ground plane. Drag to rotate the 3D view and use +/− to zoom.

4. Observe **Live design values** and click **Run Simulation**. In **Results**, record the coupled peak frequency, S₂₁ and S₁₁ at the peak, insertion loss, 3 dB bandwidth and loaded Q. Compare the coupled peak frequency with the bare λ/2 frequency and note the series gap capacitance.

5. Open **S-parameters** under **Results & Analysis**. Identify the fundamental transmission peak and the corresponding reflection dip. Use **Fundamental zoom** to examine the peak closely and locate the frequencies approximately 3 dB below peak S₂₁. Switch back to **Full sweep** and observe the higher-order resonances.

6. Switch between **Unwrapped** and **Wrapped** in the S₁₁ phase plot. Observe the phase-wrap boundaries. Open **Smith Chart** and examine the reflection-coefficient locus and the fundamental transmission peak marker.

7. Open **Group Delay** and compare the group delay near the fundamental and higher-order resonances.

8. Open **Standing Waves** and observe the normalized voltage and current distributions at the fundamental peak. In **Field Distribution**, compare **Electric Field (E)**, **Magnetic Field (H)** and **Combined**. Move the frequency slider to observe how the profiles change, then click **Go to coupled peak**.

9. Open **Equivalent Circuit**. Identify both feed transmission lines, the resonator transmission line and the two capacitive π-networks. Record the series and shunt capacitances displayed at the coupled peak.

10. Change only L to 26 mm and click **Run Simulation**. Record the fundamental peak frequency, bandwidth, loaded Q and peak S₂₁, and compare them with the default results.

11. Click **Reset**, change only g to 0.8 mm and run the simulation. Compare the transmission peak, bandwidth and loaded Q with the default design.

12. Click **Reset**, set εᵣ to 6 and run the simulation. Compare the resonant frequency with the default design. Reset again, set tan δ to 0.01 and run the simulation. Compare peak S₂₁, bandwidth and loaded Q. Summarize the effects of length, gap, permittivity and dielectric loss.

**Notes:**

- Record results before changing inputs, and click **Run Simulation** after every change.
- Keep inputs within the model limits shown under **Concept → Formulas**. If the sweep does not contain both half-power crossings, bandwidth and loaded Q are not reported.
- Field distributions represent normalized longitudinal quasi-TEM circuit profiles, not full-wave electromagnetic field maps.
