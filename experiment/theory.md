## Theory

### 1. Introduction

A microwave resonator is a structure that stores electromagnetic energy at particular frequencies. Microstrip resonators are commonly used in microwave filters and other frequency-selective circuits. A microstrip line consists of a conducting strip on one surface of a dielectric substrate, with a ground plane on the opposite surface.

The half-wavelength capacitively coupled microstrip linear resonator considered in this experiment consists of a central resonator strip separated from two identical feed lines by narrow coupling gaps. The feed lines are connected to Port 1 and Port 2, both referenced to 50 Ω. Energy is coupled into and out of the resonator through the electric fields across the gaps, rather than through direct metallic connections.

The main design parameters are:

| Symbol | Description |
|---|---|
| $L$ | Physical length of the resonator strip |
| $W$ | Width of the resonator strip |
| $g$ | Width of each coupling gap |
| $L_f$ | Length of each feed line |
| $W_f$ | Width of each feed line |
| $h$ | Substrate thickness |
| $\varepsilon_r$ | Relative permittivity of the substrate |
| $\tan\delta$ | Dielectric loss tangent |

### 2. Microstrip propagation and the half-wavelength condition

The electromagnetic field in a microstrip line occupies both the dielectric and the air above it. The fundamental propagation mode is approximately quasi-transverse electromagnetic (quasi-TEM). Its phase velocity is described using the effective relative permittivity $\varepsilon_{\mathrm{eff}}$, which depends on geometry, substrate permittivity and frequency.

The free-space wavelength and guided wavelength are

$$
\lambda_0=\frac{c_0}{f},
\qquad
\lambda_g(f)=\frac{c_0}{f\sqrt{\varepsilon_{\mathrm{eff}}(f)}},
$$

where $c_0$ is the speed of light in vacuum and $f$ is the frequency in hertz.

The phase constant is

$$
\beta(f)=\frac{2\pi f}{c_0}\sqrt{\varepsilon_{\mathrm{eff}}(f)}.
$$

An ideal open-ended resonator supports the fundamental half-wavelength mode when its electrical length is approximately $\pi$ radians:

$$
\beta(f_{\mathrm{bare}})L=\pi.
$$

If dispersion is neglected for an approximate estimate,

$$
f_{\mathrm{bare}}\approx
\frac{c_0}{2L\sqrt{\varepsilon_{\mathrm{eff}}}}.
$$

Here $L$ is expressed in metres. This expression shows that increasing the resonator length or effective permittivity reduces the approximate resonant frequency.

In the actual capacitively coupled structure, the fringing fields and the gap capacitances store additional electric energy and alter the boundary conditions. Therefore, the coupled fundamental transmission peak $f_r$ is not necessarily equal to the bare half-wavelength frequency. The simulation finds $f_r$ from the response of the complete two-port network.

### 3. Capacitive coupling and equivalent circuit

The narrow gap between two microstrip conductors provides capacitance because the electric field extends from one conductor to the other. At microwave frequencies this capacitance allows alternating current coupling in the two-port circuit, although the strips are not directly connected.

In the simulation, each gap is represented using a capacitive π-network consisting of:

- a series coupling capacitance $C_s$ between the two conductors;
- a feed-side shunt capacitance $C_{pf}$ to ground;
- a resonator-side shunt capacitance $C_{pr}$ to ground.

The distributed equivalent circuit is arranged as follows:

```text
50 Ω Port 1 — Feed TL — Gap π — Resonator TL — Reversed Gap π — Feed TL — 50 Ω Port 2
```

Both gap networks are referenced to the same ground plane. The input and output gaps have reversed orientations. The central element is a distributed transmission line, not a single lumped capacitor or inductor. The gap capacitances include end loading; the model does not add a separate open-end length correction to the resonator, which would count that effect twice.

Reducing the gap generally increases capacitive coupling, whereas increasing the gap weakens coupling. The gap also affects the coupled resonant frequency. Coupling strength influences the loaded bandwidth, transmission magnitude and external quality factor.

### 4. Two-port scattering parameters

At microwave frequencies, voltage and current are often described in terms of travelling waves. Scattering parameters relate the outgoing waves $b_1,b_2$ to the incoming waves $a_1,a_2$ at the ports:

