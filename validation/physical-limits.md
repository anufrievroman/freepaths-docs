---
description: Comparison with exact results of phonon transport theory
---

# Physical limits

Here we compare FreePATHS with cases where phonon transport has an exact or well-established answer: purely diffusive and purely ballistic transport, thin films, nanowires, and ducts. The input files, run script and plotting script are in the [validations/physical\_limits](https://github.com/anufrievroman/freepaths/tree/master/validations/physical_limits) folder of the repository. To reproduce all the results below, run:

```
python run.py
python plot.py
```

## Gray medium

Real materials have a spectrum of mean free paths, so most closed-form results are written for a gray medium, where all phonons have the same speed and relaxation time. For these validations, we use a test material with three linear branches at v = 6000 m/s and a constant relaxation time τ = 10 ps, so that the mean free path is Λ = vτ = 60 nm. All internal scattering in this material is inelastic. Its bulk thermal conductivity is κ = C v² τ / 3 = 123.3 W/m·K at 300 K. The material is defined in `tests/gray_material.py` and is used by the test suite as well.

## Diffusive limit

A 2.4 µm long box (40 mean free paths) with specular walls behaves as bulk, so the Fourier approach should give κ = C v² τ / 3. The figure shows how the result converges with the number of particles: each point is the mean of four independent runs, and the error bar is the spread between them. The [mean free path approach](../theory/themal-conductivity-calculation.md#mean-free-path-approach) (`-s` flag) gives 121.4 W/m·K with only 300 particles per branch.

<figure><img src="../.gitbook/assets/validation_diffusive_limit.png" alt="" width="563"><figcaption><p>Thermal conductivity of the bulk gray medium vs number of particles, mean and spread of four runs.</p></figcaption></figure>

The spread between runs falls from ±14 W/m·K at 500 particles to ±1.7 W/m·K at 16000. The error that FreePATHS reports for a single run comes from the fluctuations between the timeframes of the steady state and can be several times smaller than this spread, so to estimate the uncertainty of a result it is safer to compare several runs.

## Ballistic limit

Without internal scattering and with specular walls, phonons cross the box without resistance. The interior temperature then sits halfway between the hot and cold sides, and the heat flux equals the Landauer conductance G = Σ C v / 4 times the temperature difference. In a 300 nm long box, FreePATHS gives 1.585 GW/m²·K against the exact 1.541 GW/m²·K.

## Thin films

A film with fully diffuse top and bottom surfaces has a reduced thermal conductivity, given by the Fuchs-Sondheimer theory as a function of the ratio of the film thickness to the mean free path. FreePATHS follows this curve from 1/4 to 4 mean free paths.

<figure><img src="../.gitbook/assets/validation_fuchs_sondheimer.png" alt="" width="563"><figcaption><p>Reduction of the thermal conductivity in thin films with diffuse surfaces.</p></figcaption></figure>

## Casimir limit

In a nanowire with fully diffuse walls and no internal scattering, the thermal conductivity is limited by the wire size. For an infinitely long square wire with the side a, the effective mean free path is the Casimir length 1.115a, so κ = C v (1.115a) / 3. To approach the infinite length, the simulated wires are 80 sides long.

<figure><img src="../.gitbook/assets/validation_casimir_limit.png" alt="" width="563"><figcaption><p>Thermal conductivity of square wires with diffuse walls in the Casimir limit.</p></figcaption></figure>

## Clausing transmission

The fraction of particles that pass through a duct with fully diffuse walls, entering with a Lambert distribution from one end, depends only on the ratio of the duct length to its side. This is the classical Clausing problem. Here we simulate a 100 nm square Si duct without internal scattering and without re-emission on the hot side, and count the phonons that reach the cold side. The reference is an independent ray tracer, which reproduces Clausing's values for cylindrical tubes.

<figure><img src="../.gitbook/assets/validation_clausing_transmission.png" alt="" width="563"><figcaption><p>Transmission through square ducts with diffuse walls.</p></figcaption></figure>

## Summary

| Case                    | Reference         | FreePATHS     | Exact         | Deviation |
| ----------------------- | ----------------- | ------------- | ------------- | --------- |
| Diffusive, Fourier      | C v² τ / 3        | 124.5 W/m·K   | 123.3 W/m·K   | +0.9%     |
| Diffusive, MFP sampling | C v² τ / 3        | 121.4 W/m·K   | 123.3 W/m·K   | −1.5%     |
| Ballistic               | Landauer          | 1.585 GW/m²·K | 1.541 GW/m²·K | +2.8%     |
| Film, 0.25 Λ            | Fuchs-Sondheimer  | 0.359         | 0.367         | −2.2%     |
| Film, 0.5 Λ             | Fuchs-Sondheimer  | 0.518         | 0.522         | −0.7%     |
| Film, 1 Λ               | Fuchs-Sondheimer  | 0.671         | 0.684         | −1.9%     |
| Film, 2 Λ               | Fuchs-Sondheimer  | 0.838         | 0.819         | +2.3%     |
| Film, 4 Λ               | Fuchs-Sondheimer  | 0.907         | 0.907         | +0.1%     |
| Wire, 20 nm             | Casimir           | 45.2 W/m·K    | 45.8 W/m·K    | −1.4%     |
| Wire, 40 nm             | Casimir           | 87.7 W/m·K    | 91.7 W/m·K    | −4.3%     |
| Wire, 60 nm             | Casimir           | 139.8 W/m·K   | 137.5 W/m·K   | +1.7%     |
| Wire, 80 nm             | Casimir           | 182.1 W/m·K   | 183.3 W/m·K   | −0.7%     |
| Duct, length 0.5a       | Clausing          | 0.694         | 0.688         | +0.9%     |
| Duct, length 1a         | Clausing          | 0.540         | 0.534         | +1.0%     |
| Duct, length 2a         | Clausing          | 0.379         | 0.377         | +0.4%     |
| Duct, length 4a         | Clausing          | 0.239         | 0.241         | −1.2%     |
| Duct, length 8a         | Clausing          | 0.145         | 0.143         | +1.6%     |

All results agree with the theory within 3%, except the 40 nm wire, which is within its statistical error (±9%).

## Timestep and domain size

Two settings matter for this level of agreement:

* **The timestep.** Particles interact with surfaces only at the end of each timestep, so the distance travelled in one step, v·dt, should be small compared to the smallest feature of the structure. For example, at 1 ps the transmission of the longest duct was 5% too high, because phonons travelled up to 9 nm per step in a 100 nm duct. At 0.25 ps the deviation is within the statistical error.
* **The domain length.** The Casimir and Fuchs-Sondheimer formulas assume infinitely long structures, while a finite domain adds ballistic suppression near the hot and cold sides. A wire 40 sides long gave a value 8% below the Casimir limit, compared to 1–4% for the wires 80 sides long.
