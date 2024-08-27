# Overview
* This page is intended to give first time bash users the minimum commands needed to operate on HPC systems.

# Navigation - Basics
* Each file & folder has an address on disk, specified by the **absolute path**, which looks like this: `/insomnia001/depts/morpheus/users`   
* You can also relatively define the addresses, which is called a **relative path**. So if you are currently at `/insomnia001`, then the relative path for `/insomnia001/depts` for you is just `depts`.
* To find out where you are, use `pwd`
* Use `cd <DIR>` to change directories. `.` stands for the current directory, while `..` stands for the parent directory. Using `cd` without arguments takes you to your home directory (ie. defaults to `cd $HOME`).
* Use `ls <DIR>` to list the files for `<DIR>`. If you provide no arguments, this will default to `ls .`

# Files & Folders
* Create empty files with `touch <FNAME>`, you can also use a text editor like `nano` or `vim`.
* Move files with `mv <SOURCE_PATH> <DEST_PATH>`.
* Remove files with `rm <FNAME>`. For directories, recursively remove with `rm -r <DIR>`.

# SLURM Specific
* SLURM is the name of the resource manager for the cluster.
* See running jobs with `squeue`, use `squeue -u <UNI>` to see only your jobs.
* You can use `sinfo -l` to get a rough estimate of how much resources are currently available on the cluster.
* Check node specific information with `scontrol show node`, similarly you can see detailed job information with `scontrol show job`. For both these commands, you can provide an optional ID to only see info for that specific object/  

# Environment Variables
* These are variables defined to keep track of very important stuff (ex. where your libraries are).
* The most important one for general users will be the `PATH` variable ( you can view it with `echo $PATH`). The folders including any script/binary you want to run need to be included in this string.
  

# Extras
* You can use `scp` to move files to/from the server.
* Pressing tab when writing commands / paths automatically completes them. Use it if you don't want to get frustrated in the long run.
* Use `readlink -f <PATH>` to get the absolute path for a file/folder.
 