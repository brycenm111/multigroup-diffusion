# Multigroup neutron diffusion in a slab

Steady-state, fixed-source, one-dimensional multigroup diffusion with heterogeneous materials. The original example has two materials, two energy groups, vacuum on the left and reflection on the right. Material properties are synthetic.

## Start here

Download `Multigroup_Diffusion_Code.zip` from this repository, unzip it, and open a terminal in the extracted folder. Use Python 3.11 or newer. The ZIP contains the Python source files, standard inputs, computed outputs, figures, dependencies and another copy of these instructions.

On macOS/Linux:
```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python solver.py inputs/example_two_group.json --output results/my_run
```

On Windows PowerShell:
```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe solver.py inputs/example_two_group.json --output results/my_run
```

`solver.py` is the entry point. Supply the input filename as shown; running it without an input prints usage instructions. `verification.py` and `course_reference.py` are imported helpers, not separate entry points.

## Additional example input and corresponding output

- Input: `inputs/example_two_group.json`
- Included output: `results/example_two_group/`
- Plot: `results/figures/example_two_group.png`

This example is beyond the ten prescribed one-group tests. Material A spans 0 to 4 cm with 160 cells; B spans 4 to 10 cm with 240 cells. Only group 1 in A has an external source. Scattering connects the two groups in both directions.

Expected values (small floating-point differences are normal): source = 4.0, absorption = 2.5106117139, outward leakage = 1.4893882861, right currents = [0, 0].

## Outputs

Each run saves `flux.csv` (position and group/total flux), `currents.csv` (face currents, positive rightward), `diagnostics.json` (balance and residual), `input_echo.json`, `cell_inputs.csv`, and `run_info.json`. Rates are per unit transverse area.

## What to edit

Copy the example to a new JSON file and change region widths, integer cell counts, absorption vectors, scattering matrices, sources or boundary choices. Keep the same group count in every region. Scattering rows are the origin group; columns are the destination group. Widths are cm, cross sections cm^-1, sources neutrons/(cm^3 s). Diffusion defaults to 1/(3 total cross section). Boundaries are `vacuum` or `reflecting`. Interfaces align with cell faces.

Run the modified file with `python solver.py inputs/YOUR_FILE.json --output results/YOUR_RUN`.

## Reproduce all checks

With the environment activated:
```sh
python run_study.py
```
On Windows use `.\.venv\Scripts\python.exe run_study.py`.

This regenerates the standard 11 inputs, their outputs, two figures and summary tables, and prints `all checks passed` on success. Do not use Python's `-O` option because the checks use assertions. Keep custom inputs under different filenames; the study overwrites its standard inputs.

Checks include ten one-group analytical comparisons, ten published-check reproductions, the additional two-group example, six mesh levels, uniform reflecting and uncoupled-group checks, zero source, invalid cross-section rejection and singular-system rejection. The example relative maximum flux error is about 2.8844e-5; finest observed order is about 1.9963.

## Boundary convention and limitations

The main solver uses a physical-surface Robin vacuum condition. The printed instructional benchmarks use extrapolated zero-flux endpoints with extended material/source regions. `course_reference.py` reproduces that distinct convention; `results/benchmarks.csv` labels main-solver, analytical, published and reproduced values separately. The analytical helper matches the main solver's boundaries.

No fission, eigenvalue, time-dependent, transport or adaptive-mesh calculation is included. The reference helper requires invertible reaction matrices for its test cases.

Implementation provenance is retained in the source and saved runtime metadata.
