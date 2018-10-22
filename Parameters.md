The algorithm parameters can be set by creating an abOptions object. For example with the instruction

`myoptions = abOptions(parameter1=value1, parameter2=value2, ...)`

Note that for this command to work, class abOptions needs to be imported with the instruction

`from alphaBetaLab.abOptionManager import abOptions`

In a parameter is not present in the abOptions object, the default value is used instead.

### List of parameters
* **computationDirs**: to reduce the amount of computation, only a subset of directions (8 by default) are considered. The user can pass customized directions.
* **llcrnr**, **urcrnr**: low-left and up-right corners of the sub-domain where α and β should be computed. By default the whole domain is considered.
* **minSizeKm**: for cells below this length no subscale transparency will be computed. Can be useful with unstructured meshes with a lot of very small cells.
* **verbose**: if active a more detailed output is print on the screen during the execution. True by default.