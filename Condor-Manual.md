This page contains the instructions for running Graphite with the Condor scheduler.

## Running Individual Simulations

### Start Simulation

First, set the machine pool to be used for Condor in `tools/condor_config.py`.

There are a total of 10 fosnode machines and 22 draco machines.
To use the fosnode machines, set `machine_pool` to `fos`. To use the draco machines, set `machine_pool` to `draco`.

Next, set the Makefile variable SCHEDULER to **condor** to use the Condor scheduler. For example,

<pre>
$ make radix_bench_test SCHEDULER=condor
</pre>

will run the benchmark **radix** using the Condor scheduler.

The default is the **basic** scheduler, so if the SCHEDULER Makefile variable is not explicitly specified on the command line, the spawning script will use the **basic** scheduler.

The spawning script waits until the simulation passes/fails. This includes the time it takes for Condor to schedule and run the simulation on one of the available machines. Once the simulation completes, the output is printed on the screen.

### Kill Simulation

If you want to kill the simulation before it ends, simply press Cntl+C on the keyboard. This will automatically remove the simulation job from the Condor queue.

### Output Files

In addition to the regular output files produced by the simulation (look at [[Simulation Outputs]]), a simulation run using the **condor** scheduler also produces the following 3 files:

* **condor_job.output**: The output produced by the Condor job
* **condor_job.submit**: The .submit script that was passed to the Condor scheduler
* **condor_job.sh**: The script to be executed for the Condor job

## Running batch simulations

### Start Simulations

1. Use `tools/run_tests.py` as a template for writing scripts to run automated simulations. The file is well-documented, so it should be easy to understand.
2. Select either **fos** or **draco** as the machine pool to use in the Condor configuration file (`tools/condor_config.py`).

### Killing Simulations

To kill simulations, just press Cntl+C on the keyboard. This automatically removes all the queued simulations from the Condor queue.

### Limitations

1. The Graphite directory should be on the NFS file system. Condor does not play well with AFS and no attempt has been made to copy over needed stuff into NFS space.
2. You can either use the **fos** or **draco** pool for running automated simulations but not both. We are working on a Graphite fix that will allow the usage of both simultaneously in one batch simulation. Right now, you can start one batch simulation with **fos** and another with **draco**.

## Condor Cheatlist

To check the status of the Condor queue

<pre>
$ condor_q -global -submitter ${USER}
</pre>

To check which machines the batch simulation is currently using

<pre>
$ condor_q -global -submitter ${USER} -long | grep RemoteHost
</pre>

To remove all Condor jobs submitted (normally the script handles all this automatically, so I suspect the usage of this command to be kept to a minimum)

<pre>
$ condor_rm ${USER}
</pre>
