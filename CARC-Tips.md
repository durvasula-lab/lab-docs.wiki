# Loading R

`module load gcc/11.3.0 openblas/0.3.20 r/4.4.1`

For other versions of R, use `module spider r`

# Interactive nodes

Don't run anything computationally intensive on the login node. Instead, request an interactive job:

`salloc -p main --time=02:00:00 --ntasks=1 --mem=16G`

You can add an alias in your `~/.bashrc` to make this easier:

`alias int='salloc -p main --time=02:00:00 --ntasks=1 --mem=16G'`

Then, just type `int` when you're logged in to request an interactive node. 

# Log in faster

If you add `alias carc='ssh [YOUR USERNAME]@discovery.usc.edu'` to your local computer `~/.bashrc` or `~/.zshrc`, you can login just by typing `carc`. You can make this even faster by creating an SSH key. See here: https://hpc-discourse.usc.edu/t/how-to-set-up-ssh-keys-for-faster-login-w-o-password/128

Note that you need to connect to the VPN if you are off campus.

If you are having trouble connecting to CARC via the terminal, but can access CARC OnDemand (the online version), it may be due to the a Mac issue in which there is a delay between the time you connect to VPN and when the DNS cache refreshes. You can manually force a cache refresh like so:
```
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```
Though it may be easier to just add the IP address to your /etc/hosts file (email CARC to get the IP address).

# Check on running jobs

You can create the following aliases in your ~/.bashrc to make it easier to check on jobs:

`alias myjobs='squeue -u [YOUR USERNAME]'`

This version runs it every two seconds using the `watch` command

`alias myjobsw='watch squeue -u [YOUR USERNAME]'`

# Saving temporary files

You should use the scratch space to save temporary files (e.g. intermediate output from a job or log files). Scratch is located at:

`/scratch1/[YOUR USERNAME]`

You have 10TB of storage space and files are deleted after 30 days.

# Array jobs

You will often have to run multiple jobs with different parameter combinations (for example over a set of chromosomes or simulation replicates). A good way to do this is with array jobs in Slurm. In the Slurm header, you can set `#SBATCH --array=1-22`, which will start 22 jobs when you submit the job script. Each job will have access to a variable called `$SLURM_ARRAY_TASK_ID`, which is set to the job array number (i.e. the third job will have that variable equal 3). This is useful for e.g. chromosome numbers.

You can extend this to many parameters with the following workflow. First, you will create a separate script that creates a parameter file:

`make_combinations.sh`:
```
param1=(1 2 3)
param2=(a b c)
for p1 in "${param1[@]}"; do
    for p2 in "${param2[@]}"; do
        echo $p1 $p2 >> parameters/params.txt
    done
done
```

Find out the number of array jobs with `wc -l parameters/params.txt`

Then in your job script that you submit to Slurm, you can get the parameters back using the following

```
PARAM_FILE=./parameters/params.txt
I_LINE=$SLURM_ARRAY_TASK_ID
params=$(head -n $I_LINE  $PARAM_FILE | tail -n 1)
p1=`echo $params | cut -f 1 -d ' '`
p2=`echo $params | cut -f 2 -d ' '`
```

Now, you can use the shell variables `$p1` and `$p2` to access the parameters.

If you'd like to modify `make_combinations.sh` to only create unique combinations (e.g., the upper triangle in a square matrix), use this instead:

`unique_pairs.sh`:
```
#!/bin/bash

param1=($(cat files1.txt))  # Read file names into an array
param2=("${param1[@]}")    # Use the same array for param2

# Create the output directory if it doesn't exist
mkdir -p parameters

# Nested loop to iterate through the upper triangle of the matrix
for ((i = 0; i < ${#param1[@]}; i++)); do
    for ((j = i; j < ${#param2[@]}; j++)); do
        # Print only pairs where the indices are different
        if [ "$i" -ne "$j" ]; then
            echo "${param1[i]} ${param2[j]}" >> parameters/params.txt
        fi
    done
done
```

# Troubleshooting Slurm

**Example:** Your jobs are not finishing before they time out, but you know they should be completing within the alotted time.

**Possible solution:** Some nodes have faster/better CPU models than others. If you are running a single-core job, you can request the better AMD EPYC nodes:
```
#SBATCH --constraint="epyc-7542|epyc-7513"
```

# Installing smartpca/eigensoft

eigensoft relies on openblas and gsl. On CARC, these are loaded by the module system. You can find where these are loaded using the `module avail` command. 

You'll see a line that looks like this:

```
---------- /spack/2206/apps/lmod/linux-centos7-x86_64/gcc/11.3.0 -------
```
If you go to that path, you'll see a lot of folders with .lua files. E.g. `/spack/2206/apps/lmod/linux-centos7-x86_64/gcc/11.3.0/openblas/0.3.20.lua`

which contains the following at the end:

```
prepend_path("LD_LIBRARY_PATH", "/spack/2206/apps/linux-centos7-x86_64_v3/gcc-11.3.0/openblas-0.3.20-n62j5my/lib", ":")
```
So now we know where `lib` is located. `include` is usually located in the same spot. We can do the same thing with the `gsl` library. Using both paths, we can modify the `make` command:
 
```
make CFLAGS="-I/spack/2206/apps/linux-centos7-x86_64_v3/gcc-11.3.0/openblas-0.3.20-n62j5my/include -I/spack/2206/apps/linux-centos7-x86_64_v3/gcc-11.3.0/gsl-2.7.1-6coja2h/include" LDFLAGS="-L/spack/2206/apps/linux-centos7-x86_64_v3/gcc-11.3.0/openblas-0.3.20-n62j5my/lib -L/spack/2206/apps/linux-centos7-x86_64_v3/gcc-11.3.0/gsl-2.7.1-6coja2h/lib -lm" 
```

Note that I had to include `-lm` in there too.


Putting it all together:

```
wget https://github.com/DReichLab/EIG/archive/refs/tags/v8.0.0.tar.gz
tar -xvzf v8.0.0.tar.gz
cd EIG-8.0.0/src/
module load gcc/11.3.0 openblas/0.3.20 gsl/2.7.1
make CFLAGS="-I/spack/2206/apps/linux-centos7-x86_64_v3/gcc-11.3.0/openblas-0.3.20-n62j5my/include -I/spack/2206/apps/linux-centos7-x86_64_v3/gcc-11.3.0/gsl-2.7.1-6coja2h/include" LDFLAGS="-L/spack/2206/apps/linux-centos7-x86_64_v3/gcc-11.3.0/openblas-0.3.20-n62j5my/lib -L/spack/2206/apps/linux-centos7-x86_64_v3/gcc-11.3.0/gsl-2.7.1-6coja2h/lib -lm" 
make install
```
the binary files are located in `bin`.