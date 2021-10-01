# Documentation for developers

Further documentation does not exist yet. You could help writing some?

* As GitHub user you may just edit this wiki (please notify me if you can't, it's the first time I try this wiki).
* Else, please send your writeup/modifications to twofactor_email at seyfarth dot de.

Apart from documentation, help is also needed for localization (since I only speak german and english and very little french) – and for improving code quality and implementing new features (since I'm not a developer myself).

## ToDo

* Create new screenshots, probably after most of the issues are solved since they impact the visuals.

## Open questions

* Shall the App NAME be localized?
  - Pro: Easier to read for native speakers (whereas I doubt that there are may admins using NC that can't speak english)
  - Con: The app is then no longer listed next to it's companion apps such as "Two-Factor TOTP" or "Two-Factor U2F"

## Notes

* What is the ideal Screenshot / Thumbnail image size?
  - I deducted these sizes from the store by measuring how big images are displayed:
    - Screenshot: 855x479 px
    - Thumbnail: 357x200 px
    It seems to fit, but is it really not rezized? (Needs verification, either by looking into HTML code or by visual pixel-comparison)
  - Yet I noticed that the screenshot is cropped when displayed in a Nextcloud instance's /settings/apps/installed/twofactor_email (and seems to have a different size there, too.

  So, rather reduce size a bit (is it stretched then, or just centered?)?