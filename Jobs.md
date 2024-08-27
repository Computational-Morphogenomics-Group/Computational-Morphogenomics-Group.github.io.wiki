# Overview
* Clusters are usually structured like below:


![hpc-architecture-explained-diagram](https://github.com/user-attachments/assets/43aa13e4-3b75-4a9a-943a-500fdb2d07d4)


* If you completed the [first tutorial](https://github.com/Computational-Morphogenomics-Group/Computational-Morphogenomics-Group.github.io/wiki/Cluster-%E2%80%90-Connecting), you can now get to the login node. You need to get to a compute node to actually run stuff.

This can be achieved (usually) in two ways:
1. **Getting an interactive job:** Gives you compute resources and lets you run free. Recommended for debugging & running things that require constant intervention (notebooks etc.)


2. **Submitting a job script:** Runs the predefined actions you specify. Recommended for parallelizing workflows and jobs you have already tested and want to run without you monitoring them.

* Below is a tutorial for interactive jobs, refer to [this guide](https://github.com/Computational-Morphogenomics-Group/Computational-Morphogenomics-Group.github.io/wiki/Jobs-%E2%80%90-Job-Scripts) for submitting job scripts.


# Interactive Jobs

* Enter the following to your terminal once you connect to the login node:
```
srun --pty -t 0-12:00 --ntasks=<NUM_CPU> --mem=<RAM>G -A <ACCOUNT_NAME> /bin/bash

// Replace: 
// - <NUM_CPU> with the number of CPUs desired
// - <RAM> with the memory desired (in GBs)
// - <ACCOUNT_NAME> with morphogenomics-lab for Ginsburg, morpheus for Insomnia

// If you require GPUs, add the option --gres=gpu:<NUM_GPU> and replace <NUM_GPU> with the number of GPUs you need.
``` 

If you need to make life easier, refer to the [basic bash scripting guide](about:blank) (add link here!). 
