# Login Screen

This feature changes the background of the supported GNOME Display Manager (GDM) login screen, not the normal desktop wallpaper.

## Compatibility check
Open **Login screen**. UGSP checks Ubuntu, GNOME, GDM, session and package compatibility. If the environment is unsupported, the application refuses the modification. The check itself installs nothing. Use **Check again** after a relevant system change.

## Change the background
1. Continue after a successful compatibility check.
2. Review the current/original background.
3. Drag a single JPG or PNG from your computer onto the page, or choose **Browse for image**. The image must be no larger than 16 MB and pass validation.
4. Review the prepared preview. Its proportions are based on the detected display; the actual login screen may use a different display arrangement.
5. Press **Save**, read the confirmation and authenticate through the system password prompt.
6. After success, note the backup path. Save your work and log out when ready to see the result.

UGSP backs up the configuration, prepares the new image and runs the required configuration generator with administrative authorisation. It does not restart GDM during the save operation. Failed transactions are designed to roll back; a failed rollback requires separate attention. Do not force changes on an unsupported configuration.

## Restoring a previous image
If you have the previous image, select it and save it again through the supported workflow. Keep the configuration backup for troubleshooting. Do not assume that the preview labelled Original background is a one-click system restore. If configuration recovery is needed, report the issue and keep the backup path; do not blindly overwrite GDM configuration.

---

[Back to Wiki Home](https://github.com/Odee1978/ugsp/wiki/Home)
