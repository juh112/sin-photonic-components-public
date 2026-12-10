# 532 nm Fiber-to-Chip Edge Coupling and Facet Preparation: Setup and Measured Values

Images for this experiment are shown in section 3 of the [main README](../../README.md#3-fiber-to-chip-edge-coupling-and-facet-preparation). This page adds the setup and the numbers behind them.

## Experimental Configuration

- **Wavelength:** 532 nm
- **Input:** Conical lensed single-mode fiber, approximately 3–4 µm beam diameter
- **Output collection configurations:** Conical lensed single-mode fiber (approximately 3–4 µm beam diameter) and multimode fiber (200 µm core, NA = 0.39)
- **Cladding:** Approximately 4 µm PECVD SiO2 (alignment trials and first polishing trials), about 2 µm PECVD SiO2 (patterned wafer)

## 1. 532 nm Alignment

- Microscope images were taken with the laser OFF and ON at the input and output facets.
- Green light near the input fiber–chip interface shows light reaching the facet region. It does not by itself show coupling into a guided mode.
- No clear laser-dependent signal was seen at the output facet in these images.

## 2. First Polishing Trials (about 4 µm cladding)

- Edge chipping appeared during polishing, and further fracture after ultrasonic cleaning.
- The images do not show whether the fracture started in the oxide cladding, at an interface or in the substrate.

## 3. Facet Polishing on the Patterned Wafer (about 2 µm cladding)

Dies were lapped with progressively finer diamond films under a resist cap, which was removed afterwards. Each step was imaged in top view at the facet, three places per step.

| Facet edge, inward dip from a straight fit | Median | 95th percentile | Rows over 2 µm |
|---|---|---|---|
| First film, resist on | 0.99 µm | 9.6 µm | 37 % |
| Finest film, resist on | 0.52 µm | 11.9 µm | 30 % |
| Resist removed, 10x | 0.14 µm | 1.3 µm | 0.7 % |
| Resist removed, 50x | 0.02 µm | 0.10 µm | 0 % |

| Unprotected strip at the facet edge (resist pull-back) | 5th / median / 95th percentile |
|---|---|
| First film | 0 / 1.1 / 18.5 µm |
| Second film | 0 / 3.9 / 39 µm |
| Third film | 9.3 / 17.3 / 31.8 µm |
| Finest film | 0 / 9.6 / 36.3 µm |

- The resist covers the edge only through the first film, then pulls back by tens of µm. The fine films act on an unprotected top edge, yet the final facet line is straight.
- No image exists before the first film, so the as-diced edge is worse than the first row. The resist outline adds to the measured dips while the resist is on.
- The waveguide tips keep a constant width over the whole polish gauge, so differences in removal between facets do not change the tip geometry.
- Image scale was set from the polish-gauge pitch; the microscope file metadata gave a scale off by a factor of two.
- The facet edge is measured in top view.

### Microscope images

![Top view at the facet after each film, three places per film](images/polishing_steps_grid.png)

Rows from top to bottom: after the first, second, third and finest film. Three places along the facet per film. The wavy boundary that grows in the later rows is the edge of the resist cap, not cladding damage.

![After resist removal, 10x, three places](images/after_resist_removal_10x.png)

![After resist removal, 50x, three places at the facet edge](images/after_resist_removal_50x.png)

After resist removal the facet line is straight at 10x and 50x. Small points within a few µm of the edge, each below about 2 µm, are small chips or residue.

## Measurement Status

This is an alignment and fabrication case study. No validated waveguide transmission, insertion loss or coupling-efficiency value is claimed.
