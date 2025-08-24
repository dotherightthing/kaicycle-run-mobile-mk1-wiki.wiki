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

### Develop > Master Spreadsheet

This is Kaicycle's copy of the Spreadsheet.

### Develop > Master Spreadsheet - Apps Script project

Opens the Apps Script project for the Master Spreadsheet. This is where the Master Spreadsheet connects to the app.

After publishing a new version of the app, update the version the Master Spreadsheet is using:

1. Open menu item
2. Open **Editor** (left hand nav bar)
3. Locate **Libraries**
4. Double-click `KaicycleRunMobileMk1`
5. Select the latest numbered version from the **Version** dropdown
6. Click the **Save** button

---

### Develop > Test Spreadsheet

This is an editable copy of the spreadsheet used for testing.

### Develop > Test Spreadsheet - Apps Script project

Opens the Apps Script project for the Test Spreadsheet. This is where the Test Spreadsheet connects to the app.

The Test Spreadsheet always uses the `head` version of `KaicycleRunMobileMk1`.

---

### Develop > Unit Tests - Apps Script project

TODO

### Develop > Unit Tests - Github repository

This is a private repository which contains the unit tests for the app code and technical documentation.

Please [email the developer to request access](mailto:dotherightthingnz@gmail.com?subject=%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20developer).

### Develop > Unit Tests - Run

Runs QUnit tests in a browser window. These test that the various app functions work as expected.

Unit tests run on a combination of fixed settings and live spreadsheet data from the Test Spreadsheet. This means that when the Test Spreadsheet changes, tests will inevitably fail until they are updated. While this adds maintenance overhead it also safeguards against spreadsheet authors making breaking changes unintentionally.

---

### Develop > Wiki - Github repository

This is a public repository. It contains a wiki which is automatically updated whenever code is pushed to the App's private Github repository.
