# Model conformance tests

[![Conformance](https://github.com/pwn-model/conformance/actions/workflows/conformance.yml/badge.svg)](https://github.com/pwn-model/conformance/actions/workflows/conformance.yml)

Tests for conformance between the two PWN model implementations,
[pwn](https://github.com/pwn-model/pwn) (Go) and
[PWNModel.jl](https://github.com/pwn-model/PWNModel.jl) (Julia).

Both implementations run the same headless config, and their CSV output must be identical.
That config is generated from the documented model parameters
([`model-spec/parameters.yaml`](https://github.com/pwn-model/model-spec/blob/main/parameters.yaml)),
merged with [`configs/base.yaml`](https://github.com/pwn-model/conformance/blob/main/configs/base.yaml),
which holds what is not a model parameter (seed, reporters).
As both models reject unknown and missing parameters, running them with it also checks
that the documented parameters are exactly those the models take.

A second config, with [`configs/tiff.yaml`](https://github.com/pwn-model/conformance/blob/main/configs/tiff.yaml)
instead of `base.yaml`, initializes the landscape from a GeoTIFF file (`InitFromTiff`) instead of randomly.

Further, the documented parameters themselves are checked,
as well as that the default configs shipped with both models match them.

## Running locally

With `model-spec/`, `pwn/` and `PWNModel.jl/` checked out next to this repository:

```sh
python scripts/check_params.py      # checks parameters.yaml, and the models' config.yaml files against it
python scripts/params_to_config.py  # generates the config from parameters.yaml  -> out/default.yaml
scripts/run_go.sh                   # runs the Go model with out/default.yaml     -> out/go/
scripts/run_julia.sh                # runs the Julia model with out/default.yaml  -> out/julia/
python scripts/compare.py           # compares the outputs as numbers, non-zero exit on mismatch
```

The scripts optionally take other config files and output directories as arguments.
For the landscape from a GeoTIFF file:

```sh
python scripts/params_to_config.py -b configs/tiff.yaml -o out/tiff.yaml
scripts/run_go.sh out/tiff.yaml out/tiff/go
scripts/run_julia.sh out/tiff.yaml out/tiff/julia
python scripts/compare.py out/tiff/go out/tiff/julia
```

The Python scripts require [PyYAML](https://pypi.org/project/PyYAML/) (except `compare.py`).

## CI

The workflow [conformance.yml](.github/workflows/conformance.yml) runs nightly and on pull requests,
with all repositories at their default branch.
It can also be triggered manually (Actions → Conformance → Run workflow),
with the refs of both model repositories and of model-spec as inputs.
The generated config and the model outputs are uploaded as a workflow artifact.
