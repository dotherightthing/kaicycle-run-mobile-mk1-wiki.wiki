# Customise

## Introduction

Some parts of the app can be customised without involving a developer.

## "Kaicycle App" menu items

Note: menu item links will only work for Spreadsheet App Users.

### Customise > Edit variables

TODO

### Customise > Regenerate spreadsheet inputs

TODO

### Customise > Clear cache

This deletes all data from the cache.

The [Apps Script PropertiesService](https://developers.google.com/apps-script/reference/properties) is used to **cache** information which:

* is expensive (time-consuming) for the app to query the spreadsheet for
* needs to be accessible from different parts of the application.

Clear the cache after changing the spreadsheet or if the app and spreadsheet don't match up anymore due to the cached data being stale (out of date).

After clearing the cache, you will need to quit and reopen the app (or refresh the spreadsheet) so that the app can reinitialise with fresh data.
