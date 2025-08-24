# Customise

## Introduction

Some parts of the app can be customised without involving a developer.

## "Kaicycle App" menu items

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

#### Columns

| Variable        | Purpose                                                                                                               | Edit                         |
| --------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| NRColumnHeaders | Used by the Mobile App to retrieve columns data; used by both the Mobile and Spreadsheet Apps to isolate date columns | Text (must match run sheets) |

#### Other - appConfig

`appConfig` is located in `Main.js` and as such is only accessible to developers.

The table below lists the properties of `appConfig`. This is an extract from the full developer documentation in `MAN.md`.

<!--- @@inject: ../Extracted/appconfig_clean.md --->

| Name           | Type                 | Description                                                                                                                                                                                          |
| -------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appName        | <code>string</code>  | Name of the app (used by KrmPage).                                                                                                                                                                   |
| cloudProjectId | <code>string</code>  | Cloud Project ID (used by Spreadsheet App menu).                                                                                                                                                     |
| companyName    | <code>string</code>  | Company name (used by KrmPage).                                                                                                                                                                      |
| dateFormat     | <code>string</code>  | Display format of collection dates in the spreadsheet (used by KrmPage, KrmRun).                                                                                                                     |
| debug          | <code>boolean</code> | Toggle debugging messages (used by KrmCache, KrmPage, KrmSheet).                                                                                                                                     |
| definitions    | <code>object</code>  | Expansions for abbreviations used in the spreadsheet (used by KrmCollection, KrmPage).                                                                                                               |
| deploymentIds  | <code>object</code>  | Deployment IDs of this standalone project (head: DEV Mobile App, pub: STABLE Mobile App, test: Unit Tests app) (used by Spreadsheet App menu, KrmApp.env).                                           |
| developerEmail | <code>string</code>  | Email address of the person who manages this app (used by KrmPage).                                                                                                                                  |
| favicon        | <code>string</code>  | URL of image to show when bookmarking the page (used by KrmPage).                                                                                                                                    |
| links          | <code>object</code>  | URLs (used by Spreadsheet App menu and KrmPage).                                                                                                                                                     |
| logo           | <code>string</code>  | Url of image to display at the top of the page (used by KrmPage).                                                                                                                                    |
| mapLocale      | <code>string</code>  | City and country information passed to Google Maps along with the address (used by KrmRun, KrmUiCollection).                                                                                         |
| runExtrasLabel | <code>string</code>  | Label for the checkbox which appears below the run dropdowns in the Mobile App (used by KrmPage).                                                                                                    |
| runGroups      | <code>Array</code>   | Run objects, one per spreadsheet sheet; includes sheet name, run names, run extras names, number of rows between runs, text in last run row (used by Spreadsheet App menu, KrmPage, KrmSpreadsheet). |
| scriptIds      | <code>object</code>  | IDs of the various Apps Scripts projects (used by Spreadsheet App menu, KrmApp.env)                                                                                                                  |
| spreadsheetIds | <code>object</code>  | ID of each spreadsheet as taken from its URL (used by Spreadsheet App menu, KrmApp.env)                                                                                                              |
| title          | <code>string</code>  | Title of the app (used by KrmPage).                                                                                                                                                                  |

<!--- @@inject-end: ../Extracted/appconfig_clean.md --->

### Customise > App - Clear cache

This deletes all data from the cache.

The [Apps Script PropertiesService](https://developers.google.com/apps-script/reference/properties) is used to **cache** information which:

- is expensive (time-consuming) for the app to query the spreadsheet for
- needs to be accessible from different parts of the application.

Clear the cache after changing the spreadsheet or if the app and spreadsheet don't match up anymore due to the cached data being stale (out of date).

After clearing the cache, you will need to quit and reopen the app (or refresh the spreadsheet) so that the app can reinitialise with fresh data.

### Customise > Spreadsheet - Regenerate inputs (checkboxes and dropdowns)

This process takes several minutes. Checkboxes and Dropdowns will disappear and be replaced by their data values. After a delay, the checkboxes and dropdowns will reappear.

#### Checkboxes and Dropdowns

The app's (re)generation process takes the `NRVolumeFractions` and the `NRContainerCapacities` and generates the amounts shown in the dropdown.

For example, if a wheelie bin is 140L, then `25%` of this is 35L, `50%` is 70L, `75%` is 105L, `100%` is 140L, and `125%` is 175L.

A Mobile App user sees both fraction and litre values.

A Spreadsheet App user sees only the litre values. These can then be added up to show how much food waste was collected.

A side effect of changing the dropdown values is that many cells that have already been filled with a value could become 'invalid', as the amounts shown in the spreadsheet may no longer align with the values in the dropdown. You could manually rectify this by choosing the new most appropriate value from the dropdown, however this is optional as historical data isn't actually used by the Mobile App.

#### Test your changes

1. **Kaicycle Help > Mobile app > App - Open STABLE Mobile app**
1. Load the relevant run
1. Locate the relevant collection
1. Select a value from the dropdown or toggle a checkbox
1. **Kaicycle Help > Develop > Master Spreadsheet**
1. Review the cell used by this collection and date and verify that the selected value is shown there.
