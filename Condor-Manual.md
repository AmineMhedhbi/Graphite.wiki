This page contains the instructions for running Graphite with the Condor scheduler.

## Running Individual Simulations

### Commands to Use

For running individual simulations, set the Makefile variable SCHEDULER to either **condor** or **basic** to use the **condor** scheduler or the **basic** Graphite scheduler. For example,

> $ make radix_bench_test SCHEDULER=condor

will run the benchmark **radix** using the **condor** scheduler.

The default is the **basic** scheduler, so not specifying anything for the SCHEDULER Makefile variable on the command line will use the _basic_ scheduler

The script waits for Condor to schedule the simulation till it passes. Once the simulation completes, 

### Output Files

In addition to the regular output files produced by the regular simulation ([[Simulation Outputs]]), a simulation run using the _condor_ scheduler also produces the following 3 files

* **condor_job.output**: The output produced by the Condor job
* **condor_job.submit**: The .submit script that was passed to the Condor scheduler
* **condor_job.sh**: The script to be executed for the Condor job

## Running batch simulations

### Starting Simulations

1. Use `tools/run_tests.py` as a template for writing scripts to run automated simulations. The file is well-documented, so it should be easy to understand.
2. Select either **fos** or **draco** as the machine pool to use in the Condor configuration file (`tools/condor_config.py`).There are a total of 10 fosnode machines and 22 draco machines.

### Killing Simulations

### Limitations

1. The Graphite directory should be on the NFS file system. Condor does not play well with AFS and no attempt has been made to copy over needed stuff into NFS space.
2. You can either use the **fos** or **draco** pool for running automated simulations but not both. We are working on a Graphite fix that will allow the usage of both simultaneously in one batch simulation. Right now, you can start one batch simulation with **fos** and another with **draco**.

## Condor Cheatlist

> condor_q -global -submitter _username_