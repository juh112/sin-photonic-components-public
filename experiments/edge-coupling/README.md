
# 532 nm Fiber-to-Chip Edge-Coupling and Facet Preparation

## Objective

Investigate preliminary 532 nm fiber-to-chip alignment and identify practical limitations associated with optical facet preparation of SiN photonic test chips.

## Experimental Configuration

- **Wavelength:** 532 nm
- **Input:** Conical lensed single-mode fiber, approximately 3–4 µm beam diameter
- **Output collection configurations:** Conical lensed single-mode fiber (approximately 3–4 µm beam diameter) and multimode fiber (200 µm core, NA = 0.39)
- **Cladding:** Approximately 4 µm PECVD SiO2

## 1. Preliminary Edge-Coupling Observations

Microscope images were collected with the 532 nm laser OFF and ON at the input and output facets.

Localized green light was visible near the input fiber–chip interface when the laser was ON. This observation indicates light delivery to the facet region, but does not independently establish coupling into a guided waveguide mode.

No clear laser-dependent optical signal was identified at the output facet in the available microscope images.

**Current status:** End-to-end guided transmission and coupling efficiency have not yet been verified.

## 2. Facet Preparation and Damage Observations

Facet polishing trials were performed on photonic chips with approximately 4 µm PECVD SiO2 cladding.

Edge chipping was observed during polishing, and further fracture or damage was observed following ultrasonic cleaning.

The images document visible damage, but do not conclusively identify whether fracture originated in the oxide cladding, at an interface, or in the underlying substrate.

## 3. Facet Polishing on the Patterned Wafer

Dies from the patterned wafer, with about 2 µm PECVD SiO2 cladding, were lapped with progressively finer diamond films. A resist cap protected the top surface and was removed afterwards. Each step was imaged in top view at the facet, three places per step.

![Facet of a patterned-wafer die through each polishing step](../../figures/facet-polishing-steps.png)

**a**, one representative place per step (cyan dashed line: fitted facet, magenta line: resist outline). **b**, width of the strip at the facet edge that the resist no longer covers; lower is better protected. **c**, inward dip of the facet edge from its straight fit, from the first step to the end; hatched boxes still have resist on the edge, and the numbers on top are the share of image rows dipping more than 2 µm.

| Facet edge, inward dip | Median | 95th percentile | Rows over 2 µm |
|---|---|---|---|
| First film, resist on | 0.99 µm | 9.6 µm | 37 % |
| Finest film, resist on | 0.52 µm | 11.9 µm | 30 % |
| Resist removed, 10x | 0.14 µm | 1.3 µm | 0.7 % |
| Resist removed, 50x | 0.02 µm | 0.10 µm | 0 % |

- The resist covers the edge only through the first film, then pulls back by tens of µm. The fine films therefore act on an unprotected top edge, yet the final facet line is straight.
- No image exists before the first film, so the true starting point (as diced) is worse than the first column. The resist outline also adds to the measured dips while the resist is on.
- The waveguide tips keep a constant width over the whole polish gauge, so differences in removal between facets do not change the tip geometry.
- Image scale was set from the polish-gauge pitch; the microscope file metadata gave a scale off by a factor of two.

## 4. Next Experiments

1. Image the facet face directly, and image the facet right after dicing before any resist, at the same places and objectives.
2. Repeat fiber alignment while measuring background-subtracted output optical power.
3. Compare output signals with laser OFF/ON controls and alignment-position sweeps.
4. Use reference waveguides to investigate insertion loss and distinguish possible coupling limitations from waveguide-related losses.
5. Assess whether polishing and cleaning procedures require modification.

## Measurement Status

This is a preliminary alignment and fabrication case study. No validated waveguide transmission, insertion loss, or coupling-efficiency value is claimed.


## Experimental Images

### Fiber-to-Chip Alignment — 532 nm

| Input: Laser OFF | Input: Laser ON |
|---|---|
| ![Input OFF](images/input_off.jpg) | ![Input ON](images/input_on.jpg) |

| Output: Laser OFF | Output: Laser ON |
|---|---|
| ![Output OFF](images/output_off.jpg) | ![Output ON](images/output_on.jpg) |

Localized green light was observed near the input facet with the laser ON. Guided transmission through the waveguide has not yet been confirmed.

### Facet Preparation and Damage

| Facet edge chipping | Damage after ultrasonic cleaning |
|---|---|
| ![Facet chipping](images/facet_chipping.png) | ![Post-cleaning damage](images/cladding_fracture.png) |

The images document polishing-related edge damage and subsequent fracture observations on chips with approximately 4 µm PECVD SiO2 cladding. The precise failure mechanism remains under investigation.
