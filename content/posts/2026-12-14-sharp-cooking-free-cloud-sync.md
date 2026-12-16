---
layout: post
title: "Sharp Cooking app adds free cloud sync"
date: 2026-12-14
lastmod: 2026-12-14
categories:
  - SharpCooking
description: >-
    Feature Alert! You can finally sync recipes accross multiple devices using Sharp Cooking. 
cover:
    image: "/images/posts/sharp-cooking.png"
    alt: "TBD"
    caption: "TBD"
---

~~Sharp Cooking was designed to be private. There are no logins and your data remains local unless you share it yourself. The backend only keeps your recipes for 1 hour if you use cloud share and if you import a recipe from a website, everything is done in memory on the backend. However, this makes challenging to integrate features like sync between devices.~~

A new preview version of Sharp Cooking is now available that introduces recipe sync accross devices. The new feature uses OneDrive and MS Graph to access a SharpCooking specific folder. You do need to login with OneDrive to use the feature, however, any tokens generated are kept on your device only and all data exchange is exclusively between your device and Microsoft's MS Graph API. Thus, the new feature still conforms to Sharp Cooking privacy guidelines.

To try it out, first enable the feature in Preview Features page:

{{< ios-screenshot src="/images/posts/sharp-cooking-options.png" alt="Sharp Cooking Options" >}}

Login and authorize the Sharp Cooking app to view and update the data in SharpCooking app folder.

{{< ios-screenshot src="/images/posts/sharp-cooking-sync-login.png" alt="Sharp Sync Login" >}}

You can manually sync using the "Sync Now" button or enable the Automatic Sync feature to sync when you go back to the home page.

{{< ios-screenshot src="/images/posts/sharp-cooking-sync-now.png" alt="Sharp Sync Login" >}}

After the first sync is done, you will see the files in OneDrive

{{< ios-screenshot src="/images/posts/sharp-cooking-sync-files.png" alt="Sharp Sync Login" >}}

If multiple devices connect to the same OneDrive account, unique recipes from each device will merge into the larger library.

IMPORTANT: this feature is in preview, use it at your own risk. I highly encourage you to review the code and how your login is used.

Cheers,\
Lucas