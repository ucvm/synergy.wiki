## Submitting jobs

### Submitting a simple batch job
Jobs are submitted to the scheduler as shell scripts using the `bsub` command.
```
bsub < myjob.sh
```
*Notice the `<` redirect.  `bsub` takes commands from stdin, which is why this syntax is required*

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
* `-n 12`: number of cores (note that this is total number of cores required across all nodes, should never be more than 56 on this system)
* `-R "span[hosts=1]"`: run job on a single node (most jobs will not be able to run on multiple nodes unless you are using MPI, which you're probably not, so be sure to always include this)
* `-W 01:00`: walltime in HH:MM (effects scheduling, pay attention to this!)
* `-o test_%J.out`: file for `stdout`, `%J` is the job id
* `-e test_%J.err`: file for `stderr`

Everything else is just like a normal bash script.  If you're coming from pbs you'll notice this is very similar.  Your environment should be preserved (i.e. `$PATH`) and all your commands will be run relative to the submit directory.


### Submitting an array job
Jobs arrays are multiple jobs that are run in a single script. The script runs use the same command but with different inputs. The following is an example script: 
```
#! /usr/bin/env bash

#BSUB -J "test_synergy[1-10]"
#BSUB -n 12
#BSUB -R "span[hosts=1]"
#BSUB -W 00:10
#BSUB -o test_%J-%I.out
#BSUB -e test_%J-%I.err

sleep 10
echo $LSB_JOBINDEX >>job_indices.txt
echo "finished with exit code $? at: `date`"
```
This script will run 10 times and add a number each time (numbers 1-10) to the file job_indices.txt.
You can use job arrays to run multiple input files through the same script by numbering your files. 
Indicate the array indices in square brackets:
* "[1-10]" Runs numbers 1 to 10
* "[1,2,4-10]" Runs numbers 1, 2, and 4 to 10

The `%I` will be replaced with the array id in the output and error files.

### Variables

When your job is created, it makes some variables that you can use in your scripts.

* `$LSB_DJOB_NUMPROC` This is the number of cores that you are running the script with. This is set by `-n`
* `$LSB_JOBNAME` Name of the job
* `$LSB_JOBID` Job Id

Find more [here](https://www.ibm.com/support/knowledgecenter/en/SSWRJV_10.1.0/lsf_config_ref/lsf_envars_job_exec.html)

**Example Usage:**
Run diamond with the numbers of cores specified by `-n`
```
diamond -p $LSB_DJOB_NUMPROC
```

### Submitting jobs with snakemake
If you have complicated pipelines (or simple ones too) [snakemake](https://snakemake.readthedocs.io/en/stable/) is a very good option to help you organize and run them.  It can automatically submit your jobs to the cluster for you and can make handling multiple samples very easy.

## Monitoring jobs

`bjobs` will show you your current pending and running jobs.  

#### Some useful bjobs options

* Include recently finished jobs: `bjobs -a` 
* Full output: `bjobs -l`
* Show all users: `bjobs -u all`

## Job History

The `bhist` command can be used to get a list your previous jobs.  The most useful column in the default display is __RUN__ which shows the total run time in seconds.  Use `bhist -l` to show long format, which has loads more info and is most useful when you provide the jobid of the job you'd like to look a: `bhist -l 9999`.


## Full Documentation
https://www.ibm.com/support/knowledgecenter/en/SSWRJV_10.1.0
