# Customise app

## Introduction

### Cache

The **Cache** is a temporary place to store information, which:

* is expensive (time-consuming) for the app to query the spreadsheet for
* needs to be accessible from different parts of the application.

The [Apps Script PropertiesService](https://developers.google.com/apps-script/reference/properties) is used to store this information.

## Menu items

Note: menu item links will only work for Spreadsheet App Users.

### View Cache

**Kaicycle App Help > Cache > View Cache** displays the contents of the cache in a modal (pop-up window).

The data is formatted as JSON (JavaScript Object Notation), which groups properties (labels) with their current values.

### Clear Cache

**Kaicycle App Help > Cache > Clear Cache** deletes all data from the cache.

Do this after changing the spreadsheet or if the app and spreadsheet don't match up anymore due to the cached data being stale (out of date).

After clearing the cache, you will need to quit and reopen the app (or refresh the spreadsheet) so that the app can reinitialise with fresh data.
