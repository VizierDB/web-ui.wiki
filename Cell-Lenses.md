# Lens

Lenses are small data manipulation widgets that automate common data transformations.

### Comment Lens
![Comment Lens](https://vizierdb.info/assets/screenshots/CommentLens.png)

The comment lens is used to annotate cells or rows with a short user-provided comment.

* **Dataset** [dataset]: The dataset to annotate
* **Comments** [list]:
    * **Column** [column, optional]: The column to annotate.  If unset, annotate the row.
    * **Comment** [string]: The text to annotate the cell(s) with.
    * **Row or Condition** [string]: 
        * If this is a number, it will be treated as a row identifier (this is what the spreadsheet generates)
        * If this field is empty, all rows in the column will be annotated
        * If this field starts with an `=`, it will be treated as a boolean-valued SparkSQL expression dictating which rows should be annotated (e.g., `=B=1` will annotate rows where the column `B` is `1`)

The easiest way to create a comment lens is to use the comment feature in the Spreadsheet view.  Select a cell and use the comments button to add a new comment.


