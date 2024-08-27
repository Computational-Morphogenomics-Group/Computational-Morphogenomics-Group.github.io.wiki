# Overview

* Job scripts are used to send predefined actions to execute to the compute nodes. 
* Normally you cannot (and should not) interact with what a running a job is doing, so a common approach is saving desired outputs from these into files.
* Can be parallelized across parameters easily through [array jobs](about:blank) (add link here!).

# Basic Job Script
* You can use the following template for a job script:

```
#!/bin/bash
#SBATCH --job-name=example_job       
#SBATCH --account=<ACCOUNT>                                      
#SBATCH --ntasks=<NUM_CPU>                              
#SBATCH --mem=<RAM>G                  
#SBATCH --time=2-12:00:00                        
#SBATCH --output=out_job-%j.log        


echo 'I am a job, beep boop'           # This is the job body, whatever you want to execute goes here
```

* The header part specifies metadata / resources for the job, while the body runs whatever code you put into it.

* You should paste the code block into a text file, modify the necessary fields and save it with a name like `job.sh`. Afterwards, you can submit it with `sbatch job.sh`.  


# Extras

* Outputs in interactive jobs are printed to the standard output & error streams, which appear on your screen. Since scripts run on the background, these are printed to the log file specified by `--output`.
* If you need GPUs, add the line `#SBATCH --gres=gpu:1` to your job header. 
* `sbatch` can pass parameters by index much like running a job script locally.
  

