# Architectural Models

## Network Models

**Base Class**

* `common/network/network_model.h`

**Public Functions**

* `routePacket()`
* `processReceivedPacket()`

### How to add a new network model

1. Create 
2. In `common/network/network_model.cc`
    1. Add the new network model to different functions

### How to add a new network

Perform the following changes to `common/network/packet_type.h` if you want to add an additional network beyond the 5 networks already present in Graphite.

1. Add the additional network to the EStaticNetwork enum.
2. Add an additional packet type to the PacketType enum.
3. Update g_type_to_static_network_map[] array to send the new packet type on the newly added network.

(For reference, look at how STATIC_NETWORK_USER_1 and STATIC_NETWORK_USER_2 are implemented).

## Memory Hierarchy/Cache Coherence Protocols
### How to add a memory hierarchy

## Cache Models
### How to add a cache model

## Core Models
### How to add a core model

## Power Models
### How to add other power models

## Contention Models
### How to add other contention models

## Heterogeneity

## DVFS