* Are you – as "any GitHub user" – able to edit this wiki? (please notify me if you can't, it's the first time I try this wiki).

## ToDo / Help appreciated

* Move to proper CI environment, automating builds as much as possible, implement consistency checks
* Develop module and UI tests – I have zero experience how to do that – But manual checking is tiring and error-prone
* Improve code quality and implement new features – I'm not a developer but try my best
* Fields of improvement I see
  - When verifying upon setup (in personal security settings), one has to enter the code. ATM, pressing "Enter" in the input field does not send the form. Is that to be expected or solvable? Using FORM elements or JS? Should this be issue/PR? This was (and with #289 probably will be) the same issue for the main authentication form.
  - The state machine logic is dispersed in separate files. It may be refactured to have it in one place only. While doing this, namespace could be enhanced (clearification and cleanup). Note to self: Make use the state return values, don't set them separately.
  - Improve exception handling (for all the App's namespace calls). Currently, there's "only" expected (functional) exceptions; runtime exceptions should be handled gracefully aswell. Note to self: Introduce "RuntimeException"?
* AFTER solving the issues, I'd like to add localization (currently, there's only german, and it's manual work)
  - First step then would be to decide on which tool to use
  - Only after that start asking for volunteers to translate
* Create new screenshots, probably after most of the issues are solved since they impact the visuals.

## Open questions

* Shall the App NAME be localized?
  - Pro: Easier to read for native speakers (whereas I doubt that there are may admins using NC that can't speak English)
  - Con: The app is then no longer listed next to it's companion apps such as "Two-Factor TOTP" or "Two-Factor U2F"
* I adopted the login dialog style (no "Login button") to the challenge dialog. Shall there be a "Press Enter" hint? #289 stongly indicates that users do expect even a button…further discussion in that issue.

## Notes

* What is the ideal Screenshot / Thumbnail image size?
  - I deducted these sizes from the store by measuring how big images are displayed:
    - Screenshot: 855x479 px
    - Thumbnail: 357x200 px
    It seems to fit, but is it really not resized? (Needs verification, either by looking into HTML code or by visual pixel-comparison)
  - Yet I noticed that the screenshot is cropped when displayed in a Nextcloud instance's /settings/apps/installed/twofactor_email (and seems to have a different size there, too.

  So, rather reduce size a bit (is it stretched then, or just centered?)?