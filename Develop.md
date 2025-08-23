# Develop

## Introduction

Information for developers.

## "Kaicycle App" menu items

### Develop > Apps Script project - App

Opens the Apps Script project for the app. This is where the app code is hosted.

Please [email the developer to request access](mailto:dotherightthingnz@gmail.com?subject=%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20developer).

### Develop > Github repository - App

Opens the Github repository, the source of truth. This is a private repository which contains the app code and technical documentation.

Please [email the developer to request access](mailto:dotherightthingnz@gmail.com?subject=%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20developer).

---

### Develop > Spreadsheet - Master

This is Kaicycle's copy of the spreadsheet.

### Develop > Apps Script project - Master spreadsheet

Opens the Apps Script project for the spreadsheet. This is where the spreadsheet connects to the app.

After publishing a new version of the app, update the version the spreadsheet is using:

1. Open menu item
2. Open **Editor** (left hand nav bar)
3. Locate **Libraries**
4. Double-click `KaicycleRunMobileMk1`
5. Select the latest numbered version from the **Version** dropdown
6. Click the **Save** button

---

### Develop > Spreadsheet - Test

This is an editable copy of the spreadsheet used for testing.

### Develop > Apps Script project - Unit Tests

TODO

### Develop > Run Unit Tests

TODO

---

### Develop > Github repository - Wiki

Opens the public wiki for the app. The wiki is automatically updated whenever code is pushed to the app repository.

---

### Develop > View cache

This displays the contents of the cache in a modal (pop-up window).

### Develop > Clear cache

This deletes all data from the cache.

The [Apps Script PropertiesService](https://developers.google.com/apps-script/reference/properties) is used to **cache** information which:

* is expensive (time-consuming) for the app to query the spreadsheet for
* needs to be accessible from different parts of the application.

Clear the cache after changing the spreadsheet or if the app and spreadsheet don't match up anymore due to the cached data being stale (out of date).

After clearing the cache, you will need to quit and reopen the app (or refresh the spreadsheet) so that the app can reinitialise with fresh data.
