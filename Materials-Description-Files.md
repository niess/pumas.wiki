_In PUMAS, material properties  are encoded in XML within a **M**aterials
**D**escription **F**ile (**MDF**). A compilation of materials data
can be found in a separate repository: [pumas-materials](https://github.com/niess/pumas-materials)._

## [`<pumas>`](https://github.com/niess/pumas-materials/blob/master/mdf/examples/domite.xml#L4)

The `<pumas>` tag is the root tag of the MDF. Any tag occurring outsides is
ignored by PUMAS.

## [`<element>`](https://github.com/niess/pumas-materials/blob/master/mdf/examples/domite.xml#L6)

The `<element>` tag specifies a new atomic element. It has the following
attributes:

| Attribute | Description | Type | Unit |
|:---------:|:-----------:|:----:|:----:|
| **name** |                          | String |       |
| **Z**    | _Atomic number_          | Float  |       |
| **A**    | _Atomic mass_            | Float  | g/mol |
| **I**    | _Mean excitation energy_ | Float  | eV    |

_**Note** that the Mean Excitation Energy (MEE) must be provided at the atom
level. It is used by PUMAS for simulating Discrete Energy Losses (DEL) for the
ionisation process._

## [`<material>`](https://github.com/niess/pumas-materials/blob/master/mdf/examples/domite.xml#L13)

The `<material>` tag allows to build a new material as a collection of atomic
`<element>`'s. It has the following attributes:

| Attribute | Description | Type | Unit |
|:---------:|:-----------:|:----:|:----:|
| **name**    |                    | String |                  |
| **file**    | _Energy loss file_ | String |                  |
| **density** | _Default density_  | String | g/cm<sup>3</sup> |

The energy loss file **must** conform to the [PDG](https://pdg.lbl.gov/2020/AtomicNuclearProperties/index.html) text format.
The search path is relative to the energy loss path provided to the
[`pumas_physics_create`][API_1] function.

## [`<material><component>`](https://github.com/niess/pumas-materials/blob/master/mdf/examples/domite.xml#L14)
Constituent atomic elements are defined as children of a `<material>` tag using
`<component>` tags, one tag per atomic element. A material component tag has
the following attributes:

| Attribute | Description | Type |
|:---------:|:-----------:|:----:|
| **name**     | _`<element>` name_ | String |
| **fraction** | _Mass fraction_    | Float  |

[API_1]: http://niess.github.io/pumas-docs/index.html##HEAD/group/physics/pumas_physics_create

## [`<composite>`](https://github.com/niess/pumas-materials/blob/master/mdf/examples/domite.xml#L37)

In PUMAS, a `<composite>` is a weighted average of several `<material>`'s,
e.g. a rock containing various minerals at the microscopic scale. A
`<composite>` has the following attribute:

| Attribute |  Type  |
|:---------:|:------:|
| **name**  | String |

## [`<composite><component>`](https://github.com/niess/pumas-materials/blob/master/mdf/examples/domite.xml#L38)
Constituent materials are defined as children of a `<composite>` tag using
`<component>` tags, one tag per material. A composite component tag has
the following attributes:

| Attribute | Description | Type |
|:---------:|:-----------:|:----:|
| **name**     | _`<material>` name_ | String |
| **fraction** | _Mass fraction_     | Float  |

Note that the `<component>` mass fraction can be changed at runtime
using the [`pumas_composite_update`][API_2] function. For example, setting a
mass fraction to 0 or less disables the corresponding material from the
composite. However, on the contrary it is **not** possible to add a component
material to a composite at runtime if not already defined in the MDF.

[API_2]: http://niess.github.io/pumas-docs/index.html##HEAD/group/physics/pumas_physics_composite_update
