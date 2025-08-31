# Mobile app

## Introduction

The mobile app is a smartphone-friendly interface which reads from and writes to the spreadsheet.

## "Kaicycle App" menu items

### Mobile app > App - Open STABLE Mobile app

Opens the latest version of the STABLE (published) app. This includes all changes listed in the version history (accessible from the footer of the mobile app).

### Mobile app > Master Spreadsheet - Add Editor

Opens a link to Google's instructions to **Share a spreadsheet with specific people**.

The STABLE (published) app reads from and writes to the Master Spreadsheet, so please add the user as an **Editor**.

### Mobile app > App - Open DEV Mobile app

Opens the latest version of the DEV (development) app. This includes undocumented and experimental changes.

### Mobile app > Test Spreadsheet - Add Editor

Opens a link to Google's instructions to **Share a spreadsheet with specific people**.

The DEV (development) app reads from and writes to the Test Spreadsheet, so please add the user as an **Editor**.

### Mobile app > App - Apps Script project - Add Editor

This is only necessary if a Mobile App user needs to access the **DEV** app.

The following steps will provide access to the "Kaicycle Run Mobile Mk1" **Apps Script** project, which is linked to the spreadsheet as a code library.

The user must be added as an Editor rather than a Viewer. A **Viewer** can only access the STABLE (deployed) version of the app: **Kaicycle App > Mobile App > App - Open STABLE Mobile app**. An **Editor** can also access the Deploy menu and in turn the DEV (`Head`) version of the app: **Kaicycle App > Mobile App > App - Open DEV Mobile app**.

Note: only existing **Spreadsheet App Users** can add new ones. If you wish to become a **Spreadsheet App User** please ask an existing **Spreadsheet App User** to add you. Alternatively, [ask the developer to add you](mailto:dotherightthingnz@gmail.com?subject=[Github]%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20a%20spreadsheet%20app%20user).

1. **Kaicycle App > Share > Add a Spreadsheet App User**
2. This will open the Apps Script project overview screen
3. Click the **Share this project with others** button (top right)
4. Click the **Add people, groups and calendar events** search field
5. Type or paste one or more email addresses
6. Open the **Viewer/Editor** dropdown and select **Editor**
7. Click the **Done** button

---

### Mobile app > Google Cloud project - Add Project Principal

This opens the "kaicycle-run-mobile-mk1" **Google Cloud** project, where **Project Principals** (Admins) are managed. Only **Project Principals** are able to add **Test Users** (see above).

If you wish to become a **Project Principal**, please [ask the developer to add you](mailto:dotherightthingnz@gmail.com?subject=[Github]%20Kaicycle%20Run%20Mobile%20-%20Request%20to%20add%20a%20Project%20Principal)

The steps below assume that you are already a Project Principal:

1. Click menu item
2. Click the **Grant access** button
3. Focus the **New pricipals** field (under **Add principals** heading)
4. Type an email address
5. Select the relevant match
6. Select **Quick Access > Basic > Editor** from **Role** dropdown
7. Click the **Save** button

### Mobile app > Google Cloud project - Add Test User

This opens the "kaicycle-run-mobile-mk1" **Google Cloud** Audience page, where **Test Users** are managed.

Note: Because the Google Cloud instance is not linked to a paid **Google Workspace** account managed by an **organisation**, the app is not **published**. This is because publishing the app would open up access to any **External** user - i.e. anyone with a Gmail account. While the app remains unpublished it has a status of **Testing**, which means that only **Test Users** can access it. It would be safe to publish the app if access could be limited to **Internal** users, however this would require a paid Google Workspace account, with each app user requiring a license to use that workspace.

Adding a new **Test User** is done by a **Project Principal**, which is someone who has access to the Cloud Project.

The steps below assume that you are already a Project Principal:

1. Click menu item
2. The Google Cloud console will open
3. Scroll down to **OAuth user cap** and **Test users**
4. Click the **Add users** button
5. Enter an email address into the input field
6. Click the **Save** button
7. This user is now allowed to access the **STABLE** version of the app: **Kaicycle App > Mobile App > App - Open STABLE Mobile app**
8. The **DEV** version will show a prompt to **Request access**: **Kaicycle App > Mobile App > App - Open DEV Mobile app**. This can be overcome by adding the user as an Editor: **Mobile app > App - Apps Script project - Add Editor**
