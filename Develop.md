# Develop

## Introduction

Information for developers.

## "Kaicycle App" menu items

### Develop > App - Apps Script project

Opens the Apps Script project for the app. This is where the app code is hosted.

Please [email the developer to request access](mailto:dotherightthingnz@gmail.com?subject=%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20developer).

### Develop > App - Github repository

This is a private repository which contains the app code and technical documentation. It is the source of truth.

Please [email the developer to request access](mailto:dotherightthingnz@gmail.com?subject=%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20developer).

### Develop > App - View cache

This displays the contents of the cache in a modal (pop-up window).

### Develop > App - Clear cache

This deletes all data from the cache.

The [Apps Script PropertiesService](https://developers.google.com/apps-script/reference/properties) is used to **cache** information which:

* is expensive (time-consuming) for the app to query the spreadsheet for
* needs to be accessible from different parts of the application.

Clear the cache after changing the spreadsheet or if the app and spreadsheet don't match up anymore due to the cached data being stale (out of date).

After clearing the cache, you will need to quit and reopen the app (or refresh the spreadsheet) so that the app can reinitialise with fresh data.

---

### Develop > Spreadsheet - Master

This is Kaicycle's copy of the Spreadsheet.

### Develop > Spreadsheet - Master - Apps Script project

Opens the Apps Script project for the Master Spreadsheet.

The Master Spreadsheet connects to the App's Apps Scripts project by importing `KaicycleRunMobileMk1` as a Google Apps Script Library.

App functions are called by **Triggers** which fire when the spreadsheet is opened or edited.

After publishing a new version of the app, update the version the Master Spreadsheet is using:

1. Open menu item
2. Open **Editor** (left hand nav bar)
3. Locate **Libraries**
4. Double-click `KaicycleRunMobileMk1`
5. Select the latest numbered version from the **Version** dropdown
6. Click the **Save** button

`Code.js` calls methods in the main app via the `triggerKrm~` functions in the main app's `Middleware.js`.

---

### Develop > Spreadsheet - Test

This is an editable copy of the spreadsheet used for testing.

### Develop > Spreadsheet - Test - Apps Script project

Opens the Apps Script project for the Test Spreadsheet.

The Test Spreadsheet connects to the App's Apps Scripts project by importing `KaicycleRunMobileMk1` as a Google Apps Script Library.

App functions are called by **Triggers** which fire when the spreadsheet is opened or edited.

The Test Spreadsheet always uses the `head` (latest) version of `KaicycleRunMobileMk1`.

`Code.js` calls methods in the main app via the `triggerKrm~` functions in the main app's `Middleware.js`.

Please [email the developer to request access](mailto:dotherightthingnz@gmail.com?subject=%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20developer).

---

### Develop > Unit Tests - Apps Script project

Opens the Apps Script project for the Unit Tests.

The Unit Tests connect to the main app by importing `KaicycleRunMobileMk1` and `QUnitGS2` as Google Apps Script Libraries.

The Test Spreadsheet always uses the `head` (latest) version of `KaicycleRunMobileMk1`.

`Code.js` calls methods in the main app via the `testKrm~` functions in the main app's `Middleware.js`.

Note: The user must be an **Editor** of the Unit Tests project otherwise the tests will not run.

Please [email the developer to request access](mailto:dotherightthingnz@gmail.com?subject=%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20developer).

### Develop > Unit Tests - Github repository

This is a private repository which contains the unit tests for the app code and technical documentation.

Please [email the developer to request access](mailto:dotherightthingnz@gmail.com?subject=%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20developer).

### Develop > Unit Tests - Run

Runs QUnit tests in a browser window. These test that the various app functions work as expected.

Unit tests run on a combination of fixed settings and live spreadsheet data from the Test Spreadsheet. This means that when the Test Spreadsheet changes, tests will inevitably fail until they are updated. While this adds maintenance overhead it also safeguards against spreadsheet authors making breaking changes unintentionally.

---

### Develop > Wiki - Github repository

This is a public repository. It contains a wiki which is automatically updated whenever code is pushed to the App's private Github repository.
