# AWG to mm² Reference by Kaweei

A small, offline calculator and CSV lookup table for American Wire Gauge sizes 4/0 through 40 AWG.

## Use it

Download this repository and open `index.html` in a browser. No installation, dependencies, or internet connection are required for the calculator. The browser opens external reference links only if you click them.

The file [awg-to-mm2.csv](awg-to-mm2.csv) contains all 44 sizes. Import the `awg` column as **text** in spreadsheets to keep labels such as `4/0` unchanged.

| AWG | Nominal bare conductor diameter (mm) | Nominal cross-section (mm²) |
|---:|---:|---:|
| 4/0 | 11.684 | 107.22 |
| 18 | 1.0237 | 0.82305 |
| 30 | 0.25464 | 0.050926 |

## Calculation and limits

- Diameter: `d_mm = 0.127 × 92^((36 − n)/39)`.
- Area: `area_mm2 = π × d_mm² / 4`.
- AWG 1/0, 2/0, 3/0, and 4/0 correspond to formula indices 0, −1, −2, and −3.
- Values describe nominal bare, round solid conductors. They do not specify insulation outside diameter, stranded bundle diameter, current rating, or terminal fit. A nearby metric size is not automatically an approved substitute.

Reference: [NBS Copper Wire Tables, archived by NIST](https://nvlpubs.nist.gov/nistpubs/Legacy/circ/nbscircular31.pdf).

## Further reading

- [Kaweei AWG to mm² Conversion Chart and Wire Gauge Guide](https://www.kaweei.com/wire-harness-intro/awg-vs-mm2)
- [Kaweei wire, terminal and housing selection case](https://www.kaweei.com/wire-harness-intro/wire-harness-component-selection)
