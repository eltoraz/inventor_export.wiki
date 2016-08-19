Note: specific DMT errors are logged in `<export_file>.csv.Errors.txt`.

### Bill of materials

The primary key for the BOM table is compound, but the only variable elements here are `PartNum` and `RevisionNum`. So while the "Record not available" message looks ambiguous, in testing it will only appear when the primary key either isn't complete (missing revision number, say), or the record isn't already in the inventory table. The error itself doesn't narrow it down, so we'll have to do process of elimination to find the root cause of the error. First off, the easiest check: there should be 3 fields before the actual error message starting with "Table..." - the part number, the revision number, and the material part number. The first two are tied to this error - if either is missing, we can display a message to have the user run through the corresponding module, Species Setup to create the part number, and maybe just editing the iProperty to quickly add the revision (though this wouldn't be subject to validation...).

If the primary key fields are good, next up is the material part number - this has a unique error, though we can only narrow down the cause now that we've isolated part number/revision number as throwing an entirely different error. After all, the parts and materials all reside in the same underlying table! The user just needs to run the Inventory Export on the material before attempting the BOM export again.

The DMT will log another unique error if the BOM already exists in the database - as per project requirements, the DMT is run with `-Add` and not `-Update`. This one is safe to ignore though - just notify the user that the BOM is already present in Epicor ERP and any changes must be made there.

These errors should be the same at the part and assembly and part levels - the way the fields are handled is the same. However! The CSVs generated for assemblies may contain multiple parts. Sometimes they may have the same error, like when the assembly itself hasn't been entered into inventory (or it has no revision number). Each line does need to be parsed individually though: one child part may process fine, but the second might reference a part that isn't in inventory!

Data:
- Part not entered in inventory
  - `2016-08-19T14:50:07	 WP-AW-606 78 MT-DX-561  Table: PartRev Msg: Record not available.`
- Material not entered in inventory
  - `2016-08-19T14:43:15	 WP-AW-606 78 MT-DX-561  Table: ECOMtl Msg: Invalid Component Part Number... Not found in Part Master.`
- Part and material not entered in inventory (part appears to take precedence)
  - `2016-08-19T14:39:41	 WP-AW-606 78 MT-DX-561  Table: PartRev Msg: Record not available.`
- Revision number not specified
  - `2016-08-19T14:52:26	 WP-AW-606  MT-DX-561  Table: PartRev Msg: Record not available.`
- Part and material not entered in inventory, revision number not specified
  - `2016-08-19T14:40:44	 WP-AW-606  MT-DX-561  Table: PartRev Msg: Record not available.`
- Record already present
  - `2016-08-19T14:35:44	 WP-SK-484 78 ML-KR-724  Column 'Company, GroupID, PartNum, RevisionNum, AltMethod, MtlSeq' is constrained to be unique.  Value 'BBN, DMT, WP-SK-484, 78, , 10' is already present.`