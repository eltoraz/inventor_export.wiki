Code standards: please indent with spaces (4 spaces per tab) for consistency. Note that the Inventor VB editor automatically inserts tab characters, so it's preferable to use a customizable external text editor like Notepad++ or vim.

Follow these steps to add a new species to Species Setup and its associated forms:

1. In `shared/parameters.vb`:
  - `species_list` array on line 30: add the species name, enclosed in double quotes, with no spaces. The only special character allowed is `-`.
  - If the species has custom color spec options aside from `USEL` or `WM`, add them to the `quoting_color_specs` Dictionary on line 76, following the format of the other items.
2. Run the Species Setup, but close out of the dialog box. This forces Inventor to generate the new parameters so we can add them to the forms in the next steps.
3. Using Inventor's form editor, open `species_20select`:
  - Open the Parameters tab and drag the `Flag`[Species] parameter for the species you just added onto the list.
  - In the element properties at the bottom, set its label from `Flag`[Species] to just the species name, and set its control type to Check Box.
4. Open `species_30partnum` with Inventor's form editor:
  - Add 2 Row controls from the flow tools, making sure not to nest them under an existing Row (or each other).
  - Drag the `Part`[Species] and `ExportedPart`[Species] parameters into the first row. Set the enabling parameter for `Part`[Species] to `Flag`[Species], and its name to `Part (`[Species]`)`. Set the enabling parameter for `ExportedPart`[Species] to `FalseParam`, read only to true, its control type to Check Box, and its label to `Already exported:`.
  - Drag the `Mat`[Species] and `ExportedMat`[Species] parameters into the second row. Set the enabling parameter for `Mat`[Species] to `FlagMat`[Species] and its name to `Material (`[Species]`)`. Set the enabling parameter for `ExportedMat`[Species] to `FalseParam`, read only to true, its control type to Check Box, and its label to `Already exported:`.
5. Commit changes to git and submit a pull request on Github