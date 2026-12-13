
# SiN Photonic Components and Process Metrology

**Optical interfaces, component modeling and fabrication checks**

The study connects visible-wavelength pump delivery and fluorescence collection with the geometry that fabrication can produce. It separates guided-mode transport, fiber/facet coupling and process metrology rather than treating one high simulated transmission as device validation.

![20 µm oxide window opened over a SiN waveguide on the patterned wafer](figures/patterned-window.png)

*Patterned wafer. A 20 µm window opened through the oxide cladding with the waveguide core near its center.*

**Experimental work:** [532 nm Fiber-to-Chip Edge Coupling and Facet Preparation](experiments/edge-coupling/README.md)

```mermaid
flowchart LR
    S["Specify physical stack"] --> O["Model modes and transitions"]
    O --> F["Inspect fabricated geometry"]
    F --> M["AFM and stylus profilometry"]
    M -. "Inform design / test" .-> O
    M --> T["Plan reference paths<br/>and alignment checks"]
    style S fill:#dbeafe,stroke:#2563eb
    style M fill:#dcfce7,stroke:#15803d
```

## 1. Physical Stack and Optical Confinement

![Air-clad versus oxide-clad boundaries](figures/stack.png)

Changing cladding changes confinement and interface behavior. Air-clad and oxide-clad cases are distinct physical models, not one same-stack parameter sweep.

## 2. Component Design and Optical Propagation

![Existing EME component studies](figures/components.png)

The inverse-taper and strip-to-slot studies compare guided-mode transport under their stated model boundaries. The wavelength response is a component calculation, not measured fluorescence collection. Fiber-mode mismatch, alignment, facet quality and reflection remain additional interface effects.

## 3. Fiber-to-Chip Edge Coupling and Facet Preparation

Preliminary 532 nm fiber-to-chip alignment trials were conducted using conical lensed single-mode fibers, with input/output facet microscopy under laser OFF/ON conditions.

Localized green light was observed near the input fiber-chip interface. However, end-to-end guided waveguide transmission and coupling efficiency have not yet been verified.

Facet preparation trials on photonic chips with approximately 4 µm PECVD SiO2 cladding revealed edge chipping during polishing and additional damage following ultrasonic cleaning. The precise failure mechanism has not yet been established.

### 532 nm Edge-Coupling Observations

| Input: Laser OFF | Input: Laser ON |
|---|---|
| ![Input OFF](experiments/edge-coupling/images/input_off.jpg) | ![Input ON](experiments/edge-coupling/images/input_on.jpg) |

| Output: Laser OFF | Output: Laser ON |
|---|---|
| ![Output OFF](experiments/edge-coupling/images/output_off.jpg) | ![Output ON](experiments/edge-coupling/images/output_on.jpg) |

**Observation:** Localized green light was visible near the input facet with the 532 nm laser ON. Guided transmission through the waveguide has not yet been confirmed.

### Facet Polishing and Cladding Damage

| Facet edge chipping | Damage after ultrasonic cleaning |
|---|---|
| ![Facet chipping](experiments/edge-coupling/images/facet_chipping.png) | ![Post-cleaning damage](experiments/edge-coupling/images/cladding_fracture.png) |

**Observation:** Edge chipping during polishing and additional damage following ultrasonic cleaning were observed in chips with approximately 4 µm PECVD SiO2 cladding. The precise fracture mechanism has not been established.

### Facet Polishing on the Patterned Wafer

![Facet of a patterned-wafer die through each polishing step, resist pull-back and facet-edge straightness](figures/facet-polishing-steps.png)

Dies from the patterned wafer (about 2 µm PECVD SiO2 cladding) were lapped with progressively finer diamond films under a protective resist cap, then the resist was removed. The resist covers the edge only through the first film and then pulls back by tens of µm (b). After resist removal the facet line is straight: the share of the edge dipping inward by more than 2 µm falls from 37 % at the first step to below 1 %, and at 50x the facet stays within about 0.1 µm of a straight line for 95 % of its length (c). The waveguide tips keep a constant width over the whole polish gauge, so differences in removal between facets do not change the tip geometry.

The facet edge is inspected in top view.

[Experimental setup and measured values](experiments/edge-coupling/README.md)


## 4. Fabricated Structures and SEM Inspection

![Actual SEM inspection](figures/sem.png)

SEM images show coupling regions, routing and the strip-to-slot transition region of an earlier fabricated demonstrator. The original analysis adjusted image contrast. These are geometry observations, not measured optical performance or evidence that every modeled design was fabricated.