$$
\begin{bmatrix}b_1\\b_2\end{bmatrix}
=
\begin{bmatrix}
S_{11}&S_{12}\\
S_{21}&S_{22}
\end{bmatrix}
\begin{bmatrix}a_1\\a_2\end{bmatrix}.
$$

With Port 2 terminated in its reference impedance ($a_2=0$),

$$
S_{11}=\frac{b_1}{a_1},
\qquad
S_{21}=\frac{b_2}{a_1}.
$$

- $S_{11}$ is the input reflection coefficient.
- $S_{21}$ is the forward transmission coefficient.

The magnitudes in decibels are

$$
S_{11,\mathrm{dB}}=20\log_{10}|S_{11}|,
\qquad
S_{21,\mathrm{dB}}=20\log_{10}|S_{21}|.
$$

For the matched, real port reference impedances used here, the fractions of incident power reflected and transmitted are $|S_{11}|^2$ and $|S_{21}|^2$, respectively. The insertion loss is

$$
\mathrm{IL}=-20\log_{10}|S_{21}|\ \mathrm{dB}.
$$

At a transmission resonance, $|S_{21}|$ reaches a local maximum. Reflection often decreases near this resonance, although perfect impedance matching is not guaranteed. Because the resonator is a distributed structure, a sufficiently wide frequency sweep can contain higher-order resonances in addition to the fundamental.

The 50 Ω reference is an RF interconnection and measurement convention. It does not mean that the resonator strip or its feed lines necessarily have precisely 50 Ω characteristic impedance; their impedances depend on their geometry and substrate.

### 5. Smith chart, phase and group delay

The Smith chart represents the complex input reflection coefficient

$$
\Gamma=S_{11}=\frac{Z_{\mathrm{in}}-Z_{\mathrm{ref}}}
{Z_{\mathrm{in}}+Z_{\mathrm{ref}}},
\qquad Z_{\mathrm{ref}}=50\ \Omega,
$$

where $Z_{\mathrm{in}}$ is the input impedance with the output port terminated in its reference impedance. The chart centre corresponds to $\Gamma=0$, or matching to 50 Ω. The locus changes with frequency; the magnitude and phase of the reflection coefficient are both represented. Several loops can occur over a broad sweep of a distributed resonator.

The phase of a complex quantity is commonly displayed within $-180^\circ$ to $+180^\circ$. A wrapped phase graph has a discontinuity at the branch boundary, even though the underlying complex response may vary continuously. An unwrapped phase view removes the artificial 360° jumps where the phase is well defined. At zero reflection magnitude the reflection phase is undefined.

Group delay describes the frequency derivative of the transmission phase:

$$
\tau_g=-\frac{d\arg(S_{21})}{d\omega}
=-\frac{1}{2\pi}\frac{d\arg(S_{21})}{df},
$$

where $\omega=2\pi f$, the phase is expressed in radians and $f$ is in hertz. Group-delay peaks near narrow transmission resonances indicate rapid transmission-phase variation. The simulator calculates group delay in nanoseconds.

### 6. Bandwidth and quality factor

For an isolated transmission resonance, let $f_l$ and $f_h$ be the frequencies below and above the fundamental peak at which the transmitted power is half its peak value. This corresponds to a decrease of approximately 3.01 dB relative to the peak in the $S_{21}$ magnitude plot:

$$
|S_{21}(f_l)|^2=|S_{21}(f_h)|^2
=\frac{|S_{21}(f_r)|^2}{2}.
$$

The 3 dB bandwidth and loaded quality factor are

$$
\mathrm{BW}=f_h-f_l,
\qquad
Q_L=\frac{f_r}{\mathrm{BW}}.
$$

Loaded Q includes the effects of internal losses and the coupling to the external ports. A larger $Q_L$ corresponds to a narrower fractional bandwidth for an isolated resonance.

For an isolated, symmetric resonator with two equal external coupling paths, the usual approximate relation is

$$
\frac{1}{Q_L}\approx\frac{1}{Q_u}+\frac{2}{Q_{e,\mathrm{port}}},
$$

