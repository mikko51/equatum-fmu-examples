# Equatum FMU examples

Functional Mock-up Units (FMI 2.0) exported by [Equatum](https://equatum.eu), together with the values each one must return and the tools they have been run in.

Equatum takes a data table, finds an equation for it and exports the equation as C code or as an FMU. How that works, with a table of your own: [equatum.eu/fmu-from-data](https://equatum.eu/fmu-from-data).

## What is here

| Folder | Model | Input | Outputs |
|---|---|---|---|
| [`hahn1-copper-thermal-expansion/`](hahn1-copper-thermal-expansion/) | Thermal expansion of copper: the equation found for the 236 readings of the NIST reference data set Hahn1 | `x`, temperature in K (data from 14.13 to 851.61) | `y`, thermal expansion coefficient of copper; `in_range` |

The files of a folder:

| File | What it is |
|---|---|
| `hahn1.fmu` | Co-Simulation and Model Exchange in one file |
| `hahn1-cs.fmu` | Co-Simulation alone |
| `hahn1-me.fmu` | Model Exchange alone |
| `hahn1.csv` | The values to expect: `x`, `y`, `in_range` at each of the 236 readings, no header row. Computed from the equation separately from the FMU. |

The three FMUs are the files that [equatum.eu/fmu-from-data](https://equatum.eu/fmu-from-data) offers as its sample, downloaded on 12 December 2026 and not changed.

## The model

```
y = 5.756451546918674 / (-2.4183835833971744E-06 * x^1.5 + 1624.8695357335387 / x^2 + 0.5820764432246518)^2
```

The same text is in `documentation/README.txt` inside each FMU.

## What an Equatum FMU is

- FMI 2.0. A static function: no states, no events, no dependence on time.
- Binaries for 64-bit Windows and 64-bit Linux.
- Each input carries its start value and the range of the data in the model description (`min`, `max`).
- The output `in_range` is 1 while every input is inside the range of the data the equation was fitted to, and 0 while one is outside. Outside the range the FMU still computes the equation (an extrapolation) and logs one warning that names the input each time the inputs leave the range.
- Where the equation has no finite value the FMU returns NaN or infinity with a warning.

## Tested

Run of 12 December 2026 on 64-bit Windows. Every row of `hahn1.csv` was fed to the FMU and its outputs compared with the file.

| Tool | Files | Result |
|---|---|---|
| FMI-VDM-Model (check against the FMI 2.0 standard) | all three | "No errors found." for each |
| fmusim, `validate` | all three | Exit code 0 for each |
| Simulink R2026b Update 1 | `hahn1-cs.fmu`, `hahn1-me.fmu` | 236 of 236 rows, largest difference 5.6e-16, fixed-step solver |
| OMSimulator v2.1.3 (OpenModelica 1.27.1) | `hahn1-cs.fmu` and `hahn1.fmu` as Co-Simulation; `hahn1-me.fmu` and `hahn1.fmu` as Model Exchange | 236 of 236 rows in each of the four |

What the runs showed about timing in Simulink: as Co-Simulation the output follows the inputs one communication step later; as Model Exchange it follows in the same step.

Not tried: Dymola, Ansys, a variable-step solver in Simulink, and the Linux binary in the tools above.

## Check it yourself

1. Import one of the FMUs into your simulation tool (in Simulink: the FMU block).
2. Feed the first column of `hahn1.csv` to the input `x`.
3. Compare the output `y` with the second column, and `in_range` with the third.
4. Feed a value below 14.13 or above 851.61: `in_range` goes to 0 and the FMU logs a warning.

## Data

Hahn1 is one of the reference data sets for nonlinear regression of the NIST Statistical Reference Datasets (StRD): Hahn, T., thermal expansion of copper, 236 observations. [itl.nist.gov/div898/strd/nls/data/hahn1.shtml](https://www.itl.nist.gov/div898/strd/nls/data/hahn1.shtml)

## Questions

support@equatum.eu
