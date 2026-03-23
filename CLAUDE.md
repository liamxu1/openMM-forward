# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

GPU-accelerated solver for inverse homogenization problems to design microstructures. Optimizes material density fields to achieve target elastic properties (bulk modulus, shear modulus, Poisson's ratio).

## Build Commands

```bash
# Create conda environment (first time only)
conda env create -f environment.yml
conda activate homo3d

# Build
mkdir build && cd build
cmake ..
make -j4

# Rebuild after code changes
cd build && make -j4
```

Requires CUDA 11+ and a GPU with compute capability 8.9 (Ada Lovelace architecture, e.g., RTX 40-series).

## Usage

### Calculate Mechanical Properties from Voxel Data

```bash
./homo3d calc <input_voxel_file> <output_file> <dimension> <Young's_modulus> <Poisson_ratio> <FEM_error> <threshold>
./homo3d calc_vdb <input_vdb_file> <output_file> <dim_x> <dim_y> <dim_z> <Young's_modulus> <Poisson_ratio> <FEM_error> <threshold>
```

### Convert Between Formats

```bash
./homo3d vdb2voxel <input.vdb> <output.bin> <resolution>
./homo3d voxel2vdb <input.bin> <output.vdb> <resolution>
```

### Optimization Mode

The optimization routines exist in `Framework.cu` (e.g., `example_opti_bulk`, `example_opti_npr`) but are not exposed via the current CLI. To run optimization:

1. Edit `Framework.cu` and implement `example_yours(cfg::HomoConfig config)`
2. Modify `main.cpp` to call `runCustom(config)` with a configured `cfg::HomoConfig`
3. Rebuild

Available initialization types (`-init`): `randc`, `manual`, `noise`, `P`, `G`, `D`, `IWP`
Symmetry options (`-sym`): `reflect3`, `reflect6`, `rotate3`, `none`

## Architecture

### Directory Structure

- **homogenization/**: FEM solver and elastic tensor computation. `Homogenization` class manages the computational domain. Uses multigrid (MG) preconditioner for solving linear systems.
- **AutoDiff/**: Tensor expression library with automatic differentiation. `TensorVar<T>` represents differentiable density fields. Chain operations like `rho.pow(3)` or `rho.conv(...)` to build material interpolation.
- **optimization/**: OC (Optimality Criteria) and MMA (Method of Moving Asymptotes) optimizers. `OCOptimizer` for single-objective, `MMAOptimizer` for constrained problems.
- **culib/**: CUDA utilities - memory buffers, vector operations, warp-level primitives.
- **voxelIO/**: OpenVDB integration for reading/writing density fields.
- **cuda_helper/**: NVIDIA CUDA helper utilities for error handling, timing, etc.

### Key Types

- `cfg::HomoConfig`: Configuration struct (defined in `cmdline.h`) with resolution, material properties, optimization parameters
- `Tensor<float>`: 3D GPU tensor for density fields
- `TensorVar<float>`: Differentiable tensor wrapper in AutoDiff
- `var_tsexp_t<>`: Differentiable tensor expression type alias
- `elastic_tensor_t<float, Expr>`: Elastic stiffness tensor expression
- `Homogenization`: Main class that wraps Grid and MG solver for computing homogenized elastic properties

### Data Flow (calc/calc_vdb commands)

1. Load density field from VDB or binary voxel file into `Tensor<float>`
2. Create `Homogenization` domain with material properties
3. Wrap density in `var_tsexp_t<>` expression
4. Call `genCH()` to compute elastic tensor
5. Output 6x6 stiffness matrix to text file

### Optimization Flow (Framework.cu examples)

1. Create `Homogenization` domain and `TensorVar<float>` density field
2. Initialize density via `initDensity()` (supports TPMS patterns like P, G, D, IWP)
3. Define material interpolation: `auto rhop = rho.pow(3);`
4. Create elastic tensor: `elastic_tensor_t<float, decltype(rhop)> Ch(hom, rhop);`
5. Define objective (e.g., bulk modulus from diagonal elements of Ch)
6. Optimization loop: eval objective → backward() → symmetrize sensitivity → update density

### Adding Custom Objectives

Edit `Framework.cu` and implement `example_yours(cfg::HomoConfig config)`:

```cpp
void example_yours(cfg::HomoConfig config) {
    setPathPrefix(config.outprefix);
    Homogenization hom(config);
    TensorVar<float> rho(config.reso[0], config.reso[1], config.reso[2]);
    initDensity(rho, config);
    rho.value().toVdb(getPath("initRho"));  // save initial state

    auto rhop = rho.pow(3);  // SIMP material interpolation
    elastic_tensor_t<float, decltype(rhop)> Ch(hom, rhop);

    // Bulk modulus objective (maximize sum of diagonal terms)
    auto objective = -(Ch(0,0) + Ch(1,1) + Ch(2,2) +
                       (Ch(0,1) + Ch(0,2) + Ch(1,2)) * 2) / 9.f;

    OCOptimizer oc(0.001, config.designStep, config.dampRatio);
    for (int iter = 0; iter < config.max_iter; iter++) {
        float val = objective.eval();
        objective.backward(1);
        symmetrizeField(rho.diff(), config.sym);
        oc.filterSens(rho.diff(), rho.value(), config.filterRadius);
        oc.update(rho.diff(), rho.value(), config.volRatio);
        symmetrizeField(rho.value(), config.sym);
    }
    rho.value().toVdb(getPath("rho"));
    Ch.writeTo(getPath("C"));
}
```

For constrained optimization (multiple objectives), use `MMAOptimizer` instead of `OCOptimizer`. See `example_opti_shear_isotropy()` in Framework.cu for reference.

## Output Files

- `rho` (OpenVDB): Optimized density field
- `C` (binary): Elastic stiffness matrix (36 floats, row-major 6x6)
- `initRho`: Initial density field for reproducibility

## Version Branches

- `master` (default): FP16, faster but less accurate. Use `-relthres` >= 1e-2
- `mix-fp64`: FP64 for higher accuracy. Supports smaller tolerances like 1e-6

## Debugging

The codebase uses several CUDA error-checking macros:
- `AbortErr()`: Checks for CUDA errors and aborts if found
- `cuda_error_check`: Macro for error checking at function exit

For debugging CUDA issues, check the logger output from `Homogenization::logger()`. GPU memory is managed via unified/managed memory by default (`useManagedMemory = true`).