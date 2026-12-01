# 🌌 Dark Matter from Galaxy Rotation Curves

Evidence for dark matter from the rotation curves of spiral galaxies, using
[SPARC](http://astroweb.cwru.edu/SPARC/) data. The project compares observed
rotation velocities (HI 21 cm) with the velocities expected from visible
(baryonic) matter alone, then models the "missing mass" with an
NFW dark matter halo.

![NGC2403 analysis](figures/NGC2403_analysis.png)

## How it works

1. **Read SPARC data:** radius, observed velocity and its error, and the gas, disk and bulge contributions.
2. **Baryonic velocity:** Newtonian prediction from stars + gas:

   $$V_{bar}^2 = \mathrm{sign}(V_{gas})\,V_{gas}^2 + \Upsilon_{disk} V_{disk}^2 + \Upsilon_{bulge} V_{bulge}^2$$

   with $\Upsilon_{disk}=0.5$ and $\Upsilon_{bulge}=0.7$ (3.6 µm, McGaugh & Schombert 2014).
3. **Dark matter velocity:** $V_{DM}^2 = V_{obs}^2 - V_{bar}^2$
4. **NFW halo fit:** fit $\rho_0$ and $R_s$ with `scipy.optimize.curve_fit`:

   $$M(r) = 4\pi\rho_0 R_s^3\left[\ln(1+x) - \frac{x}{1+x}\right],\quad x=r/R_s,\quad V^2 = \frac{G\,M(r)}{r}$$

## Example result: NGC 2403

<p align="center">
  <img src="figures/NGC2403_image.jpg" alt="NGC 2403 imaged by the Subaru Telescope" width="450"><br>
  <sub>NGC 2403 imaged by the Subaru Telescope. Image credit: National Astronomical Observatory of Japan (NAOJ) [<a href="#ref-naoj">4</a>]</sub>
</p>

NGC 2403 is a spiral galaxy about 12 million light-years away, in the direction of the
constellation Camelopardalis [[4](#ref-naoj), [5](#ref-nasa)].

| Quantity (outermost point, r = 20.87 kpc) | Value |
|---|---|
| Observed velocity | 134.00 km/s |
| Baryonic prediction | 51.44 km/s |
| Dark matter velocity | 123.73 km/s |
| NFW fit | 120.15 km/s |
| Dark matter share of gravity | **85.3 %** |
| ρ₀ (characteristic density) | 9.53 × 10⁶ M☉/kpc³ |
| Rₛ (scale radius) | 11.42 kpc |

## Project structure

```
├── dark_matter_rotation_curves.ipynb   # Main analysis notebook
├── data/                               # SPARC *_rotmod.dat files
├── figures/                            # Generated plots and galaxy images
├── requirements.txt
└── LICENSE
```

## References

1. Lelli, F., McGaugh, S. S., & Schombert, J. M. (2016). *SPARC: Mass Models for 175 Disk Galaxies.* AJ, 152, 157.
2. McGaugh, S. S., & Schombert, J. M. (2014). AJ, 148, 77.
3. Navarro, J. F., Frenk, C. S., & White, S. D. M. (1996). ApJ, 462, 563.
4. <a id="ref-naoj"></a>National Astronomical Observatory of Japan (NAOJ). *Subaru Telescope image of NGC 2403* (Weekly Gallery, 25 April 2017). https://www.nao.ac.jp/en/gallery/weekly/2017/20170425-subaru.html
5. <a id="ref-nasa"></a>NASA Science. *Caldwell 7 (NGC 2403)*, Hubble's Caldwell Catalog. https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-caldwell-catalog/caldwell-7/

## License

MIT. See [LICENSE](LICENSE).