## 5. Process Metrology and Fabrication Variation

![Measured AFM maps](figures/afm.png)

The maps derive from measured SPM data. The unusable all-zero panel remains visible rather than being replaced by a simulated surface.

![AFM time trends](figures/afm-trends.png)

Within-session fixed-dose comparisons show scan variation and exploratory three-time-point fits. Scan SD and fitted trend are descriptive; they are not a qualified etch rate or manufacturing yield.

![Saved stylus-profilometer screen](figures/profilometer.png)

![Measured profiles and retained fitting points](figures/profiles.png)

Baseline, edge selection and fitting window affect extracted thickness. The saved instrument reading and independent profile fit are different estimates. Historical fits are shown without claiming a new extraction or a common deposition calibration across batches.

## 6. Opening the Oxide Window: Etch Control and Pattern Fidelity

The sensing region needs a window through the about 2 µm thick PECVD SiO2 top cladding, while the couplers stay oxide-clad. Thick photoresist was patterned by maskless UV lithography and transferred with a cyclic fluorine plasma etch that includes an in-loop cooling step. Early loops without adequate cooling deformed the resist; adding the cooling step kept the mask intact through 17 cycles.

![Resist opening, cyclic etch and resist strip on the same cell](figures/oxide-window-overview.png)

The same 500 µm opening was tracked through each stage by optical microscopy and stylus profilometry. Edges remain straight. Particles visible after etching were already present before etching.

![Remaining SiO2 and resist versus etch cycles, and depth across exposure cells](figures/oxide-window-etch-control.png)

Oxide and resist are removed linearly with cycle count, so the clearing point can be predicted from a mid-process reflectometry check. About 0.55–0.65 µm of resist remains when the oxide clears. Exposure conditions change the final depth by less than 2 %; the deeper die shows the cost of running about one cycle past clearing.

![Measured line width versus layout across dose, focus and etch](figures/oxide-window-cd.png)

Line widths from 4 to 20 µm were measured against the layout at each stage (120 images, about 1000 line measurements). Openings are wider than drawn by a nearly constant offset, so a single per-edge mask bias corrects all widths. Dose shifts the offset more than focus, y-oriented lines print wider than x-oriented lines, and the etch itself changes width by less than the optical-measurement limit.

| Risk for the patterned wafer | Effect | Response |
|---|---|---|
| Cladding thickness varies between depositions | Clearing cycle shifts | Measure a witness, stop early and finish in single cycles |
| Etching past clearing | Removes material below the window | Reflectometry check before the final cycles |
| Width offset | Window wider than drawn | Per-axis mask bias from the measured offset |
| Sidewall angle not yet measured | Window-to-core spacing at the bottom is uncertain | Cross-section SEM before final layout |

These are test-die results.

### Patterned wafer result

![Cladding thickness across the patterned wafer and oxide left after 14 etch cycles](figures/patterned-reflectometry.png)

Before etching, reflectometry through the SiN-covered areas measured the PECVD cladding at 1.95 to 2.08 µm, about 130 nm thicker at the bottom of the wafer. After 14 cycles the top dies had cleared while the bottom dies still had 70 to 90 nm of oxide. The etch was stopped there. One more cycle would have thinned the exposed 150 nm SiN cores on the cleared dies, which cannot be undone, while the thin oxide floor only lowers window loss slightly. The wafer now holds cleared and floor-oxide dies that can be compared on chip.

![Window depth on four dies of the patterned wafer](figures/patterned-window-depth.png)

The same process opened the windows on every die of the patterned wafer. Depth was 2.00 to 2.05 µm on four dies (mean 2.02 µm). The waveguide core sits near the window center, and on narrow test windows the offset is under 1 µm. Top openings are about 1.3 µm wider per edge than drawn, which matches a sloped sidewall. Sidewall angle by cross-section SEM and optical loss through the windows remain to be measured.

## 7. Electron-Beam Write Inspection: Field Stitching

![Waveguide breaks on bends and rings with the fitted writing-field grid](figures/ebpg-stitching-examples.png)

*Optical micrographs after electron-beam writing and development. White dashed lines are the fitted field grid mapped into each image. Red circles mark breaks. (c) is a zoom of one break in (a). (f) is a die at the top of the wafer where the grid lines cross waveguides without breaks.*

Waveguides on a second patterned wafer were cut on bends, rings and taper tips after writing and development, while straight sections looked intact. Each of 32 optical images on 6 dies was registered to the layout by matching its edges, which places every one of the 44 breaks on the die and on the wafer.

