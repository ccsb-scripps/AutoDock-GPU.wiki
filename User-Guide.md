# Installation

## System requirements

| Architecture | Operating system                        |
|:------------:|:---------------------------------------:|
| Intel x86_64 | CentOS 6.8 / Ubuntu 16.04               |

## Software requirements

| Operating system | CPU accelerator              | GPU accelerator                |
|:-----------------|:----------------------------:|:------------------------------:|
| Linux            | Intel SDK for OpenCL 2017    | AMD APP SDK v3.0 / CUDA v10.0  |

Other configurations would likely work as well, but are untested.

## Before compiling and / or executing

**The corresponding environmental variables must be defined**
* CPU accelerator : `$(CPU_INCLUDE_PATH)` and `$(CPU_LIBRARY_PATH)`
* GPU accelerator : `$(GPU_INCLUDE_PATH)` and `$(GPU_LIBRARY_PATH)`
* Both platforms: `$(LD_LIBRARY_PATH)`

**Explanation**
* `$(CPU_INCLUDE_PATH)` / `$(GPU_INCLUDE_PATH)`: paths containing the OpenCL header files, i.e. `CL/cl.h`, `CL/cl.hpp`, and `opencl.h`.
* `$(CPU_LIBRARY_PATH)` / `$(GPU_LIBRARY_PATH)`: paths containing the OpenCL shared library, i.e. `libOpenCL.so`.

The following environment variables are _usually_ set by the corresponding driver installer: `$INTELOCLSDKROOT`, `$AMDAPPSDKROOT`, and `$CUDAROOT`. 

If they are defined, they can be used to set the required include and library paths:

```zsh
% echo $INTELOCLSDKROOT
/opt/intel/opencl-1.2-sdk-6.0.0.1049

% export CPU_INCLUDE_PATH=$INTELOCLSDKROOT/include
% export CPU_LIBRARY_PATH=$INTELOCLSDKROOT/lib/x64
```

```zsh
% echo $AMDAPPSDKROOT
/opt/AMDAPPSDK-3.0

% export GPU_INCLUDE_PATH=$AMDAPPSDKROOT/include
% export GPU_LIBRARY_PATH=$AMDAPPSDKROOT/lib/x64_86
```

```zsh
% echo $CUDAROOT
/usr/local/cuda-8.0

% export GPU_INCLUDE_PATH=$CUDAROOT/include
% export GPU_LIBRARY_PATH=$CUDAROOT/lib64
```

## Compilation

The basic compilation requires the specify the target accelerator:

```zsh
make DEVICE=<TYPE>
```

| Parameters | Description            | Values                           |
|:----------:|:----------------------:|:--------------------------------:|
| `<TYPE>`   | Accelerator chosen     | `CPU`, `GPU`                     |

After successful compilation, the host binary **ocladock_&lt;type&gt;_&lt;N&gt;wi** is placed under [bin](./bin).

| Binary-name portion | Description            | Values                         |
|:-------------------:|:----------------------:|:------------------------------:|
| **&lt;type&gt;**    | Accelerator chosen     | `cpu`, `gpu`                   |

# Usage

## Basic
```zsh
./bin/ocladock_<type>_<N>wi -ffile <receptor>.maps.fld -lfile <ligand>.pdbqt
```
| Mandatory options | Description   | Value                     |
|:-----------------:|:-------------:|:-------------------------:|
| -ffile            |Receptor file   |&lt;receptor&gt;.maps.fld   |
| -lfile            |Ligand file    |&lt;ligand&gt;.pdbqt       |

## Example
```zsh
./bin/ocladock_gpu_64wi -ffile ./FIXME/1stp_receptor.maps.fld -lfile ./FIXME/1stp_ligand.pdbqt

<ADD OUTPUT>
```

By default the output log file is written in the current working folder. Examples of output logs can be found under [examples/output FIXME](examples/output/).

## Supported arguments

| Argument | Description                  | Default value |
|:---------|:-----------------------------|--------------:|
| -nrun    | # Docking runs               | 1             |
| -nev     | # Energy evaluations         | 2500000       |
| -ngen    | # Generations                | 27000         |
| -lsit    | # Local-search iterations (max.) | 300       |
| -psize   | Population size              | 150           |
| -mrat    | Mutation rate                | 2 (%)         |
| -crat    | Crossover rate               | 80 (%)        |
| -lsrat   | Local-search rate            | 6 (%)         |
| -trat    | Tournament rate              | 60 (%)        |
| -resnam  | Name for docking output log  | "docking"     |
| -hsym    | Handle symmetry in RMSD calc.| 1             |

For a complete list of available arguments and their default values, check: [getparameters.cpp FIXME](host/src/getparameters.cpp).

# Further reading

Go to [Index FIXME](doc/readme/home.md).