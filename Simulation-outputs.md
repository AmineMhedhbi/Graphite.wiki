h2. Simulation Outputs

The outputs of each simulation are placed in an automatically generated directory within the <code>results/</code> directory. _(Note that this is a change from previous releases of Graphite)_.

The outputs are placed in the <code>results/$(DATE)/</code> directory where <code>$(DATE)</code> is of the format <code>%Y-%m-%d_%H-%M-%S</code>. The symbolic link <code>results/latest/</code> also points to the results of the most recently started simulation. For example, running the benchmark <code>radix</code>,

<pre>
$ make radix_bench_test
$ ls results/2012-12-14_15-36-51
carbon_sim.cfg	command  sim.out  system-default.log
$ ls results/latest
carbon_sim.cfg	command  sim.out  system-default.log
</pre>

In addition, you can place the output of simulation in a specific directory within the results directory using the OUTPUT_DIR make variable. For example,

<pre>
$ make radix_bench_test OUTPUT_DIR=run1
$ ls results/run1
carbon_sim.cfg	command  sim.out  system-default.log
</pre>

Each output directory contains the following:
* *carbon_sim.cfg*: The configuration file used to run the simulation
* *command*: The command used for the simulation
* *sim.out*: The output of the simulation that contains various simulation statistics (such as cache miss rates, network latencies, completion time, etc.)
* **.log*: The log files of the simulation. By default, only system-default.log is created. But, if logging is enabled using either [log/enabled] or [log/enabled_modules], other log files of the form *.log are present too.