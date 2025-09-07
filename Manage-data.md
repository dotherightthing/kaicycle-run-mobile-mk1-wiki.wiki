# Manage data

## Introduction

You are currently in the {{krmEnv.deploymentAbbr}} environment. Data manipulation can be verified by viewing the "{{krmEnv.spreadsheetName}}" spreadsheet. A Test spreadsheet is used during development, to prevent accidental corruption of company data.

## Kaicycle App menu items

### Manage data > Spreadsheet - Master

Opens Kaicycle's copy of the Spreadsheet.

### Manage data > Spreadsheet - Master - Apps Script project

Opens the Apps Script project for the Master Spreadsheet.

The Master Spreadsheet connects to the App's Apps Scripts project by importing `KaicycleRunMobileMk1` as a Google Apps Script Library.

App functions are called by **Triggers** which fire when the spreadsheet is opened or edited.

After publishing a new version of the app, update the version the Master Spreadsheet is using:

1. Open menu item
1. Open **Editor** (left hand nav bar)
1. Locate **Libraries**
1. Double-click `KaicycleRunMobileMk1`
1. Select the latest numbered version from the **Version** dropdown
1. Click the **Save** button

`Code.js` calls methods in the main app via the `triggerKrm~` functions in the main app's `Middleware.js`.

***

### Manage data > Spreadsheet - Test

Opens a copy of the spreadsheet used for testing.

### Manage data > Spreadsheet - Test - Apps Script project

Opens the Apps Script project for the Test Spreadsheet.

The Test Spreadsheet connects to the App's Apps Scripts project by importing `KaicycleRunMobileMk1` as a Google Apps Script Library.

App functions are called by **Triggers** which fire when the spreadsheet is opened or edited.

The Test Spreadsheet always uses the `head` (latest) version of `KaicycleRunMobileMk1`.

`Code.js` calls methods in the main app via the `triggerKrm~` functions in the main app's `Middleware.js`.

Please [email the developer to request access](mailto:dotherightthingnz@gmail.com?subject=%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20developer).

## Other tasks

### Sync the Test spreadsheet to the Master spreadsheet

#### Part A: Create a new Test spreadsheet

Although not necessary from a technical standpoint, Part A is best done by a member of the Kaicycle organisation, so that ownership remains with Kaicycle.

1. Open the Test spreadsheet: Manage data > Spreadsheet - Test
1. Delete the Test spreadsheet: File > Move to trash
1. Open the Master spreadsheet: Manage data > Spreadsheet - Master
1. File > Make a copy
   - Name: `Kaicycle Run Mobile Mk1 Testsheet`
   - Copy comments
1. Shift + click to select all sheets _except_ "Burbs/South Runs (WED)", "North Runs (THU)" and `Run Variables`
1. Click any of the selected sheets' dropdown arrow and select _Delete_ > _OK_
1. Share > {{krmConfig.developerEmail}}

#### Part B: Link the spreadsheet to the KaicycleRunMobileMk1 app

1. Open the new Test spreadsheet
1. Extensions > Apps Script > Editor > Libraries > Add a library (+ icon)
1. Click on "Script ID" and copy and paste: `{{krmConfig.scriptIds.app}}`
1. Click "Look up"
1. Verify that the "Identifier" says `KaicycleRunMobileMk1` (if it doesn't repeat step 3).
1. Click "Add"

#### Part C: Set up trigger functions

1. Open the new Test spreadsheet
1. Extensions > Apps Script > Editor > Code.gs
1. Delete any existing code from the right hand pane
1. Copy and paste the code below into the right hand pane

<!--- @@inject: _Code-Spreadsheet.md --->

```md
/**
 * @file Code.gs
 * @summary Call library functions via spreadsheet triggers.
 */

/**
 * krmSpreadSheetOnEdit
 *
 * @param {object} e Trigger event object
 */
function krmSpreadSheetOnEdit(e) {
  KaicycleRunMobileMk1.triggerKrmSpreadsheetOnEdit(e);
}

/**
 * krmSpreadSheetOnOpen
 *
 * @param {object} e Trigger event object
 */
function krmSpreadSheetOnOpen(e) {
  KaicycleRunMobileMk1.triggerKrmSpreadsheetOnOpen(e);
}
```

<!--- @@inject-end: _Code-Spreadsheet.md --->

#### Part D: Set up triggers

1. Extensions > Apps Script > Triggers > Add Trigger
   - Choose which function to run: `krmSpreadSheetOnOpen`
   - Choose which deployment should run: `Head`
   - Select event source: `From spreadsheet`
   - Select event type: `On open`
   - Failure notification settings: `Notify me immediately`
1. Extensions > Apps Script > Triggers > Add Trigger
   - Choose which function to run: `krmSpreadSheetOnEdit`
   - Choose which deployment should run: `Head`
   - Select event source: `From spreadsheet`
   - Select event type: `On edit`
   - Failure notification settings: `Notify me immediately`

#### Part E: Link the spreadsheet and script copies (Dev only)

1. Spreadsheet ID
   - Open the new Test spreadsheet
   - Extract the Spreadsheet ID `XXXXX` from the URL: `https://docs.google.com/spreadsheets/d/XXXXX/edit`
1. Script ID
   - Open the new Test spreadsheet
   - Extensions > Apps Script > Project Settings > Script ID > Copy
1. Email the new Test spreadsheet settings to the developer: {{krmConfig.developerEmail}}
   - Spreadsheet ID from (1)
   - Script ID from (2)

The developer will then:

1. Update `krmConfig.spreadsheetIds.test`
1. Update `krmConfig.scriptIds.testSpreadsheet`
1. Clear the cache: Kaicycle App > Develop > App - Clear cache
1. Test that the DEV version writes to the new testsheet: Kaicycle App > Launch > Mobile app - DEV version
