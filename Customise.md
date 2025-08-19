# Customise

## Introduction

Some parts of the app can be customised without involving a developer.

## "Kaicycle App" menu items

### Customise > Edit variables

This opens the "Run Variables" sheet which contains editable values used by the app.

#### Branding

|Variable                 |Desc                                                                                                                 |Edit                        |
|-------------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------|
|NRBrandColors            |Base colours used in the Mobile App (as `--js` CSS variables)                                                        |Fill color                  |

#### Checkboxes and Dropdowns

The app uses Data Validation rules to control which values can be input into the Spreadsheet or Mobile App. This is reflected in the UI as checkboxes and dropdowns.

`TRUE` and `FALSE` values are converted into checked and unchecked checkboxes.

Dropdowns are constructed from multiple values:

|Variable                 |Desc                                                                                                                 |Edit                        |
|-------------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------|
|NRContainerTypes         |Containers that food waste comes in                                                                                  |Text                        |
|NRContainerCapacities    |Volume in litres of (adjacent) NRContainerTypes                                                                      |Text                        |
|NRVolumeFractions        |Fractions of how full a container may be - `1/4` (25%), `1/2` (50%), `3/4` (75%), `4/4` (100%), `5/4` (overfull)     |Text, New rows              |
|NRNonVolumes             |Alternatives if the food waste collector couldn't access the container to determine how full it was                  |Text, Fill color, New rows  |
|NRDateFlags              |Additional information for food waste collectors                                                                     |Text, Fill color, New rows  |

After changing any of these values, run **Customise > Regenerate spreadsheet inputs (checkboxes and dropdowns)** (see below).

Note: Please do not edit the dropdowns directly. The Mobile App will not function properly and you will lose your changes the next time **Regenerate spreadsheet inputs** is run.

<!-- TODO: Rename Run Variables to Customise Kaicycle App or Kaicycle App -->
<!-- TODO: In Kaicycle App Variables, Replace SS with SA (Spreadsheet App) and App with MA (Mobile App), or remove explanations as they are now in this wiki -->

#### Columns

|Variable                 |Desc                                                                                                                 |Edit                        |
|-------------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------|
|NRColumnHeaders          |Used by the Mobile App to retrieve columns data; used by both the Mobile and Spreadsheet Apps to isolate date columns|Text (must match run sheets)|

#### Testing

|Variable                 |Desc                                                                                                                 |Edit                        |
|-------------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------|
|NRTestSpreadsheetId      |Links DEV Mobile App to Kaicycle Run Mobile Mk1 Testsheet                                                            |Text (TODO source)          |
|NRTestSpreadsheetScriptId|Links DEV Mobile app to Kaicycle Run Mobile Mk1 Testsheet                                                            |Text (TODO source)          |

#### Other

The following variables are hardcoded in the app (main.js) and require a developer to change them:

|Variable                 |Desc                                                                                                                 |Edit                        |
|-------------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------|
|companyName              |TODO                                                                                                                 |-                           |
|cloudProjectId           |TODO                                                                                                                 |-                           |
|dateFormat               |TODO                                                                                                                 |-                           |
|debug                    |TODO                                                                                                                 |-                           |
|definitions              |TODO                                                                                                                 |-                           |
|deploymentIds            |TODO                                                                                                                 |-                           |
|developerEmail           |TODO                                                                                                                 |-                           |
|experimental             |TODO                                                                                                                 |-                           |
|favicon                  |TODO                                                                                                                 |-                           |
|feedbackEmail            |TODO                                                                                                                 |-                           |
|links                    |TODO                                                                                                                 |-                           |
|logo                     |TODO                                                                                                                 |-                           |
|mapLocale                |TODO                                                                                                                 |-                           |
|rangeValidations         |TODO                                                                                                                 |-                           |
|runExtrasLabel           |TODO                                                                                                                 |-                           |
|runGroups                |TODO                                                                                                                 |-                           |
|scriptIds                |TODO                                                                                                                 |-                           |
|spreadsheetIds           |TODO                                                                                                                 |-                           |
|templates                |TODO                                                                                                                 |-                           |
|title                    |TODO                                                                                                                 |-                           |

### Customise > Clear cache

This deletes all data from the cache.

The [Apps Script PropertiesService](https://developers.google.com/apps-script/reference/properties) is used to **cache** information which:

* is expensive (time-consuming) for the app to query the spreadsheet for
* needs to be accessible from different parts of the application.

Clear the cache after changing the spreadsheet or if the app and spreadsheet don't match up anymore due to the cached data being stale (out of date).

After clearing the cache, you will need to quit and reopen the app (or refresh the spreadsheet) so that the app can reinitialise with fresh data.

### Customise > Regenerate spreadsheet inputs (checkboxes and dropdowns)

This process takes several minutes. Checkboxes and Dropdowns will disappear and be replaced by their data values. After a delay, the checkboxes and dropdowns will reappear.

#### Checkboxes and Dropdowns

The app's (re)generation process takes the `NRVolumeFractions` and the `NRContainerCapacities` and generates the amounts shown in the dropdown.

For example, if a wheelie bin is 140L, then `25%` of this is 35L, `50%` is 70L, `75%` is 105L, `100%` is 140L, and `125%` is 175L.

A Mobile App user sees both fraction and litre values.

A Spreadsheet App user sees only the litre values. These can then be added up to show how much food waste was collected.

A side effect of changing the dropdown values is that many cells that have already been filled with a value could become 'invalid', as the amounts shown in the spreadsheet may no longer align with the values in the dropdown. You could manually rectify this by choosing the new most appropriate value from the dropdown, however this is optional as historical data isn't actually used by the Mobile App.

#### Test your changes

1. **Kaicycle Help > Mobile app > Open STABLE app**
2. Load the relevant run
3. Locate the relevant collection
4. Select a value from the dropdown or toggle a checkbox
5. **Kaicycle Help > Develop > Spreadsheet - Master**
6. Review the cell used by this collection and date and verify that the selected value is shown there.