### Where the images were taken

![Where each optical image was taken on the wafer and on each die](figures/ebpg-stitching-coverage.png)

*Top: the wafer with the footprint of every image (blue). Below, one block per die: the die with its waveguides as faint lines, every image footprint (blue) and the image shown (red), then that image turned into the die frame. Red circles mark breaks, white dashed lines the fitted field boundaries.*

### Tracing the cause

![Tracing one break from the microscope to the writing field](figures/ebpg-stitching-tracing.png)

*(a) One break in the microscope. (b) The layout file at the same place, rendered in a layout viewer. (c) Breaks on separate S-bends. (d) Grid-line crossings on the lower dies by crossing angle, with 95 % intervals.*

1. **Not the layout data.** At every break the layout is continuous (b). The layout polygons do not overlap, and the breaks do not sit on the cuts used to split the layout data.
2. **Not random resist failure.** Resist collapse or incomplete development would scatter breaks along the waveguides. Instead, breaks on separate waveguides line up on straight lines (c). 26 of 44 breaks lie within 15 µm of such a line, against 6.6 % for random points on the same waveguides.
3. **Writing-field boundaries.** The lines form a square grid with a pitch of 1000.01 ± 0.16 µm, the size of one writing field. Lines shifted by half a pitch break at 1 of 42 waveguide crossings, against 24 of 69 on the grid.
4. **Displacement across the boundary.** Waveguides that cross a boundary at 22° to 62° broke at 24 of 39 crossings, while waveguides perpendicular to the boundary broke at none of 23 (d). A field edge displaced across the boundary shifts an oblique waveguide sideways but leaves a perpendicular one continuous.
5. **Position on the wafer.** The die at the top of the wafer has no broken crossings (0 of 6 oblique), while the lower dies break at 21 of 24. The size of the stitching error depends on where the field sits on the wafer.

### Statistics

![Break positions and statistics against the fitted field grid](figures/ebpg-stitching-statistics.png)

The wafer map (a) shows the imaged areas and breaks with the fitted grid. Breaks cluster within a few µm of the grid lines (b). The broken share of crossings rises from the top die to the lower dies, and lines shifted by half a pitch almost never break (c). At a broken boundary the core is missing over about 6 µm (median, IQR 4.3 to 6.9 µm) and the two halves are offset sideways by about 1 µm (median 0.95 µm) (d).

The breaks are located from 20x and 10x optical images. Sub-micrometre offsets need SEM.

## What the study changes

Metrology constrains the geometry that should enter optical models. Reference paths, facet inspection and alignment scans are needed to distinguish process variation from interface loss. Complete fiber-to-chip efficiency and integrated sensing operation are not established by these examples.

[Evidence and disclosure scope](CONTENT_NOTES.md) · [Experimental portfolio](https://github.com/juh112/photonics-testbenches-public)

## Research status and future updates

This repository is a living engineering record, not a fixed device specification or a claim of completed system validation. New work can be added as separate, traceable studies while preserving earlier observations.

| Workstream | Current evidence | Possible next updates |
|---|---|---|
| **PIC component design** | Mode and transition simulations with documented model boundaries | New component variants, convergence studies, and design comparisons |
| **Fabrication & process control** | Patterned structures, oxide-window processing, and microscopy | Additional fabrication runs, cross-section inspection, and process comparisons |
| **Metrology & analysis** | SEM, AFM, reflectometry, and profilometry results | Repeated measurements, uncertainty analysis, and improved analysis scripts |
| **Optical interfaces & testing** | Preliminary 532 nm facet/alignment observations; image analysis of facet polishing on the patterned wafer | Reference-waveguide tests, alignment scans, and verified transmission measurements |

**Evidence convention:** *Simulated* refers to model predictions; *fabricated/observed* refers to physical structures or instrument observations; *validated* is reserved for measurements with appropriate controls. Planned work is not presented as a result.

Future results should be dated and linked to their supporting figures, scripts, or experiment notes where disclosure is permitted. Unpublished or sponsor-restricted designs, process details, and data remain outside this public repository.

## Copyright and use

© Jun Young Hong. All rights reserved. No license is granted. Copying, reuse, redistribution, publication, and use of any text, figure, image or data in this repository for training, fine-tuning or evaluating AI or machine-learning models are prohibited without prior written permission. Viewing and forking within GitHub, as required by the GitHub Terms of Service, are the only rights given. See [LICENSE](LICENSE).
