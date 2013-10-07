##  Power Modeling

Graphite uses McPAT/CACTI for cache power modeling and DSENT for network power modeling.
DSENT is integrated and shipped with Graphite. McPAT should be downloaded from the HP research website. We currently only support McPAT 0.8 (http://www.hpl.hp.com/research/mcpat/mcpat0.8_r274.tar.gz). After downloading and untarring McPAT, follow the instructions below to use power modeling. Here, <code>${GRAPHITE_HOME}</code> and <code>${MCPAT_HOME}</code> point to the locations where Graphite and McPAT are installed.

<pre>
$ cd ${GRAPHITE_HOME}
$ cp -r common/mcpat/apply_patches.sh common/mcpat/patches ${MCPAT_HOME}
$ cd ${MCPAT_HOME}
$ ./apply_patches.sh
The application of patches should succeed without any warnings or errors.
$ make
$ cd ${GRAPHITE_HOME}
</pre>

Open carbon_sim.cfg and set <code>[general/enable_power_modeling]</code> to true and set <code>[general/McPAT_home]</code> to the location where McPAT is installed.