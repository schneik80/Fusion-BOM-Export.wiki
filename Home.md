Welcome to the BOM-Export wiki!

Purpose:

Create a utility to extract BOM data from Fusion 360 designs.
Currently the BOM export allows a user to:  

* Add-in that can be loaded at run time and creates a command in the Model -> Create Panel
* Export a FLAT BOM
  * A Flat BOM collects all Leaf node components and aggregates counts across all sub assemblies.
  * It is a total part list and count for the entire assembly.
* Trim version information from x-ref components name
* Control if Sub-assemblies are included in the list. This does not affect if parts in the sub are display it only controls if the intermediet sub-assembly is listed.
* Export Name, Description, Part Number, Material and Count
* Export as CSV to a location of users choice
* Add a first row with user defined comment

Vision is to support export of multiple types of BOM Structure:
* Flat - All levels ( supported today )
* Flat - top level
* Nested - All levels
* Export only a selected set of components or assemblies
* Localized into multiple languages



