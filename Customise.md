# Customise

## Introduction

Some parts of the app can be customised without involving a developer.

## Kaicycle App menu items

### Customise > App - Edit variables

This opens the "Run Variables" sheet which contains editable values used by the app.

#### Branding

| Variable      | Purpose                                                       | Edit       |
| ------------- | ------------------------------------------------------------- | ---------- |
| NRBrandColors | Base colours used in the Mobile App (as `--js` CSS variables) | Fill color |

#### Checkboxes and Dropdowns

The app uses Data Validation rules to control which values can be input into the Spreadsheet or Mobile App. This is reflected in the UI as checkboxes and dropdowns.

`TRUE` and `FALSE` values are converted into checked and unchecked checkboxes.

Dropdowns are constructed from multiple values:

| Variable              | Purpose                                                                                                          | Edit                       |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- | -------------------------- |
| NRContainerTypes      | Containers that food waste comes in                                                                              | Text                       |
| NRContainerCapacities | Volume in litres of (adjacent) NRContainerTypes                                                                  | Text                       |
| NRVolumeFractions     | Fractions of how full a container may be - `1/4` (25%), `1/2` (50%), `3/4` (75%), `4/4` (100%), `5/4` (overfull) | Text, New rows             |
| NRNonVolumes          | Alternatives if the food waste collector couldn't access the container to determine how full it was              | Text, Fill color, New rows |
| NRDateFlags           | Additional information for food waste collectors                                                                 | Text, Fill color, New rows |

After changing any of these values, run **Customise > Spreadsheet - Regenerate inputs (checkboxes and dropdowns)** (see below).

Note: Please do not edit the dropdowns directly. The Mobile App will not function properly and you will lose your changes the next time **Spreadsheet - Regenerate inputs** is run.

<!-- TODO: Rename Run Variables to Customise Kaicycle App or Kaicycle App -->

<!-- TODO: In Kaicycle App Variables, Replace SS with SA (Spreadsheet App) and App with MA (Mobile App), or remove explanations as they are now in this wiki -->

#### Other - krmConfig

The app config object is located in `src/krmConfig.json.html` and as such is only accessible to developers.

