# How to update the model

Brief instructions for updating the models files:

1. Agree changes as a community according to current governance model.
1. Implement changes in the main [Google Sheet](https://docs.google.com/spreadsheets/d/16zs711d5wxKwta7MO5wnStsSjYRNNrnPP44bJIFvylw/edit?gid=1398029262#gid=1398029262).
1. Export the workbook as Excel to `all-to-all-mapping.xlsx`.
1. Export the main sheet as CSV to: `DC any to TeSS` as `all-to-all-mapping.csv`. 
1. Take a copy of the following columns to a new, temporary Google Sheets workbook: `TRX ...` (J to P), `RDA Description`, `TeSS Description`, `Example 1`, `Example 2` (AC to AF).
1. Export this as Excel to: `minimum-metadata-model.xlsx`.
1. Export this as CSV to: `minimum-metadta-model.csv`. 
1. Update the main `README.md` file. 
1. Merge any changes if not in main branch.
1. Update the `CITATION.cff` file with version number and date. 
1. Make a tagged release. This should automatically deposit in Zenodo. 


Reference: [Better Research Software](https://carpentries-incubator.github.io/better-research-software/08-open-collaboration.html) 