where $Q_u$ is the unloaded quality factor and $Q_{e,\mathrm{port}}$ is the external quality factor associated with either one of the two identical coupling ports. The simulation estimates the unloaded line Q from the analytical propagation loss and infers the per-port external Q when the isolated-mode approximation is applicable. These estimates are not independent measurements.

### 7. Standing waves and field distribution

For an ideal weakly coupled open-ended half-wavelength resonator, the approximate fundamental voltage and current magnitudes are

$$
|V(z)|\propto
\left|\cos\left(\frac{\pi z}{L}\right)\right|,
\qquad
|I(z)|\propto
\left|\sin\left(\frac{\pi z}{L}\right)\right|,
\qquad 0\le z\le L.
$$

At the fundamental resonance:

- voltage is largest near both ends, with end voltages of opposite phase, and is small near the centre;
- current is small near the ends and largest near the centre.

In the actual coupled, lossy circuit the minima and maxima need not have their exact ideal positions or values. The simulation solves the longitudinal voltage and current profiles and uses their normalized magnitudes as quasi-TEM electric- and magnetic-field proxies. These profiles explain the fundamental standing-wave pattern but are not spatially resolved, full-wave electric or magnetic field maps.

### 8. Effect of physical and substrate parameters

For the default design of this experiment, the following trends are obtained when one parameter is changed while the others remain fixed.

| Parameter change | Expected effect |
|---|---|
| Increase $L$ | Decrease in the fundamental resonant frequency |
| Increase $g$ | Weaker coupling, narrower bandwidth and lower peak transmission in the tested design |
| Decrease $\varepsilon_r$ | Increase in the fundamental resonant frequency |
| Increase $\tan\delta$ | Greater dielectric loss, lower peak transmission and loaded Q, and wider bandwidth in the tested design |

The exact response is calculated from the complete circuit because its coupling, phase velocity and losses depend on the input design and frequency.

### 9. Analytical model and validity

The numerical model cascades the dispersive, lossy feed lines, two gap π-networks and central transmission line using ABCD matrices. For a uniform transmission line of length $\ell$, propagation constant $\gamma=\alpha+j\beta$ and characteristic impedance $Z_0$, the matrix is

$$
\mathbf M_{\mathrm{TL}}=
\begin{bmatrix}
\cosh(\gamma\ell)&Z_0\sinh(\gamma\ell)\\
\sinh(\gamma\ell)/Z_0&\cosh(\gamma\ell)
\end{bmatrix}.
$$

For the cascaded two-port matrix $\begin{bmatrix}A&B\\C&D\end{bmatrix}$, with equal real reference impedances $Z_{\mathrm{ref}}$,

$$
S_{21}=\frac{2}{A+B/Z_{\mathrm{ref}}+CZ_{\mathrm{ref}}+D},
$$

$$
S_{11}=\frac{A+B/Z_{\mathrm{ref}}-CZ_{\mathrm{ref}}-D}
{A+B/Z_{\mathrm{ref}}+CZ_{\mathrm{ref}}+D}.
$$

The model uses Hammerstad–Jensen quasi-static microstrip parameters, Kirschning–Jansen dispersion, analytical conductor and dielectric loss, and a microstrip-gap capacitance model. Copper thickness is fixed at 35 µm, resistivity at $1.724\times10^{-8}\ \Omega\cdot\mathrm{m}$, and conductor roughness at zero.

The gap model is used within its documented geometry and substrate ranges: $6\le\varepsilon_r\le13$, $0.1\le W/h,W_f/h\le3$, the wider-to-narrower strip-width ratio is at most 3, and $g/h\ge0.2$. Additional thickness, passive-capacitance and frequency guards apply; the simulator rejects combinations outside these limits. The sweep must remain within the permitted frequency range for the selected design. See **Concept → Formulas** for the complete constraints.

This model is suitable for studying the fundamental and resolved longitudinal resonances of the supported design geometries. It is not a full-wave electromagnetic solver: radiation, higher transverse modes, conductor roughness and manufacturing tolerances are not modeled. Its response has been numerically compared with Qucs-S for the default design and selected parameter variations; that comparison is circuit-model verification and not measured-device or full-wave validation.
