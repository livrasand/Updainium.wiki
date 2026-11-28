# Managing Applications

This page covers the actions you can take on an app after you have added it: editing its settings, rechecking its release, removing it from your library, and running actions on several apps at once.

## Edit an app

Open the app and click the pencil icon, labeled **Edit app**. The form has the same fields as the add form (see [Adding Applications](Adding-Applications)), plus settings that control which releases Updainium reports as updates:

- **Update channel.** **Stable** ignores pre-release versions. Updainium treats a version as a pre-release if its text contains a word such as `alpha`, `beta`, `rc`, `preview`, or `nightly`, or contains a hyphen. Choose **Pre-release** to include those versions.
- **Skipped version.** A version you do not want to be reported as an update. Updainium stops offering that version. Newer versions are still reported.
- **Ignore for (days).** Stops update reports for this app for the number of days you enter.
- **Ignore indefinitely.** Stops update reports for this app until you turn the setting off.

Click **Save changes** to apply your edits.

## Recheck a release

To check one app again, open it and click **Check release again**, or the refresh icon. Use it after you fix a source URL or when you expect a new release that Updainium has not seen yet. To check all apps, use **Check for updates** in the library.

## Remove an app from your library

Click the trash icon on the app's detail view, labeled **Remove app**, and confirm. This removes the app from your catalog. Updainium does not uninstall the app from your device.

## Uninstall an app

The **Uninstall** button removes the app from your device. It is available for apps Updainium can identify on your device, such as macOS apps, Windows apps with an uninstall entry, and Linux deb or rpm packages. Updainium always asks you to confirm before uninstalling. Uninstalling does not remove the app from your library.

## Select several apps

To act on several apps:

1. Click the selection icon in the library's search bar. The icon shows how many apps are selected.
2. Click an app to add it to the selection or to remove it from it.
3. Use **Select all** to select every app in the list, or **Clear selection** to start over.
4. Click the **Actions** button to open the batch action sheet.

![The library in selection mode, with several apps selected and the Actions button visible](images/library-multiselect.png)
*Figure: selection mode, with apps selected and the Actions button at the bottom right.*

## Batch actions

The action sheet shows the actions that apply to the selected apps:

- **Delete.** Removes the selected apps from your catalog after you confirm. Like **Remove app**, this does not uninstall them.
- **Recheck release.** Checks the selected apps again.
- **Install or update.** Starts the install or update for each selected app that can be installed or updated. Apps that are already up to date, have no downloadable asset, or have failed checksum verification are skipped.
- **Pin to top** or **Unpin.** Pins the selected apps to the top of the list, or removes the pin.
- **Mark favorite** or **Remove favorite.** Adds or removes the favorite flag for the selected apps.

![The batch actions sheet listing Delete, Recheck release, Install or update, Pin to top, Unpin, and favorite actions](images/library-batch-actions.png)
*Figure: the batch actions sheet for five selected apps.*

When a batch action finishes, Updainium shows a short summary of how many apps succeeded, failed, or were skipped. Selection clears when the action completes.

Batch install and update run the same download and verification steps as a single update. See [Downloads and Verification](Downloads-and-Verification).
