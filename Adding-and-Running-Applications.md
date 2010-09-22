
h2. Running applications:

Running each application is done through make. Look at the file ''tests/apps/Makefile'' for a list of targets, however one simple example would be the ping_pong test which sends messages between two cores. Run this test by typing the following command:

|{background:#ddd}. $  make ping_pong_app_test|

To run a distributed version of this app, type the following command.

|{background:#ddd}. $  make ping_pong_app_test_dist|

The other applications have a similar organization.

h2. Adding a new application to the build system: 

To add a new application to be integrated into the build system, start by making a new directory in the "test/apps" directory with the target applications name:

|{background:#ddd}. $  mkdir tests/apps/my_app|

Next add / edit the sources for your application to that directory. In this case we will use a hello_world type app for simplicity.

|{background:#ddd}. :: File: tests/apps/my_app/my_app.c ::|
<pre><code>    #include <stdio.h>
    int main(int argc, char **argv){
        printf("hi from my app.\n");
    }
</code></pre>

Now add a makefile in the directory specifying the sources, target and number of cores:

|{background:#ddd}. :: File: tests/apps/my_app/Makefile ::|
<pre><code>TARGET = my_app
SOURCES = my_app.c
CORES ?= 1
include ../../Makefile.tests
</code></pre>

Now you can build your application like other integration applications:

|{background:#ddd}. $  make && make my_app_app_test|

This should be the expected output:

<pre><code>[[Graphite]] --> [ Core IDs' with memory controllers = (0 1 2 ) ]
hi from my app.
[spawn.py] Exited with return code: 0</code></pre>

The result of each of the models will be placed in the following file:

|{background:#ddd}. output_files/sim.out|

h2. Linking and running an application outside of the build system:

h3. Linking an application to be run with the simulator:

Due to the fact that the simulator needs to call several function from the application's binary we need to link the application with a Graphite library and tell the linker to include some symbols that aren't directly referenced in the application. To do this use the following linker flags:

<code>
-u CarbonStartSim -u CarbonStopSim -L${GRAPHITE_HOME}/lib -los-services -L${GRAPHITE_HOME}/os-services-25032-gcc.4.0.0-linux-ia32_intel64/intel64 -pthread -lcarbon_sim -los-services -lboost_filesystem-mt -lboost_system-mt -pthread -lstdc++ -lm
</code>

h3. Running an application outside of the build system:

To run an application outside of the build system you need to first setup the CARBON_PROCESS_INDEX to 0 for a single simulation. This environment variable is set to different values for each process by our spawning script when running distributed simulations.

|{background:#ddd}. $ export CARBON_PROCESS_INDEX=0|

Next you need to run the application under pin using graphite as the pin tool as follows.

|{background:#ddd}. <code>$ ${PIN_HOME}/intel64/bin/pinbin -mt -t ${GRAPHITE_HOME}/lib/pin_sim -c ${GRAPHITE_HOME}/carbon_sim.cfg -- [PATH/TO/YOUR/APPLICATION]</code>|

This tells the simulator to use the configuration file found at ${GRAPHITE_HOME}/carbon_sim.cfg and to run the application located at [PATH/TO/YOUR/APPLICATOIN]. 

h2. Running an application from the PARSEC benchmark suite:

Use the configuration file located here to build the applications: "graphite.bldconf":http://github.com/downloads/mit-carbon/Graphite/graphite.bldconf

Place that file in your parsec home directory.

|{background:#ddd}. wget This page explains how obtain and build graphite along with running an application.
