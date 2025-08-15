# Users

## Introduction

There are two ways to think of the **App** and two corresponding types of **App User**:

1. A **Spreadsheet App User** needs to be able to see and use enhancements to the spreadsheet. These include dropdown menus, checkboxes and the **Kaicycle App Help** menu.
2. A **Mobile App User** needs to be able to see and use the smartphone app. This includes the interface and two-way communication with the spreadsheet.

## All users

The app reads and writes company data, therefore you will need permission to edit the spreadsheet in order to access the app.

If the spreadsheet is not shared, the user may still be able to view it, but they will not see the app enhancements and the mobile app will not be able to write to it.

1. Click the spreadsheet **Share** button (top right)
2. Click the **Add people, groups and calendar events** search field
3. Type or paste one or more email addresses
4. Select **Editor** from **Viewer/Commenter/Editor** dropdown
5. Click the **Done** button

## Spreadsheet App Users only

Share the Apps Script project which is linked to the spreadsheet as a code library:

1. **Kaicycle App Help > Code > Open Apps Script Project**
2. Click the **Share this project with others** button (top right).
3. Click the **Add people, groups and calendar events** search field
4. Type or paste one or more email addresses
5. Select **Editor** from **Viewer/Editor** dropdown
6. Click the **Done** button

Note:

* **Viewer** access only provides access to the **STABLE** (deployed) version of the app: **Kaicycle App Help > Mobile App > Open Stable App**
* **Editor** also provides access to the **Deploy** menu and in turn the **DEV** (`Head`) version of the app: **Kaicycle App Help > Mobile App > Open Dev App**

## Mobile App Users only

The app has a permanent status of **testing** rather than **in production**. This means that only **Test** users may access the app.

To add a test user to the GCP (Google Cloud Platform) project:

1. **Kaicycle App Help > Users > Add/Remove App Users**
2. Click the **Add users** button (below the **OAuth user cap** and **Test users** headings)
3. Enter an email address into the input field
4. Click the **Save** button
5. This user is now allowed to access the **STABLE** version of the app: **Kaicycle App Help > Mobile App > Open Stable App**
6. The **DEV** version will show a prompt to **Request access**: **Kaicycle App Help > Mobile App > Open Dev App**
