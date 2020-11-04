_A detailed description of energy loss process, as implemented in PUMAS, can
be found in section 3.1 of the
[reference paper](https://doi.org/10.1016/j.cpc.2018.04.001)
([arXiv:1705.05636](https://arxiv.org/abs/1705.05636))._

## Energy loss tables in PUMAS

In order to allow for different energy loss models, the &mu; (&tau;) average
energy loss computed by PUMAS is normalized to user supplied values, read from
materials specific tables. These tables must conform to the
[PDG](http://pdg.lbl.gov/2020/AtomicNuclearProperties/index.html) text format.
A large compilation of material data is readily available online from the PDG.
In addition, some common materials for muography applications are provided as
a [separate project](https://github.com/niess/pumas-tabulate). These tables
have been self-generated with PUMAS. For &mu;, there are slightly more accurate
than the PDG ones above 100 TeV energies, and almost identical below.

## Generating tables with `PUMAS`

Energy loss tabulation can be generated with PUMAS using its internal Physics
models. This is done by creating a specific `pumas_physics` object with the
`pumas_physics_create_tabulation`. Then the `pumas_physics_tabulate` function
allows to generate the tabulations.
