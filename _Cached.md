| Cache key              | Cached values | Source |
| ---------------------- | ------------- | ------ |
| color-codes            | Fill and text colours from cells within the Named Ranges 'NRBrandColors', 'NRDateFlags' and 'NRNonVolumes' | 'Run Variables' sheet |
| column-index           | Index (number) of each relevant spreadsheet column (krmConfig.columnHeaders and visible date columns) | Run sheets |
| column-indices         | Column numbers, grouped by run sheet | Run sheets |
| dateheadersrange       | 'A1' location of spreadsheet cells which contain 'MMM YY' date headers, by run sheet | Run sheets |
| named-range-values     | Values from cells within the Named Ranges 'NRBrandColors', 'NRContainerTypes', 'NRContainerCapacities', 'NRDateFlags', 'NRNonVolumes' and 'NRVolumeFractions' | 'Run Variables' sheet |
| row-index              | Index (number) of each relevant row: column headers, start row of each run, end row of all runs | Run sheets |
| run-bounds             | Title, startRowIndex and rowCount, of each run | Run sheets |
| run-group              | Each of the krmConfig.runGroups, stored with its sheet name | krmConfig.json.html |
| volumes-and-date-flags | Options for the volumes and date-flags dropdowns, merging values from cells within the Named Ranges 'NRDateFlags', 'NRContainerTypes', 'NRContainerCapacities', 'NRNonVolumes' and 'NRVolumeFractions' | 'Run Variables' sheet |
