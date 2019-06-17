# About

Welcome to the AutoDock-GPU wiki!

AutoDock-GPU is an OpenCL implementation of AutoDock LGA. 

Main project is hosted under https://ccsb.scripps.edu/autodock

# Features

It leverages the embarrasingly parallelism of AutoDock LGA, by processing ligand-receptor poses in parallel over multiple compute units.

Besides the legacy Solis-Wets local search method, **AutoDock-GPU adds newly implemented local-search methods based on gradients of the scoring function**. 

One of these methods, **ADADELTA**, has proven to **increase significantly the docking quality in terms of RMSDs and scores**.

# License

AutoDock-GPU is released under the GNU GPLv2 license. The text of the license can be found [here](https://github.com/ccsb-scripps/AutoDock-GPU/blob/master/LICENSE).

# Guidelines

* [Users](https://github.com/ccsb-scripps/AutoDock-GPU/wiki/Guideline-for-users)
* [Developers](https://github.com/ccsb-scripps/AutoDock-GPU/wiki/Guideline-for-developers)


# Citation

A paper describing the OpenCL implementation of AutoDock4 was published in [`ADD JOURNAL`], in [`ADD DATE`].

If you find AutoDock4-OpenCL useful for your work, please cite it as:

```
HERE ADD THE EVENTUAL BIBTEX
```

# Support

If you encounter any issues or have any questions, please use any of the following:

* The GitHub issues page: https://github.com/ccsb-scripps/AutoDock-GPU/issues
* The AutoDock4 mailing list: http://autodock.scripps.edu/mailing_list

You can also contact the main developers via email:

* Diogo Santos Martins: diogom@scripps.edu 
* Leonardo Solis-Vasquez: leonardosolis86@gmail.com
