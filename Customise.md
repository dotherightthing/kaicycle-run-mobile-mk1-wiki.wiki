# Customise

## Introduction

Some parts of the app can be customised without involving a developer.

## "Kaicycle App" menu items

Note: menu item links will only work for Spreadsheet App Users.

### Customise > View cache

This displays the contents of the cache in a modal (pop-up window).

The [Apps Script PropertiesService](https://developers.google.com/apps-script/reference/properties) is used to **cache** information which:

* is expensive (time-consuming) for the app to query the spreadsheet for
* needs to be accessible from different parts of the application.

In the modal, data is formatted as JSON (JavaScript Object Notation) which groups properties (labels) with their current values.

### Customise > Clear cache

This deletes all data from the cache.

Do this after changing the spreadsheet or if the app and spreadsheet don't match up anymore due to the cached data being stale (out of date).

After clearing the cache, you will need to quit and reopen the app (or refresh the spreadsheet) so that the app can reinitialise with fresh data.
