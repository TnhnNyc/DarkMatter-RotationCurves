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
├── figures/                            # Generated plots
├── requirements.txt
└── LICENSE
```

## References

- Lelli, F., McGaugh, S. S., & Schombert, J. M. (2016). *SPARC: Mass Models for 175 Disk Galaxies.* AJ, 152, 157.
- McGaugh, S. S., & Schombert, J. M. (2014). AJ, 148, 77.
- Navarro, J. F., Frenk, C. S., & White, S. D. M. (1996). ApJ, 462, 563.

## License

MIT. See [LICENSE](LICENSE).
