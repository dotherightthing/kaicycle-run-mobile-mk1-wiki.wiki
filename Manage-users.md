# Manage users

## Introduction

Giving users access to the app involves granting them multiple types of permission:

### Mobile App - STABLE version

#### 1. Permission to load the app

This is required because the app's status is 'Testing' not 'In Production'

If permission is not granted, when the user tries to grant the app permission to access their (Kaicycle's) data on Google they will see this error:

> Access blocked: Kaicycle Run Mobile Mk1 has not completed the Google verification process

To add permission:

Manage users > Cloud Project Audience - Add Test User

#### 2. Permission to edit the MASTER spreadsheet

This is required because the app edits the MASTER spreadsheet on the user's behalf.

If permission is not granted, when the user loads the STABLE app they will see this error:

> Exception: You do not have permission to access the requested document. (line 92, file "Classes/KrmApp")

To add permission:

Manage users > Master Spreadsheet - Add Editor

1. Open spreadsheet
2. Click "Share"
3. Click the **Add people, groups and calendar events** search field
4. Type or paste one or more email addresses
5. Open the **Viewer/Commenter/Editor** dropdown and select **Editor**
6. Click the **Done** button

### Mobile App - DEV version

#### 1. Permission to load the app

This is required because because the app's status is 'Testing' not 'In Production'

If permission is not granted, when the user tries to grant the app permission to access their (Kaicycle's) data on Google they will see this error:

> Access blocked: Kaicycle Run Mobile Mk1 has not completed the Google verification process

To add permission:

Manage users > Cloud Project Audience - Add Test User

#### 2. Permission to edit the TEST spreadsheet

This is required because the app edits the TEST spreadsheet on the user's behalf.

If permission is not granted, when the user loads the DEV app they will see this error:

> Exception: You do not have permission to access the requested document. (line 92, file "Classes/KrmApp")

To add permission:

Manage users > Test Spreadsheet - Add Editor

1. Open spreadsheet
2. Click "Share"
3. Click the **Add people, groups and calendar events** search field
4. Type or paste one or more email addresses
5. Open the **Viewer/Commenter/Editor** dropdown and select **Editor**
6. Click the **Done** button

#### 3. Permission to access test deployments of the app code

This is required because the DEV version has not been published.

If permission is not granted, when the user loads the DEV app they will see this error:

> You need access

To add permission:

Manage users > App - Apps Script project - Add Editor

### Spreadsheet App - MASTER spreadsheet

#### 1. Permission to view the App's Apps Script project

This is required because the spreadsheet menu calls functions from it.

If permission is not granted, when the user clicks on a menu item they will see this error: 

> Library with identifier KaicycleRunMobileMk1 is missing (perhaps it was deleted, or maybe you don't have read access?)

To add permission:

Manage users > App - Apps Script project - Add Editor *(but Viewer will suffice)*

#### 2. Permission to edit the MASTER spreadsheet

This is required because some menu items alter the spreadsheet.

To add permission:

Manage users > Test Spreadsheet - Add Editor

In addition the **user** will also need to grant **Authorisation** to the app, so that it can read from the MASTER spreadsheet:

1. Open the MASTER spreadsheet
2. An **Authorisation required** popup will appear.
3. Select an account to sign in with
4. You will see a message **Google hasn’t verified this app**
5. Click the **Advanced** link
6. Click the **Go to Kaicycle Runsheet & Rosters (unsafe)** link
7. Scroll down to **Select what Kaicycle Runsheet & Rosters can access**
8. Click the **Select all** checkbox
9. Scroll down to the bottom
10. Click the **Continue** button

### Spreadsheet App - TEST spreadsheet

#### 1. Permission to view the App's Apps Script project

This is required because the spreadsheet menu calls functions from it

If permission is not granted, when the user clicks on a menu item they will see this error: 

> Library with identifier KaicycleRunMobileMk1 is missing (perhaps it was deleted, or maybe you don't have read access?)

To add permission:

Manage users > App - Apps Script project - Add Editor *(but Viewer will suffice)*

#### 2. Permission to edit the TEST spreadsheet

This is required because some menu items alter the spreadsheet.

To add permission:

Manage users > Test Spreadsheet - Add Editor

In addition the **user** will also need to grant **Authorisation** to the app, so that it can read from the TEST spreadsheet:

1. Open the TEST spreadsheet
2. An **Authorisation required** popup will appear.
3. Select an account to sign in with
4. You will see a message **Google hasn’t verified this app**
5. Click the **Advanced** link
6. Click the **Go to Kaicycle Runsheet & Rosters (unsafe)** link
7. Scroll down to **Select what Kaicycle Runsheet & Rosters can access**
8. Click the **Select all** checkbox
9. Scroll down to the bottom
10. Click the **Continue** button

## Kaicycle App menu items

### Manage users > App - Apps Script project - Add Editor

This is only necessary if a Mobile App user needs to access the **DEV** app.

The following steps will provide access to the "Kaicycle Run Mobile Mk1" **Apps Script** project, which is linked to the spreadsheet as a code library.

The user must be added as an Editor rather than a Viewer:

A **Viewer** can only access:

* The STABLE (deployed) version of the app: **Kaicycle App > Mobile App > Mobile app - STABLE version**.
* Functioning menu items in the spreadsheet.

An **Editor** can also access:

* The Deploy menu and in turn the DEV (`Head`) version of the app: **Kaicycle App > Mobile App > Mobile app - DEV version**.

Note: only existing **Spreadsheet App Users** can add new ones. If you wish to become a **Spreadsheet App User** please ask an existing **Spreadsheet App User** to add you. Alternatively, [ask the developer to add you](mailto:dotherightthingnz@gmail.com?subject=[Github]%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20a%20spreadsheet%20app%20user).

1. **Kaicycle App > Share > Add a Spreadsheet App User**
2. This will open the Apps Script project overview screen
3. Click the **Share this project with others** button (top right)
4. Click the **Add people, groups and calendar events** search field
5. Type or paste one or more email addresses
6. Open the **Viewer/Editor** dropdown and select **Editor**
7. Click the **Done** button

---

### Manage users > Cloud Project Audience - Add Test User

This opens the `kaicycle-run-mobile-mk1` **Google Cloud** Project Audience page, where **Test Users** are managed.

Note: Because the Google Cloud instance is not linked to a paid **Google Workspace** account managed by an **organisation**, the app is not **published**. This is because publishing the app would open up access to any **External** user - i.e. anyone with a Gmail account. While the app remains unpublished it has a status of **Testing**, which means that only **Test Users** can access it. It would be safe to publish the app if access could be limited to **Internal** users, however this would require a paid Google Workspace account, with each app user requiring a license to use that workspace.

Adding a new **Test User** is done by a **Project Principal**, which is someone who has access to the Cloud Project.

The steps below assume that you are already a Project Principal:

1. Click menu item
2. The Google Cloud console will open
3. Scroll down to **OAuth user cap** and **Test users**
4. Click the **Add users** button
5. Enter an email address into the input field
6. Click the **Save** button
7. This user is now allowed to access the **STABLE** version of the app: **Kaicycle App > Mobile App > Mobile app - STABLE version**
8. The **DEV** version will show a prompt to **Request access**: **Kaicycle App > Mobile App > Mobile app - DEV version**. This can be overcome by adding the user as an Editor: **Manage users > App - Apps Script project - Add Editor**

Note: removing a Test User does not appear to revoke their ability to load the app even though the UI flow states that it will.

### Manage users > Cloud Project IAM - Add Project Principal

This opens the "kaicycle-run-mobile-mk1" **Google Cloud** project, where **Project Principals** (Admins) are managed. Only **Project Principals** are able to add **Test Users** to the project (see above).

If you wish to become a **Project Principal**, please [ask the developer to add you](mailto:dotherightthingnz@gmail.com?subject=[Github]%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20a%20Project%20Principal)

The steps below assume that you are already a Project Principal:

1. Click menu item
2. Click the **Grant access** button
3. Focus the **New pricipals** field (under **Add principals** heading)
4. Type an email address
5. Select the relevant match
6. Select **Quick Access > Basic > Editor** from **Role** dropdown
7. Click the **Save** button

---

### Manage users > Spreadsheet - Add Editor

Opens a link to Google's instructions to **Share a spreadsheet with specific people**.

Please add the user as an **Editor**.
