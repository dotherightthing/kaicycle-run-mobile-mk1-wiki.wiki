# Users

## Introduction

**App Users** can use different features of the app:

1. **Spreadsheet App Users** can see and use enhancements to the spreadsheet. These include dropdown menus, checkboxes and the Kaicycle App Help menu.
2. **Mobile App Users** can see and use the smartphone app. This includes the interface and two-way communication with the spreadsheet.

**App Users** are created by **Admins**:

1. **Spreadsheet Admins** can create other Spreadsheet Admins
1. **Project Admins** can create Spreadsheet App Users and Mobile App Users

`TODO finish above`

## Prequisites

### Add a Spreadsheet Admin (All App Users)

The app reads and writes spreadsheet data, therefore all app users also need permission to edit the spreadsheet.

Without sufficient permissions, a user may be able to view the spreadsheet, but they will not see the spreadsheet enhancements and the mobile app will not be able to write to the spreadsheet.

The following steps will add a **Spreadsheet Admin** with a role of **Editor**. This person will then be allowed to edit the spreadsheet - and add other editors.

Note: only existing **Spreadsheet Admins** can add new ones. If you wish to become a **Spreadsheet Admin** please ask an existing **Spreadsheet Admin** to add you. The developer can do this but for security reasons it's recommended that you ask someone at Kaicycle.

1. Click the **Share** button (top right of Spreadsheet)
2. Click the **Add people, groups and calendar events** search field
3. Type or paste one or more email addresses
4. Open the **Viewer/Commenter/Editor** dropdown and select **Editor**
5. Click the **Done** button

## Menu items

### Add a Spreadsheet App User

The following steps will provide access to the Apps Script project, which is linked to the spreadsheet as a code library.

Note: only existing **Spreadsheet App Users** can add new ones. If you wish to become a **Spreadsheet App User** please ask an existing **Spreadsheet App User** to add you. Alternatively, [ask the developer to add you](mailto:dotherightthingnz@gmail.com?subject=[Github]%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20a%20spreadsheet%20app%20user).

1. **Kaicycle App Help > Manage Users > Add a Spreadsheet App User**
2. Click the **Share this project with others** button (top right of Apps Script overview screen).
3. Click the **Add people, groups and calendar events** search field
4. Type or paste one or more email addresses
5. Open the **Viewer/Editor** dropdown and select **Editor**
6. Click the **Done** button

Note:

* **Viewer** access only provides access to the STABLE (deployed) version of the app: **Kaicycle App Help > Mobile App > Open Stable App**
* **Editor** also provides access to the Deploy menu and in turn the DEV (`Head`) version of the app: **Kaicycle App Help > Mobile App > Open Dev App**

### Add a Mobile App User

The app has a permanent status of **testing** rather than **in production**. This means that only **Test** users may access the app. This is done on the GCP (Google Cloud Platform).

Note: only existing **Project Admins** can add **Mobile App Users**. If you wish to become a **Project Admin** please [ask the developer to add you](mailto:dotherightthingnz@gmail.com?subject=[Github]%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20a%20project%20admin).

1. **Kaicycle App Help > Users > Add a Mobile App User**
2. Click the **Add users** button (below the **OAuth user cap** and **Test users** headings)
3. Enter an email address into the input field
4. Click the **Save** button
5. This user is now allowed to access the **STABLE** version of the app: **Kaicycle App Help > Mobile App > Open Stable App**
6. The **DEV** version will show a prompt to **Request access**: **Kaicycle App Help > Mobile App > Open Dev App**

### Add a Project Admin

Note: only existing **Project Admins** can add new ones. If you wish to become a **Project Admin** please [ask the developer to add you](mailto:dotherightthingnz@gmail.com?subject=[Github]%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20a%20project%20admin).

1. **Kaicycle App Help > Manage Admins & Users > Add a Project Admin**
2. Click the **Grant access** button
3. Focus the **New pricipals** field (under **Add principals** heading)
4. Type an email address
5. Select the relevant match
6. Select **Quick Access > Basic > Editor** from **Role** dropdown
7. Click the **Save** button
