# General usage

**How can I get started learning to use AutoDock-GPU?**

Best way to start running dockings is by following:

* [User-Guide](https://github.com/ccsb-scripps/AutoDock-GPU/wiki/User-Guide)
* [Developer-Guide](https://github.com/ccsb-scripps/AutoDock-GPU/wiki/Developer-Guide)

**What was the main motivation for developing AutoDock-GPU?**

Speeding up dockings leveraging the embarrasingly parallelism in the AutoDock LGA.

**What is the difference between AutoDock-GPU and AutoDock4.2.6?**

The AutoDock-GPU implementation involves modifications to the original AutoDock4.2.6 func-
tionality in order to better exploit parallel processing, and the execution performance, with-
out negatively affecting the docking quality. These modifications include the following:

* Arithmetic precision
* Arrangement of data structures
* (Genetic) selection scheme
* Specification of program arguments

**Can I run AutoDock-GPU on a CPU machine?**

Definitely! 
One of the main program's feature is the functionality portability thanks to its OpenCL implementation.

**Can I run AutoDock-GPU on Windows machine?**

This shoud be possible right away, although this wasn't tested yet.

# Enhancements

**Does AutoDock-GPU support flexible rings?**

Yes, similarly as in the original AutoDock4.2.6.

Corresponding development will be integrated into the mainline code soon.

# Collaboration and support

**I have ideas for further performance improvements, new features, and other suggestions**

**I need help for using AutoDock-GPU**

# Further reading
Go to [Index](https://github.com/ccsb-scripps/AutoDock-GPU/wiki).