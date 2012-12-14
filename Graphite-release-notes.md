Graphite 2.1.9 Release Notes

Debian Squeeze
        Graphite only works with Debian Squeeze now
  
Pin
    Upgraded to Pin version 2.12.53271
        A memory leak was fixed in this Pin version
     Switched to using the internal Pin thread spawning interface from the os-threads interface
      
Performance improvements
    2.5-3x performance improvement over previous release
    Most improvements obtained by removing calls to getCurrentCore() within the memory subsystem
    Calls to this routine should be avoided except when switching from application to Pin space

Memory subsystem
    Added Private-L1 Shared-L2 memory subsystem
        The Shared-L2 is distributed among all the tiles on the processor
        The directory entry is placed along with the L2 cache tags
            Both full-map and limited directories (see carbon_sim.cfg) are supported
    Changed some of the interfaces for the cache models
        The changes are mainly in fetching/storing the cache tag
        Now the entire cache line tag is copied back & forth. Earlier, a pointer into the cache tags was returned
        This allows for maintaining more accurate access counters and energy models since this closely represents what happens in a real SRAM tag array


PARSEC Support

    Graphite is now integrated with PARSEC 3.0 with better support for compiling and running benchmarks
    blackscholes, swaptions, canneal, fluidanimate, streamcluster work in both full and lite Graphite modes

DSENT

    The DSENT network power modeling tool is now used (in place of Orion) for modeling the energy of both electrical and optical on-chip networks

Optical

    Network model (atac) that uses optical links for broadcasts/long-distance unicasts
    Both performance and power modeling for this network is done

Regression tests

    New infrastructure for running regression tests
    Look at the run.sh script tools/regress and tools/regress_long for more information


Graphite 2.0.9 Release Notes
Support for Debian 6 Squeeze. Lenny is still the default. Edit "common/Makefile.common" to select Squeeze.
    Pin 2.10 now required.
    Version support. Graphite prints out version header in sim.out.
    Better support for multiprocess simulations.
    Miscellaneous bug fixes.
