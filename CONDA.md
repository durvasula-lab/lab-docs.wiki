# Conda on CARC

### Instructions for how to download Conda
See [the USC CARC website](https://www.carc.usc.edu/user-guides/hpc-systems/software/conda)

### Calling a Conda environment in a Slurm script

```
#set environmental variables if you like (this makes generalizability easier):
JOB="job_name"
ENV="conda_env_name"

#load conda
module purge
module load conda

# start running
source ~/.bashrc #do not run 'conda init' if you get that error, use this to call the source
conda activate $ENV #make sure you built this environment within an interactive session or else it will glitch

# Check if Conda environment was activated successfully (this will print to your .err file)
if [ $? -eq 0 ]; then
    echo "Conda environment '$ENV' activated successfully." >> $JOB.err
else
    echo "Error: Failed to activate Conda environment '$ENV'." >> $JOB.err
    exit 1
fi

#proceed with your code
```

Sometimes, despite your best efforts, your Conda environment will fail to activate correctly. You may be able to recover the utility of your Conda environment by running your script/code/commands without actually needing to open the environment within your Slurm script:
```
conda run -n $ENV python "$YOUR_SCRIPT" \
--arguments <for your script>
```
