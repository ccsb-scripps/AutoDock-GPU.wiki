# General usage

## _How can I get started using AutoDock-GPU?_

Best way to start running dockings using AutoDock-GPU in no-time is by following the [guideline for users](https://github.com/ccsb-scripps/AutoDock-GPU/wiki/Guideline-for-users).

## _What was the main motivation for developing AutoDock-GPU?_

Speeding up -- _the typically-long_ -- AutoDock executions by leveraging the embarrassingly parallelism in its LGA implementation. 

Preliminary development was part of the [OCLADock](https://git.esa.informatik.tu-darmstadt.de/docking/ocladock) project.

## _What is the difference between AutoDock-GPU and AutoDock4.2.6?_

The AutoDock-GPU implementation involves modifications to the original AutoDock4.2.6 functionality in order to better exploit parallel processing, and the execution performance, without negatively affecting the docking quality. These modifications include the following:

* Arithmetic precision
* Arrangement of data structures
* Genetic selection scheme
* Specification of program arguments

For details, read [the article](https://github.com/ccsb-scripps/AutoDock-GPU/wiki#citation) describing the implementation details of AutoDock-GPU.

## _Can I run AutoDock-GPU on a multi-core CPU machine?_

Definitely! One of the main program's feature is the functionality portability thanks to its OpenCL-based implementation.

## _Can I target other accelerator devices besides GPUs & CPUs?_

While this should be possible, one should also bear in mind that **performance portability** with OpenCL is not a guarantee!

Devices with a significantly different underlying architecture might not benefit 
from a typical data-parallelization approach. 

An example is [OCLADock-FPGA](https://git.esa.informatik.tu-darmstadt.de/docking/ocladock-fpga) that uses task parallelization for Intel FPGAs. The corresponding publication is available [here](https://github.com/ccsb-scripps/AutoDock-GPU/wiki/Publications#porting-to-other-accelerators).

## _Can I run AutoDock-GPU on Windows machine?_

Yes, we strive to provide OpenCL-enabled binaries for each major release and a Visual Studio project file can be found in the main folder.

# Enhancements

## _Does AutoDock-GPU support flexible rings?_

Yes, similarly as in the original AutoDock4.2.6.

Corresponding development will be integrated into the mainline code soon.

# Collaboration and support

## _I have ideas for further performance improvements, new features, and other suggestions_

Ideas are always welcome! 

If you have ideas or feature request, please add an entry under [issues](https://github.com/ccsb-scripps/AutoDock-GPU/issues).

If you want to contribute, please [read the contributor's guidelines](https://github.com/ccsb-scripps/AutoDock-GPU/wiki/Contributors) and then [create a pull request](https://help.github.com/en/articles/creating-a-pull-request).

## _I need help for using AutoDock-GPU_

Proceed as indicated [here](https://github.com/ccsb-scripps/AutoDock-GPU/wiki#support).

# Further reading
Go to [Wiki home](https://github.com/ccsb-scripps/AutoDock-GPU/wiki).