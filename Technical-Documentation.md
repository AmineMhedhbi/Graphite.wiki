#ORNoC Technical Document

This document goes over 3 different pieces of work done to get an empirical analysis of ORNoC. Building a library, a tool that generates a topology given a set of parameters and finally adding the model to Graphite itself and configuring it.   

###Topology Constructor
Topology Constructor is a Python script which given a number of clusters (should be a power of 2) would give a matrix that represents a full connectivity state between the clusters.   
It keeps track of the layer as well as the wavelength assigned to each.   
The connections are created per the description in III. System And ORNoC Architecture, A. Global view in ORNoC: Architecture & Design Methodology.

The script doesn’t handle args passed and expects the user to pass a power of 2.
The wavelength matrices and the number of wavelengths needed for full connectivity has been already generated for 2, 4, 8, 16, 32 and 64 cluster networks. The data is stored in the ornoc_topology.cfg file at the root of the project under /Graphite and is the basis for the theoretical comparison with other network models in terms of components (wavelengths, waveguides, resonators etc.)   

A first draft of the algorithm used in pseudo code was written and would need improvement.  
###Topology Library
The topology library is made up of different modules, a config file reader, string to int type conversion, a cluster_node struct, the network topology graph and a network builder.   

What it does is given the ornoc_topology.cfg file and based on the number of clusters set in carbon_sim.cfg and based on the number of layers, it builds a graph (nxn matrix) with the information of how a cluster sends information to another cluster. It a given node in the graph such as [1][2] for example holds the information of cluster 1’s layer, the wavelength and waveguide it uses to send to cluster to as well as the direction.   
This general description can be printed out and used also for the theoretical comparison with other network models on the topology level. This library is not developed enough to actually have precise power calculations based on 3D topologies as that also requires changes to Graphite and power modeling for the TVS component etc.   
The library also has a small test module which can be triggered by running the shell scripts.

###Ornoc model added to Graphite
###Misc
• The project in Github now includes pin-2.13-62141-gcc.4.4.7-linux binaries/files as it is not supported anymore by Intel and won’t be found on their website so that’s our way of keeping it around.  
• README updates and reflects what the project is about as of now.  
• Removal of the unnecessary files and directories.  