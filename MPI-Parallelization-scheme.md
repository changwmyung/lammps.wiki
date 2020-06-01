## Communicators and its variables

fix_pimd code consists of several MPI communicators, including. The path integral molecular dynamics (PIMD) is inherently parallel where each bead can be parallelized. In addition, the total number of atoms of the system can be partitioned by domain as the sum of `atoms->nlocal`.\

In general, MPI communication consists of Communicator. Each core has a rank, `MPI_Comm_rank`, which is a unique number within the communicator of the size `MPI_Comm_size`.

### Communicators
`universe`: Communicator for all cores involved.\
`world`: Communicator between `nlocal` atoms within a bead.\
`beads_comm`: Communicator between beads.

### Variables
`universe->iworld`: the bead number(from 0 to np-1).


## How to use it? 