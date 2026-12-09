---
description: General flow of the simulation
---

# Algorithm

The algorithm runs the simulations step-by-step and phonon-by-phonon. For each phonon, the algorithm calculates a trajectory, with a time step _dt_ and for as many time steps as required for the phonon to reach the cold side or until a maximum number of time steps is reached.

<figure><img src="../.gitbook/assets/image (13).png" alt=""><figcaption><p>Scheme of the simulated system, indicating some of the parameters set in the input files.</p></figcaption></figure>

### Initialization

At the beginning of time, each phonon is generated in a particle source, usually at the hot side. Each phonon is assigned a branch and frequency from the real phonon dispersion of the material. The sampling weights the density of states by the mode heat capacity and group velocity — this is the correct emission spectrum for a flux source (a hot wall emits each mode at a rate proportional to how fast that mode carries energy away). From the assigned frequency, the group velocity is read directly from the tabulated dispersion.

The phonon starts moving step-by-step in the assigned direction according to the following equations:

$$
\begin{aligned}
\Delta x &= \sin(\theta)\cdot|\cos(\phi)|\cdot v\cdot dt \\
\Delta y &= \cos(\theta)\cdot|\cos(\phi)|\cdot v\cdot dt \\
\Delta z &= \sin(\phi)\cdot v\cdot dt
\end{aligned}
$$

where θ is the angle between the projection to _x-y_ plane and _y_-axis, and φ is the angle to the horizontal plane, _v_ is the speed, and _dt_ is the time step.

### Scattering on boundaries

At each time step _dt_, the algorithm checks if phonon crossed any of the boundaries. The boundaries include the top and bottom of the simulation, left and right walls, or walls of the holes or pillars. If the boundary is crossed, the corresponding function calculates at which angle _a_ phonon hits the boundary. Then, the algorithm calculates the specular scattering probability, determined by Soffer's equation:

$$
p = exp(-16 \pi ^2 \sigma^2 cos^2(\alpha) / \lambda ^2)
$$

where _p_ is the specularity probability (number between zero and one), σ is the surface roughness, α is the angle of incidence (the angle between the phonon direction and the surface normal, see [Other equations](equations.md)), and λ is the wavelength of the phonon. The wavelength is $$\lambda = 2\pi/k$$, with the wavevector _k_ read from the tabulated dispersion and carried on the phonon. It is **not** $$v_g/f$$: the two agree only for a linear (Debye) dispersion, where the group and phase velocities are equal. Then the algorithm draws a random number between zero and one. If the number is greater than p, then the scattering is diffuse, otherwise specular. If the scattering is specular, the phonon is reflected elastically, from the surface. If the scattering is diffuse, the phonon is reflected in a random direction, but using the [Lambert cosine distribution](https://en.wikipedia.org/wiki/Lambert's\_cosine\_law) of probability (see [Other equations](equations.md) for how it is sampled). If the new direction would immediately cross another boundary, for example near an edge, that boundary is checked within the same time step. After the scattering, the phonon continues the movement and keeps moving and being scattered until it either reaches the cold side or the time of the simulation for each phonon is over. A phonon that returns to the hot side is absorbed by it and a new phonon is emitted diffusely, with a new frequency and branch drawn from the emission distribution.

### Internal scattering

Besides the surface scattering, phonons experience internal scattering from phonon-phonon interactions (Umklapp and 4-phonon processes) and from point defects or mass-disorder impurities. The time between internal scattering events is drawn from an exponential distribution with rate equal to the sum of all individual scattering rates (Matthiessen's rule), and the relaxation time depends on frequency, temperature, and polarization.

At each internal scattering event, the event is attributed to one of two physical channels based on the ratio of their rates:

- **Inelastic channel** (Umklapp, 4-phonon): anharmonic processes that exchange energy with the phonon bath. The phonon's branch and frequency are redrawn from the dispersion-weighted distribution, proportional to the mode heat capacity divided by the inelastic relaxation time. This rethermalization step is essential for correct thermal transport: without it, energy deposited into slow zone-edge modes cannot return to faster modes and thermal conductivity is strongly underestimated.
- **Elastic channel** (impurity/mass-disorder, Rayleigh ∝ ω⁴, and scattering on free carriers in doped material): redirects the phonon without changing its frequency or branch. No rethermalization occurs.

The total scattering rate and the thermal conductivity are unaffected by this split; only the attribution of rethermalization events changes.

### Scattering on free carriers

In doped material the free electrons or holes scatter phonons through deformation-potential coupling, which reduces the lattice thermal conductivity on top of the usual phonon–phonon and point-defect channels. Setting `DOPING_CONCENTRATION > 0` adds this rate to the elastic channel (currently for silicon only):

$$
\frac{1}{\tau} = \frac{(m^* E_D)^2 \omega}{2 \pi \rho \hbar^3 v}, \qquad q = \omega / v < 2 k_F
$$

where _m\*_ is the carrier effective mass, _E\_D_ the deformation potential, ρ the mass density, _v_ the sound velocity, and $$k_F = (3\pi^2 n)^{1/3}$$ the Fermi wavevector of the carrier concentration _n_. The carrier type is taken from `IS_CARRIER_ELECTRON`, and _m\*_ and _E\_D_ follow the values fitted to doped-silicon thermal conductivity data by Asheghi _et al_. [1], interpolated in log₁₀(_n_).

The cutoff at $$q = 2k_F$$ is the important feature: a phonon can only be scattered elastically across the Fermi surface if its wavevector fits inside it, so modes above that frequency are untouched. This makes the effect strongly temperature-dependent. At low temperature nearly all heat is carried by phonons below the cutoff and the conductivity is suppressed severely, while at room temperature most heat is carried by modes above the cutoff and the effect is modest. For silicon at _n_ = 2 × 10¹⁹ cm⁻³ the cutoff falls at about 1.6 THz, and the conductivity drops by roughly 80% at 10 K but only about 10% at 300 K.

### Distributions and statistics

Once the simulation is over for a given phonon, the algorithm collects all the phonon properties (frequency, speed, path etc.), its entrance and exit angles, and other results and stores it in files. Then, the process repeats for the required number of phonons. After simulations for all phonons are done, the algorithm calculates various distributions and statistical facts about the simulation. For example, it calculates phonon spectrum at the beginning, phonon trajectories, phonon exit angle distribution, group velocities etc. The examples of the distribution are shown above in the picture. Then, it outputs all this information into the graphs and into .csv files. Examples below show scattering maps and statistics obtained using the Monte Carlo code for a [serpentine nanowire](https://pubs.rsc.org/en/content/articlelanding/2019/NR/C9NR03863A).

<figure><img src="../.gitbook/assets/examplefreepaths.jpg" alt=""><figcaption><p>Examples of scattering maps and various distributions.</p></figcaption></figure>

### References

1. Asheghi _et al_., [J. Appl. Phys. 91, 5079 (2002)](https://doi.org/10.1063/1.1458057)
