This page contains the instructions for running Graphite with the Condor scheduler.

### Running individual simulations

For running individual simulations, set the Makefile variable SCHEDULER to either _condor_ or _basic_ to use the _condor_ scheduler or the _basic_ Graphite scheduler. For example,
`$ make radix_bench_test SCHEDULER=condor`
will run the benchmark `radix` using the _condor_ scheduler.
The script waits for Condor to schedule the simulation till it passes. Once the simulation completes, 

### Running batch simulations

(1) Use tools/run_tests.py as a template for running automated simulations. The file is well-documented, so it should be easy to understand.
(2) You can select fos or draco in the tools/condor_config.py file.

Limitations
(1) You need to be on NFS. Condor does not play well with AFS and no attempt has been made to copy over needed stuff into NFS space.
(2) You can either use fos machines or draco machines but not both for a particular run.