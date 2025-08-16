# Users

## Introduction

There are two ways to think of the **App** and two corresponding types of **App User**:

1. A **Spreadsheet App User** needs to be able to see and use enhancements to the spreadsheet. These include dropdown menus, checkboxes and the **Kaicycle App Help** menu.
2. A **Mobile App User** needs to be able to see and use the smartphone app. This includes the interface and two-way communication with the spreadsheet.

In addition there are **Admins** who can manage other users:

1. A **Spreadsheet Admin** can manage access to the spreadsheet (without enhancements).
1. A **Project Admin** can manage access to the app (mobile app and spreadsheet enhancements).

## Add a Spreadsheet Admin (Spreadsheet App Users & Mobile App Users)

The app reads and writes spreadsheet data, therefore app users also need permission to edit the spreadsheet.

If the spreadsheet is not shared, the user may still be able to view it, but they will not see the app enhancements and the mobile app will not be able to write to it.

The following steps will add a **Spreadsheet Admin** with a role of **Editor**. This person will then be allowed to edit the spreadsheet - and add other editors.

Note: only existing **Spreadsheet Admins** can add new ones. If you wish to become a **Spreadsheet Admin** please ask an existing **Spreadsheet Admin** to add you. The developer can do this but for security reasons it's best if you ask someone at Kaicycle.

1. Click the spreadsheet **Share** button (top right)
2. Click the **Add people, groups and calendar events** search field
3. Type or paste one or more email addresses
4. Select **Editor** from **Viewer/Commenter/Editor** dropdown
5. Click the **Done** button

## Add a Project Admin

Note: only existing **Project Admins** can add new ones. If you wish to become a **Project Admin** please [ask the developer to add you](mailto:dotherightthingnz@gmail.com?subject=[Github]%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20a%20project%20admin).

1. **Kaicycle App Help > Manage Admins & Users > Add a Project Admin**
2. Click the **Grant access** button
3. Focus the **New pricipals** field (under **Add principals** heading)
4. Type an email address
5. Select the relevant match
6. Select **Quick Access > Basic > Editor** from **Role** dropdown
7. Click the **Save** button

## Add a Spreadsheet App User

The following steps will provide access to the Apps Script project, which is linked to the spreadsheet as a code library.

Note: only existing **Spreadsheet App Users** can add new ones. If you wish to become a **Spreadsheet App User** please ask an existing **Spreadsheet App User** to add you. Alternatively, [ask the developer to add you](mailto:dotherightthingnz@gmail.com?subject=[Github]%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20a%20spreadsheet%20app%20user).

1. **Kaicycle App Help > Manage Users > Add a Spreadsheet App User**
2. Click the **Share this project with others** button (top right).
3. Click the **Add people, groups and calendar events** search field
4. Type or paste one or more email addresses
5. Select **Editor** from **Viewer/Editor** dropdown
6. Click the **Done** button

Note:

* **Viewer** access only provides access to the **STABLE** (deployed) version of the app: **Kaicycle App Help > Mobile App > Open Stable App**
* **Editor** also provides access to the **Deploy** menu and in turn the **DEV** (`Head`) version of the app: **Kaicycle App Help > Mobile App > Open Dev App**

## Add a Mobile App User

The app has a permanent status of **testing** rather than **in production**. This means that only **Test** users may access the app. This is done on the GCP (Google Cloud Platform).

Note: only existing **Project Admins** can add **Mobile App Users**. If you wish to become a **Project Admin** please [ask the developer to add you](mailto:dotherightthingnz@gmail.com?subject=[Github]%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20a%20project%20admin).

1. **Kaicycle App Help > Users > Add a Mobile App User**
2. Click the **Add users** button (below the **OAuth user cap** and **Test users** headings)
3. Enter an email address into the input field
4. Click the **Save** button
5. This user is now allowed to access the **STABLE** version of the app: **Kaicycle App Help > Mobile App > Open Stable App**
6. The **DEV** version will show a prompt to **Request access**: **Kaicycle App Help > Mobile App > Open Dev App**
