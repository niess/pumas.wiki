_A detailed description of energy loss process, as implemented in PUMAS, can
be found in section 3.1 of the
[reference paper](https://doi.org/10.1016/j.cpc.2018.04.001)
([arXiv:1705.05636](https://arxiv.org/abs/1705.05636))._

## Energy loss tables in PUMAS

In order to allow for different energy loss models, the &mu; (&tau;) average
energy loss computed by PUMAS is normalized to user supplied values, read from
materials specific tables. These tables must conform to the
[PDG](http://pdg.lbl.gov/2017/AtomicNuclearProperties/index.html) text format.
A large compilation of material data is readily available online from the PDG.
In addition, some common materials for muography applications are provided as
a [separate project](https://github.com/niess/pumas-tabulate). These tables
have been self-generated with PUMAS. For &mu;, there are slightly more accurate
than the PDG ones above 100 TeV energies, and almost identical below.

## Generating tables with `pumas-tabulate`

The `pumas-tabulate` executable is packaged with PUMAS. It allows to generate
energy loss tables using PUMAS internal models. See the
[[installation|Installation]] section for instructions on how to build it.
Below is a description of the arguments and options for `pumas-tabulate`. Note
that these instructions are also available directly from the command line
by executing `pumas-tabulate` without any arguments or with the `h` (`--help`)
option.

#### Material options
| Short | Long | Description |
|-|-|-|
|  -d | --density=DEN      | set the material density to DEN |
|  -I | --mee=MEE          | set the mean excitation energy to MEE |
|  -m | --material=NAME    | switch to the material with the provided NAME |
|     | --state=STATE      | set the material state to STATE |
|     | --sternheimer=STR  | set the sternheimer coefficients for the density <br> effect according to the values read from STR |

Material's properties must be specified as `-m [NAME] [OPTION]` where the
subsequent material [OPTION]s refer to the prepending material. Several
materials can be specified. Note that at least one material must be provided
in order to proceed.

Densities (DEN) must be given in g/cm<sup>3</sup>, kinetic energies (K) in GeV
and Mean Excitation Energies (MEE) in eV. The material `STATE` must be one of
`gaz`, `liquid` or `solid`. If not specified, materials with densities below
0.1 g/cm<sup>3</sup> are considered as `gaz` and above as `liquid`. The
Sternheimer coefficients must be given as a list of values as
`"[A] [K] [X_0] [X_1] [CBAR] [DELTA0]"`.

#### Global options
| Short | Long | Description |
|-|-|-|
|  -f | --force            | overwrite any existing output file(s) |
|  -h | --help             | show this help and exit |
|     | --kinetic-max=K    | set the maximum kinetic energy to K [1E-03] |
|     | --kinetic-min=K    | set the minimum kinetic energy to K [1E+06] |
|  -k | --kinetic-n=N      | switch to a log sampling of the kinetic energy <br> and set the number of kinetic energy values to N |
|  -o | --outdir           | set the output directory for the tabulation(s) |

The default behaviour is to use the PDG sampling for the kinetic energy
values. Use the `-k` option in order to switch to a log sampling. Note that
for the log sampling the minimum kinetic energy must be strictly positive.

#### Examples

* The following generates an energy loss table for muons in `Standard Rock`. The
  Sternheimer coefficients are explicitly provided. The output file is
  `materials/dedx/muon` and it is overwritten if it already exists.
  ```bash
  pumas-tabulate muon materials/mdf/standard.xml -m StandardRock -I 136.4 \
      -S "0.0830  3.4120  0.0492  3.0549  3.7738 0.00" -f -o materials/dedx/muon
  ```

* The following generates an energy loss table for muons in `Air`. The
  Sternheimer coefficients are computed following the
  [PDG recipe (Appendix A)](http://pdg.lbl.gov/2017/AtomicNuclearProperties/adndt.pdf).
  A logarithmic sampling is used, from 1 MeV to 1 EeV, with 20 points per
  decade. The output file is read from the MDF. An error is generated if it
  already exists.
  ```bash
  pumas-tabulate muon materials/mdf/standard.xml -m Air -d 1.205E-03 -I 85.7 \
      --state=gaz --kinetic-min=1E-03 --kinetic-max=1E+09 -k 241
  ```
