## Submitting jobs

### Submitting a simple batch job
Jobs are submitted to the scheduler as shell scripts using the `bsub` command.
```
bsub < myjob.sh
```
Resources are requested using the bsub parameters or using 'directives' which live at the top of your script.  See the simple example below.
```
#! /usr/bin/env bash

#BSUB -J test_synergy
#BSUB -n 12
#BSUB -R "span[hosts=1]"
#BSUB -W 00:10
#BSUB -o test_%J.out
#BSUB -e test_%J.err

sleep 10
echo "finished with exit code $? at: `date`"
```
Let's walk through this example.  All bsub directives start with `#BSUB` so bsub knows what they are.  Each of these directives can alternatively be provided at the command line but for the sake of reproduceability it is recommended that you put these inside you script.  
* `-J test_synergy`: name of the job (optional, pick something sensible)
* `-n 12`: number of cores (note that this is total number of cores required across all nodes, should never be more than 28 on this system)
* `-R "span[hosts=1]"`: run job on a single node (most jobs will not be able to run on multiple nodes unless you are using MPI, which you're probably not, so be sure to always include this)
* `-W 01:00`: walltime in HH:MM (effects scheduling, pay attention to this!)
* `-o test_%J.out`: file for `stdout`, `%J` is the job id
* `-e test_%J.err`: file for `stderr`

Everything else is just like a normal bash script.  If you're coming from pbs you'll notice this is very similar.


### Submitting an array job

### Example scripts

### Submitting jobs with snakemake

## Monitoring jobs

### bjobs