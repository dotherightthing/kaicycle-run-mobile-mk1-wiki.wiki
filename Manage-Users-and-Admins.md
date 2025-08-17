# Users

## Introduction

**App Users** can use different features of the app.

1. **Spreadsheet App Users** can see and use enhancements to the spreadsheet. These include generated dropdown menus and checkboxes, and the Kaicycle App Help menu.
2. **Mobile App Users** can see and use the smartphone app. This includes the interface and two-way communication with the spreadsheet.

**App Users** are **created** by:

1. Spreadsheet **Editors**, who can create other Spreadsheet Editors
1. Apps Script Project **Principals**, who can create Spreadsheet App Users and Mobile App Users

In addition, all **App Users** require **Editor** access to the Spreadsheet. See **Prequisites** (below).

## Prequisites

### Spreadsheet access

The app reads and writes spreadsheet data, therefore **all app users also need permission to edit the spreadsheet**.

#### Spreadsheet Editor: Add an Editor

The following steps will add a Spreadsheet **Editor**. This person will be allowed to edit the spreadsheet - and add other **Editors**.

Only a Spreadsheet Editor can grant access to the spreadsheet. This includes the Spreadsheet **Owner** (who is also an Editor).

1. Click the **Share** button (top right of Spreadsheet)
2. Click the **Add people, groups and calendar events** search field
3. Type or paste one or more email addresses
4. Open the **Viewer/Commenter/Editor** dropdown and select **Editor**
5. Click the **Done** button

## Menu items

### Add a Spreadsheet App User

The following steps will provide access to the Kaicycle Run Mobile Mk1 **Apps Script** project, which is linked to the spreadsheet as a code library.

Note: only existing **Spreadsheet App Users** can add new ones. If you wish to become a **Spreadsheet App User** please ask an existing **Spreadsheet App User** to add you. Alternatively, [ask the developer to add you](mailto:dotherightthingnz@gmail.com?subject=[Github]%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20a%20spreadsheet%20app%20user).

1. **Kaicycle App Help > Manage Users and Admins > Add a Spreadsheet App User**
2. This will open the Apps Script project overview screen
3. Click the **Share this project with others** button (top right)
4. Click the **Add people, groups and calendar events** search field
5. Type or paste one or more email addresses
6. Open the **Viewer/Editor** dropdown and select **Editor**
7. Click the **Done** button

Note:

* **Viewer** access only provides access to the STABLE (deployed) version of the app: **Kaicycle App Help > Mobile App > Open Stable App**
* **Editor** also provides access to the Deploy menu and in turn the DEV (`Head`) version of the app: **Kaicycle App Help > Mobile App > Open Dev App**

### Add a Mobile App User

#### A) New User: Request access

1. **Kaicycle App Help > Manage Users and Admins > Add a Mobile App User**
2. A message will appear stating that You need access
3. Select the **Editor** radio button
4. Click the Request access button

A message will be sent to the Apps Script Project **Owner** (who is also an Editor) requesting access. You will receive an email/notification when your request is approved.

`TODO`

The app has a permanent status of **testing** rather than **in production**. This means that only **Test** users may access the app. This is done on the GCP (Google Cloud Platform).

Note: only existing **Project Principals** can add **Mobile App Users**. If you wish to become a **Project Principal** please [ask the developer to add you](mailto:dotherightthingnz@gmail.com?subject=[Github]%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20a%20project%20admin).

1. **Kaicycle App Help > Users > Add a Mobile App User**
2. Click the **Add users** button (below the **OAuth user cap** and **Test users** headings)
3. Enter an email address into the input field
4. Click the **Save** button
5. This user is now allowed to access the **STABLE** version of the app: **Kaicycle App Help > Mobile App > Open Stable App**
6. The **DEV** version will show a prompt to **Request access**: **Kaicycle App Help > Mobile App > Open Dev App**

### Add a Project Principal

Note: only existing **Project Principals** can add new ones. If you wish to become a **Project Principal** please [ask the developer to add you](mailto:dotherightthingnz@gmail.com?subject=[Github]%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20a%20project%20admin).

1. **Kaicycle App Help > Manage Users and Admins > Add a Project Principal**
2. Click the **Grant access** button
3. Focus the **New pricipals** field (under **Add principals** heading)
4. Type an email address
5. Select the relevant match
6. Select **Quick Access > Basic > Editor** from **Role** dropdown
7. Click the **Save** button
