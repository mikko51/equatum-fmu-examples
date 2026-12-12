<img src="equatum-logo.png" width="72" alt="Equatum">

# Equatum FMU examples

Functional Mock-up Units (FMI 2.0) exported by [Equatum](https://equatum.eu), together with the values each one must return and the tools they have been run in.

Provided by InZoner Ltd, the maker of Equatum. These pages are not provided by the Modelica Association or the FMI Project.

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
| `hahn1_in.csv` | Input signal: `x` rises linearly from 20 K to 840 K in 10 s |
| `hahn1_ref.csv` | Reference: `y` and `in_range` every 0.1 s for that input |
| `hahn1_ref.opt` | Start and stop time, step size and tolerance of the reference |
| `Readme.txt` | What the FMU represents and which FMI features it tests |
| `hahn1.csv` | The values to expect at each of the 236 readings: `x`, `y`, `in_range`, no header row |

The `_in.csv`, `_ref.csv`, `_ref.opt` and `Readme.txt` files follow the conventions for compatibility information of the [FMI tools list](https://github.com/modelica/fmi-standard.org/blob/main/CONTRIBUTING.md). The reference values are computed in double precision from the equation, separately from the FMU. They apply to all three FMUs.

The three FMUs are the files that [equatum.eu/fmu-from-data](https://equatum.eu/fmu-from-data) offers as its sample, downloaded on 12 December 2026 and not changed.

## The model

```
y = 5.756451546918674 / (-2.4183835833971744E-06 * x^1.5 + 1624.8695357335387 / x^2 + 0.5820764432246518)^2
```

The same text is in `documentation/README.txt` inside each FMU.

## What an Equatum FMU is

- FMI 2.0. A static function: no states, no events, no dependence on time.
- Binaries for 64-bit Windows and 64-bit Linux, and the C sources.
- Each input carries its start value and the range of the data in the model description (`min`, `max`).
- The output `in_range` is 1 while every input is inside the range of the data the equation was fitted to, and 0 while one is outside. Outside the range the FMU still computes the equation (an extrapolation) and logs one warning that names the input each time the inputs leave the range.
- Where the equation has no finite value the FMU returns NaN or infinity with a warning.

## Tested

Runs of 12 December 2026.

| Tool | Platform | Files | Result |
|---|---|---|---|
| FMI-VDM-Model (check against the FMI 2.0 standard) | 64-bit Windows | all three | "No errors found." for each |
| fmusim, `validate` | 64-bit Windows | all three | Exit code 0 for each |
| Simulink R2026b Update 1 | 64-bit Windows | `hahn1-cs.fmu`, `hahn1-me.fmu` | 236 of 236 readings of `hahn1.csv`, largest difference 5.6e-16, fixed-step solver |
| OMSimulator v2.1.3 (OpenModelica 1.27.1) | 64-bit Windows | `hahn1-cs.fmu` and `hahn1.fmu` as Co-Simulation; `hahn1-me.fmu` and `hahn1.fmu` as Model Exchange | 236 of 236 readings of `hahn1.csv` in each of the four |
| FMPy 0.3.32 | 64-bit Linux | all three, with `hahn1_in.csv` | Model Exchange equal to `hahn1_ref.csv` within 1.1e-14; Co-Simulation equal to it one communication step late, within 1.4e-14; `validate_fmu` found no problem |

Timing in Co-Simulation: the FMU computes its outputs as soon as the inputs are set. Simulink and FMPy read the outputs after the step, before they set the next input, so in Co-Simulation the output follows the inputs one communication step later. In Model Exchange it follows in the same step. Compare Co-Simulation results with the reference shifted by one step.

Not tried: Dymola, Ansys, a variable-step solver in Simulink. On Linux only FMPy has been run.

## Check it yourself

1. Import one of the FMUs into your simulation tool (in Simulink: the FMU block).
2. Feed the first column of `hahn1.csv` to the input `x`, and compare the output `y` with the second column and `in_range` with the third.
3. Or simulate from 0 to 10 s with `hahn1_in.csv` as the input and compare with `hahn1_ref.csv`.
4. Feed a value below 14.13 or above 851.61: `in_range` goes to 0 and the FMU logs a warning.

## Data

Hahn1 is one of the reference data sets for nonlinear regression of the NIST Statistical Reference Datasets (StRD): Hahn, T., thermal expansion of copper, 236 observations. [itl.nist.gov/div898/strd/nls/data/hahn1.shtml](https://www.itl.nist.gov/div898/strd/nls/data/hahn1.shtml)

## Questions

support@equatum.eu