The table below lists the properties of `krmConfig`. This is an extract from the full developer documentation in [MAN.md](https://github.com/dotherightthing/kaicycle-run-mobile-mk1/blob/main/MAN.md#krmConfig).

<!--- @@inject: ../Extracted/krmConfig.md --->

| Variable                         | Purpose                                                                                                      | Edit     |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------ | -------- |
| appName                          | Name of the app (used by `KrmPage.getMailtoLink`).                                                           | Dev only |
| cloudProjectId                   | Cloud Project ID (used to generate menu links to the Google Cloud project).                                  | Dev only |
| columnHeaders                    | Text which appears at the top of important spreadsheet columns.                                              | Dev only |
| companyName                      | Company name (used by KrmPage).                                                                              | Dev only |
| dateFormat                       | Display format of collection dates in the spreadsheet (used by KrmPage, KrmRun).                             | Dev only |
| debug                            | Toggle debugging messages (used by KrmCache, KrmPage, KrmSheet).                                             | Dev only |
| definitions                      | Expansions for abbreviations used in the spreadsheet (used by KrmCollection, KrmPage).                       | Dev only |
| definitions.b                    | Definition for 'b'                                                                                           | Dev only |
| definitions.r                    | Definition for 'r'                                                                                           | Dev only |
| deploymentIds                    | used by Spreadsheet App menu, krmEnv                                                                         | Dev only |
| deploymentIds.head               | deployment ID for DEV Mobile App                                                                             | Dev only |
| deploymentIds.pub                | deployment ID for STABLE Mobile App                                                                          | Dev only |
| deploymentIds.test               | deployment ID for Unit Tests app                                                                             | Dev only |
| developerEmail                   | Email address of the person who manages this app (used by KrmPage).                                          | Dev only |
| favicon                          | URL of image to show when bookmarking the page (used by KrmPage).                                            | Dev only |
| links                            | URLs (used by Spreadsheet App menu and KrmPage).                                                             | Dev only |
| links.documentation              | Link for documentation                                                                                       | Dev only |
| links.kaicycleCompostBucketGuide | Link for Kaicycle Compost Bucket Guide                                                                       | Dev only |
| links.shareSheetHelp             | Link for Google help page about sharing a sheet                                                              | Dev only |
| links.wiki                       | Link for wiki                                                                                                | Dev only |
| logo                             | URL of image to display at the top of the page (used by KrmPage).                                            | Dev only |
| mapLocale                        | City and country information passed to Google Maps along with the address (used by KrmRun, KrmUiCollection). | Dev only |
| runExtrasLabel                   | Label for the checkbox which appears below the run dropdowns in the Mobile App (used by KrmPage).            | Dev only |
| runGroups                        | Run groups, one per spreadsheet sheet (used by Spreadsheet App menu, KrmPage, KrmSpreadsheet).               | Dev only |
| scriptIds                        | IDs of the various Apps Scripts projects (used by Spreadsheet App menu, krmEnv)                              | Dev only |
| scriptIds.app                    | ID of the Apps Script project used by the app                                                                | Dev only |
| scriptIds.unitTests              | ID of the Apps Script project used by the unitTests                                                          | Dev only |
| scriptIds.masterSpreadsheet      | ID of the Apps Script project used by the masterSpreadsheet                                                  | Dev only |
| scriptIds.testSpreadsheet        | ID of the Apps Script project used by the testSpreadsheet                                                    | Dev only |
| spreadsheetIds                   | ID of each spreadsheet as taken from its URL (used by Spreadsheet App menu, krmEnv)                          | Dev only |
| spreadsheetIds.master            | ID of the master spreadsheet                                                                                 | Dev only |
| spreadsheetIds.test              | ID of the test spreadsheet                                                                                   | Dev only |
| title                            | Title of the app (used by KrmPage).                                                                          | Dev only |

<!--- @@inject-end: ../Extracted/krmConfig.md --->

### Customise > App - Clear cache

This deletes all data from the cache.

The Apps Script PropertiesService is used to **cache** information which:

- is expensive (time-consuming) for the app to query the spreadsheet for
- needs to be accessible from different parts of the application.

#### Cached values

The following values are cached. Clear the cache after changing these values or if the app and spreadsheet don't match up anymore due to the cached data being stale (out of date).

After clearing the cache, you will need to quit and reopen the app (or refresh the spreadsheet) so that the app can reinitialise with fresh data.

<!--- @@inject: _Cached.md --->

| Cache key              | Cached values                                                                                                                                                                                          | Source                |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------- |
| color-codes            | Fill and text colours from cells within the Named Ranges 'NRBrandColors', 'NRDateFlags' and 'NRNonVolumes'                                                                                             | 'Run Variables' sheet |
| column-index           | Index (number) of each relevant spreadsheet column (krmConfig.columnHeaders and visible date columns)                                                                                                  | Run sheets            |
| column-indices         | Column numbers, grouped by run sheet                                                                                                                                                                   | Run sheets            |
| dateheadersrange       | 'A1' location of spreadsheet cells which contain 'MMM YY' date headers, by run sheet                                                                                                                   | Run sheets            |
| named-range-values     | Values from cells within the Named Ranges 'NRBrandColors', 'NRContainerTypes', 'NRContainerCapacities', 'NRDateFlags', 'NRNonVolumes' and 'NRVolumeFractions'                                          | 'Run Variables' sheet |
| row-index              | Index (number) of each relevant row: column headers, start row of each run, end row of all runs                                                                                                        | Run sheets            |
| run-bounds             | Title, startRowIndex and rowCount, of each run                                                                                                                                                         | Run sheets            |
| run-group              | Each of the krmConfig.runGroups, stored with its sheet name                                                                                                                                            | krmConfig.json.html   |
| volumes-and-date-flags | Options for the volumes and date-flags dropdowns, merging values from cells within the Named Ranges 'NRDateFlags', 'NRContainerTypes', 'NRContainerCapacities', 'NRNonVolumes' and 'NRVolumeFractions' | 'Run Variables' sheet |

<!--- @@inject-end: _Cached.md --->

### Customise > Spreadsheet - Regenerate inputs (checkboxes and dropdowns)

This process takes several minutes. Checkboxes and Dropdowns will disappear and be replaced by their data values. After a delay, the checkboxes and dropdowns will reappear.

#### Checkboxes and Dropdowns

The app's (re)generation process takes the `NRVolumeFractions` and the `NRContainerCapacities` and generates the amounts shown in the dropdown.

For example, if a wheelie bin is 140L, then `25%` of this is 35L, `50%` is 70L, `75%` is 105L, `100%` is 140L, and `125%` is 175L.

A Mobile App user sees both fraction and litre values.

A Spreadsheet App user sees only the litre values. These can then be added up to show how much food waste was collected.

##### Invalid dropdowns

A side effect of changing the dropdown values is that many cells that have already been filled with a value may become 'invalid'. This is indicated by a red triangle in the top right corner of the cell. Cell data is invalid when the amounts shown in the spreadsheet no longer align with the values in the dropdown. You could manually rectify this by choosing the new most appropriate value from the dropdown, however this is optional as historical data isn't actually used by the Mobile App.

##### Other invalid cells

The _Regenerate inputs_ action adds Checkboxes and Dropdowns by way of Data Validation rules.

If a red triangle appears in the top right corner of a cell that contains neither a checkbox nor a dropdown, for example a text cell containing an address, this indicates that this cell has somehow been assigned an inappropriate Data Validation rule. The app only adds and removes Data Validation rules from cells appearing _below_ the various collection date headers (e.g. `Apr 1`), so if Data Validation somehow ends up on a cell in a different column, such as the Address column, then you will need to manually remove the Data Validation as follows:

1. **Data > Data Validation > Remove all**
1. **Kaicycle App > Customise > Spreadsheet - Regenerate inputs (checkboxes and dropdowns)**
1. Once this action has completed, look for any cells containing the text `TRUE` or `FALSE`
1. These represent checkboxes that have manually been added by the spreadsheet author - these will need to be manually converted back to checkboxes as follows
1. Click to select a single cell, then COMMAND/CONTROL + Click to select additional non-adjacent cells, or SHIFT + Click to select additional adjacent cells
1. **Data > Data Validation > Add rule > Criteria > Checkbox > Done**
1. Repeat the above steps for each of the run sheets.

#### Test your changes

1. **Kaicycle App > Launch > Mobile app - STABLE version**
1. Load the relevant run
1. Locate the relevant collection
1. Select a value from the dropdown or toggle a checkbox
1. **Kaicycle App > Manage data > Spreadsheet - Master**
1. Review the cell used by this collection and date and verify that the selected value is shown there.
