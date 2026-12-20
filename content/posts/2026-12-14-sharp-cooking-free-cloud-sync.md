---
layout: post
title: "Sharp Cooking adds free cloud sync with OneDrive"
date: 2026-12-14
lastmod: 2026-12-14
categories:
  - SharpCooking
description: >-
    Sharp Cooking now syncs your recipes across devices for free using OneDrive. Learn how to enable the cloud sync preview while keeping your data private.
cover:
    image: "/images/posts/sharp-cooking-sync-cover.png"
    alt: "The same Sharp Cooking bread recipe library shown in a desktop window and on an iPhone"
    caption: "One recipe library, synced across desktop and mobile"
---

A new preview version of [Sharp Cooking](https://sharpcooking.lpains.net) is now available, and it introduces recipe sync across devices. The feature uses [OneDrive](https://www.microsoft.com/microsoft-365/onedrive) and the [Microsoft Graph API](https://learn.microsoft.com/graph/overview) to store your recipes in a dedicated [app folder](https://learn.microsoft.com/onedrive/developer/rest-api/concepts/special-folders-appfolder), so Sharp Cooking can only access its own folder, not the rest of your files. You do need to sign in with a Microsoft account to use it. However, any tokens generated stay on your device, and your data flows only between your device and Microsoft. Thus, the new feature still conforms to Sharp Cooking's privacy guidelines.

## How to enable cloud sync

To try it out, first enable **Cloud Sync** on the Preview Features page:

{{< ios-screenshot src="/images/posts/sharp-cooking-options.png" alt="Sharp Cooking Preview Features page with the Enable Cloud Sync toggle turned on" >}}

Next, go to **Backup & Sync** under options, select **Cloud Sync** and select **Connect to OneDrive**, sign in, and authorize Sharp Cooking to read and update its app folder.

{{< ios-screenshot src="/images/posts/sharp-cooking-sync-login.png" alt="Sharp Cooking Cloud Sync page with the Connect to OneDrive option" >}}

You can sync manually with **Sync now**, or turn on **Sync automatically** to sync whenever the app opens and when your connection comes back online.

{{< ios-screenshot src="/images/posts/sharp-cooking-sync-now.png" alt="Sharp Cooking Cloud Sync page connected to OneDrive, showing Sync now and Sync automatically options" >}}

After the first sync, you will see your recipe files in OneDrive:

{{< ios-screenshot src="/images/posts/sharp-cooking-sync-files.png" alt="OneDrive app showing Sharp Cooking recipe files in the SharpCooking recipes folder" >}}

If multiple devices connect to the same OneDrive account, unique recipes from each device merge into one larger library.

**Important:** this feature is in preview, so use it at your own risk. I highly encourage you to review the [code](https://github.com/jlucaspains/sharp-cooking-web) and how your login is used.

Cheers,\
Lucas
