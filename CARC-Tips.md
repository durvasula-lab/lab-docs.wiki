# Loading R

`module load gcc/11.3.0 openblas/0.3.20 r/4.4.1`

For other versions of R, use `module spider r`

# Interactive nodes

Don't run anything computationally intensive on the login node. Instead, request an interactive job:

`salloc -p main --time=02:00:00 --ntasks=8 --mem=16G`

You can add an alias in your `~.bashrc` to make this easier:

`alias int='salloc -p main --time=02:00:00 --ntasks=1 --mem=16G'`

# Check on running jobs

You can create the following aliases in your ~/.bashrc to make it easier to check on jobs:

`alias myjobs='squeue -u [YOUR USERNAME]'`

This version runs it every two seconds using the `watch` command

`alias myjobsw='watch squeue -u [YOUR USERNAME]'`

# Saving temporary files

You should use the scratch space to save temporary files (e.g. intermediate output from a job or log files). There is a Scratch is located at:

`/scratch1/[YOUR USERNAME]`

You have 10TB of storage space and files are deleted after 30 days.


