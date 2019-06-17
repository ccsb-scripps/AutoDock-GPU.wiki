# General usage

**How can I get started learning to use AutoDock-GPU?**

Best way to start running dockings in no-time is by following the [guideline for users](https://github.com/ccsb-scripps/AutoDock-GPU/wiki/Guideline-for-users).

**What was the main motivation for developing AutoDock-GPU?**

Speeding up (the typically-long) AutoDock executions by leveraging the embarrasingly parallelism in its LGA implementation.

**What is the difference between AutoDock-GPU and AutoDock4.2.6?**

The AutoDock-GPU implementation involves modifications to the original AutoDock4.2.6 functionality in order to better exploit parallel processing, and the execution performance, without negatively affecting the docking quality. These modifications include the following:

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

Ideas are always welcome! 

If you have ideas or feature request, please add an entry under [issues](https://github.com/ccsb-scripps/AutoDock-GPU/issues).

If you want to contribute, please [create a pull request](https://help.github.com/en/articles/creating-a-pull-request).

**I need help for using AutoDock-GPU**

Proceed as [indicated here](https://github.com/ccsb-scripps/AutoDock-GPU/wiki#support).

# Further reading
Go to [Wiki home](https://github.com/ccsb-scripps/AutoDock-GPU/wiki).