## Getting Started

Cell types are managed by the [Vizier API](https://github.com/VizierDB/web-api-async) layer.  The only situation in which the UI layer needs to be modified is when adding new input node types.  Broadly, cells are defined through two components: 
* **Package**: A specification of the front-end interface for a set of related cells
* **Processor**: A specification of the back-end implementation of how the cell is implemented.
Vizier's default packages and processors are defined in [webapi-async/resources/packages](https://github.com/VizierDB/web-api-async/tree/master/resources/packages) and [webapi-async/resources/packages](https://github.com/VizierDB/web-api-async/tree/master/resources/processors). 

The `vizier` command-line utility loads package definitions from the colon-separated (`:`) path in the environment variable `VIZIERSERVER_PACKAGE_PATH`

The `vizier` command-line utility loads processor definitions from the path in the environment variable `VIZIERSERVER_PROCESSOR_PATH`


## Defining a Package

Packages are defined through JSON files with the suffix `.pckg.json`.  The file should parse as a JSON object with one field per package defined.  For example, the [Markdown](https://github.com/VizierDB/web-api-async/blob/master/resources/packages/common/markdown.pckg.json) package defines a single package (`markdown`) with a single cell type (`Markdown Code`). 

A `package` definition is a JSON object consisting of three fields: 
* `commands`: A JSON array of `command` objects (as defined below)
* `id`: A unique package identifier (a string)
* `category`: A grouping identifier (e.g., 'visualization' or 'code') that dictates how commands are displayed in the Vizier API.  Packages with identical categories will be displayed together.

A `command` definition is a JSON object consisting of four fields:
* `format`: Rules for defining a concise string representation of the specified cell that is displayed when the cell is collapsed.  These should be specified as an JSON array of `format` objects.
* `id`: A package-unique command identifier (a string)
* `name`: The human-readable name of the cell type
* `parameter`: Rules for taking cell configuration for the cell.  The resulting fields are displayed when the cell is expanded.  These should be specified as a JSON array of `parameter` objects.

#### `format` Objects
A format object specifies how to render a piece of data in the cell, and used primarily to display the "collapsed" representation of a cell.  There are three required fields:
* `lspace`: A boolean that indicates whether to render the cell with a space separating it from the field to its left.
* `rspace`: A boolean that indicates whether to render the cell with a space separating it from the field to its right.
* `type`: The type of the format.  See below for available types and their parameters.
    * `const`: A constant string
        * `value`: The value to display
    * `var`: A variable provided by the cell
        * `value`: The identifier of the variable to display here.  See the `parameter` objects.  Rendering rules are defined by the type of the corresponding parameter.

#### `parameter` Objects
A parameter object specifies a parameter for the cell, including type information and data entry details.  There are six required fields:
* `id`: 
* `name`:
* `index`:
* `hidden`:
* `required`: 
* `datatype`: 
