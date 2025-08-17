# Develop

## Introduction

Information for developers.

## "Kaicycle App" menu items

### Develop > Apps Script project

Opens the Apps Script project. This is where the app code is hosted.

Please [email the developer to request access](mailto:dotherightthingnz@gmail.com?subject=%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20developer).

### Develop > Github repository

Opens the Github repository, the source of truth. This is a private repository which contains the app code and technical documentation.

Please [email the developer to request access](mailto:dotherightthingnz@gmail.com?subject=%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20developer).

### Develop > Version history

Opens a popup containing the Apps Script project version history.

### Develop > View cache

This displays the contents of the cache in a modal (pop-up window).

The [Apps Script PropertiesService](https://developers.google.com/apps-script/reference/properties) is used to **cache** information which:

* is expensive (time-consuming) for the app to query the spreadsheet for
* needs to be accessible from different parts of the application.

In the modal, data is formatted as JSON (JavaScript Object Notation) which groups properties (labels) with their current values.
