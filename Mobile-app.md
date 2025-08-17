# Mobile app

## Introduction

The mobile app is a smartphone-friendly interface which reads from and writes to the spreadsheet.

## "Kaicycle App" menu items

### Mobile app > Open STABLE app

Opens the latest version of the STABLE (published) app. This includes all changes in the version history (accessible from the footer of the mobile app).

### Mobile app > Open DEV app

Opens the latest version of the DEV (development) app. This includes undocumented and experimental changes.

### Mobile app > Add Editor to Spreadsheet

Opens a link to Google's instructions to **Share a spreadsheet with specific people**.

Please add the user as an **Editor**.

The app reads and writes spreadsheet data, so **both mobile app users and spreadsheet users need permission to edit the spreadsheet**.

### Mobile app > Add Test User to Google Cloud project

This opens the "kaicycle-run-mobile-mk1" **Google Cloud** project, where **Test Users** are managed.

As the app has a permanent status of **testing** (rather than **in production**) only **Test Users** may access the app.

Adding a new Test User is done by a **Project Principal**, which is someone who has access to the GCP (Google Cloud Platform).

The steps below assume that you are already a Project Principal:

1. Click menu item
2. The Google Cloud console will open
3. Scroll down to **OAuth user cap** and **Test users**
4. Click the **Add users** button
5. Enter an email address into the input field
6. Click the **Save** button
7. This user is now allowed to access the **STABLE** version of the app: **Kaicycle App > Mobile App > Open Stable App**
8. The **DEV** version will show a prompt to **Request access**: **Kaicycle App > Mobile App > Open Dev App**

### Mobile app > Add Project Principal to Google Cloud project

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
