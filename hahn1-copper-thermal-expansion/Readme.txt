hahn1: thermal expansion of copper (NIST Hahn1), exported by Equatum

What the FMU represents
-----------------------
The equation Equatum found for the 236 readings of the NIST reference data set Hahn1
(thermal expansion of copper against temperature):

  y = 5.756451546918674 / (-2.4183835833971744E-06 * x^1.5 + 1624.8695357335387 / x^2 + 0.5820764432246518)^2

Input:   x, temperature in K (the data run from 14.13 to 851.61)
Outputs: y, thermal expansion coefficient of copper
         in_range, 1 while x is inside the range of the data, 0 while it is outside

Files
-----
hahn1.fmu       FMI 2.0, Co-Simulation and Model Exchange
hahn1-cs.fmu    the same model, Co-Simulation only
hahn1-me.fmu    the same model, Model Exchange only
hahn1_in.csv    input: x rises linearly from 20 K to 840 K in 10 s (inside the range of the data)
hahn1_ref.csv   reference: y and in_range every 0.1 s, computed in double precision from the equation above
hahn1_ref.opt   start 0 s, stop 10 s, step 0.01 s, relative tolerance 1e-4
hahn1.csv       y and in_range at the 236 readings of the data set (columns x, y, in_range; no header row)

The reference files apply to all three FMUs.

FMI features that can be tested
-------------------------------
- Co-Simulation and Model Exchange in one FMU, and each interface alone
- A static function: no states, no event indicators, no dependence on time
- Start value, min and max of the input in the model description
- An extra output (in_range), and a log message each time the input leaves the range of the data

Co-Simulation and the reference
-------------------------------
The FMU computes its outputs as soon as the inputs are set. An importer that reads the outputs
after fmi2DoStep, before it sets the next input, sees the value for the input of the previous
communication point: one communication step late. FMPy and Simulink do this. Compare Co-Simulation
results with the reference shifted by one communication step. Model Exchange results equal the
reference.

Checked on 12 December 2026
---------------------------
FMPy 0.3.32 on 64-bit Linux, all three FMUs:
- Model Exchange: equal to hahn1_ref.csv within 1.1e-14
- Co-Simulation: equal to hahn1_ref.csv one communication step late, within 1.4e-14
- in_range as in the reference
- FMPy's validate_fmu: no problem found
The other tools are listed in README.md at the top of the repository.

Provided by InZoner Ltd, the maker of Equatum (https://equatum.eu).
