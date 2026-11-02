---
description: Math behind the simulations
---

# Other equations

### Motion equations

The vector of phonon motion is given by:

$$
x = sin(\theta)·abs(cos(\phi)) \\y = cos(\theta)·abs(cos(\phi))\\\\z = sin(\phi)
$$

where θ is the angle between the projection to _x-y_ plane and _y_-axis, and φ is the angle to the horizontal plane. Thus, the phonon moves step-by-step with the speed _v_ in the assigned direction according to the following equations:

$$
\Delta x = sin(\theta)·abs(cos(\phi))·v·dt
\\
\Delta y = cos(\theta)·abs(cos(\phi))·v·dt
\\
\Delta z = sin(\phi)·v·dt
$$

where _dt_ is the duration of one time step.

### Angles to the walls

At each collision with a wall, we calculate the angle of incidence α, i.e. the angle between the phonon motion vector **d** and the normal **n** to the wall: $$cos(\alpha) = |\mathbf{d}\cdot\mathbf{n}|$$. For a wall whose normal lies in the _x-y_ plane at an angle θ<sub>n</sub> from the _y_-axis (the same convention as θ), this is

$$
\alpha = arccos(|cos(\phi)·cos(\theta-\theta_n)|)
$$

which gives, for the different kinds of walls:

**Horizontal wall** (normal along _y_, θ<sub>n</sub> = 0 or π)

$$
\alpha = arccos(|cos(\phi)·cos(\theta)|)
$$

**Vertical wall** (normal along _x_, θ<sub>n</sub> = ±π/2)

$$
\alpha = arccos(|cos(\phi)·sin(\theta)|)
$$

**Top and bottom surfaces** (normal along _z_)

$$
\alpha = \pi/2-|\phi|
$$

**Inclined wall of the triangle**

$$
\alpha = arccos(|cos(\phi)·cos(\theta-\theta_n)|)
$$

with the normal of the inclined wall at

$$
\theta_n = sign(x-x_0)·(\pi/2-\beta)
$$

for the triangle facing up, and

$$
\theta_n = \pi - sign(x-x_0)·(\pi/2-\beta)
$$

for the triangle facing down, where β is the half-angle of the tip of the triangle and _x0_ is the _x_-coordinate of the tip.

**Wall of the circular hole or pillar**

$$
\alpha = arccos(|cos(\phi)·cos(\theta-\theta_n)|)
$$

where

$$
\theta_n = arctan((x-x_0)/(y-y_0))
$$

is the direction of the radius through the point of collision, i.e. of the normal to the surface, with _x0_ and _y0_ as circle center coordinates. (The arctangent fixes it only up to π, which does not matter here because only |cos| enters.)

**Interface between layers** (normal along _x_)

The same as for the vertical wall. Note that this is the angle in 3D: the in-plane angle π/2 − θ alone would ignore the out-of-plane component of the motion and treat the phonon as closer to normal incidence than it is.

### Specular scattering probability

Then, specular scattering probability, determined by Soffer's equation:

$$
p = exp(-16 \pi ^2 \sigma^2 cos^2(\alpha) / \lambda ^2)
$$

where _p_ is the specularity probability (number between zero and one), σ is the surface roughness, α is the angle of incidence (the angle to the surface normal, as above), and λ is the phonon wavelength. Thus, phonons hitting the surface at grazing angles (α → π/2) and phonons with long wavelengths are reflected specularly. The wavelength is $$\lambda = 2\pi/k$$, with the wavevector _k_ read from the tabulated dispersion and carried on the phonon. It is **not** $$v_g/f$$: the two agree only for a linear (Debye) dispersion, where the group and phase velocities are equal.

### Specular reflection

A specularly reflected phonon is mirrored about the surface:

$$
\mathbf{d}' = \mathbf{d} - 2(\mathbf{d}\cdot\mathbf{n})\mathbf{n}
$$

For a wall with the normal in the _x-y_ plane this keeps φ and changes θ to

$$
\theta' = 2\theta_n + \pi - \theta
$$

e.g. θ' = −θ on a vertical wall, while on the top and bottom surfaces θ is kept and φ' = −φ.

### Diffuse scattering

A diffusely scattered phonon leaves the surface in a random direction drawn from the Lambert cosine law, i.e. with a probability proportional to the cosine of the angle to the surface normal. The cosine of the new angle to the normal is drawn as

$$
\mu = \sqrt{u_1}
$$

and the azimuth around the normal as ψ = 2π·u<sub>2</sub>, where u<sub>1</sub> and u<sub>2</sub> are random numbers between zero and one. With two unit vectors **t**<sub>1</sub> and **t**<sub>2</sub> tangent to the surface, the new direction is

$$
\mathbf{d}' = \mu\,\mathbf{n} + \sqrt{1-\mu^2}\,(cos(\psi)\,\mathbf{t}_1 + sin(\psi)\,\mathbf{t}_2)
$$

from which the new angles are θ' = arctan2(d'<sub>x</sub>, d'<sub>y</sub>) and φ' = arcsin(d'<sub>z</sub>). The same distribution is used for the re-emission at the hot side and for the sources with `angle_distribution="lambert"`. Before November 2026 (FreePATHS issue #31), θ and φ were drawn independently, which does not give the Lambert distribution in 3D: the outgoing directions were biased towards the normal on the side walls and towards grazing angles on the top and bottom surfaces.

If the new direction would immediately cross another boundary (near an edge, for example), that boundary is checked and scattered on within the same time step, so that phonons do not leave the structure.
