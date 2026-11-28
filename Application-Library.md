# Application Library

The library is Updainium's main screen. It lists every app you track, shows the latest known version and its release date, and gives you the tools to search, filter, sort, and select apps.

![The Updainium library showing tracked apps with their latest versions and release dates](images/library-main.png)
*Figure: the main library view, with the search bar, selection, sort, and filter controls at the top and the Add button at the bottom right.*

## Layout

- **Top bar.** The **Check for updates** button rechecks all tracked apps. The settings button opens [Settings](Settings-and-Preferences).
- **Search bar.** Type to find apps by name. The icons on the right open selection mode, sorting, and filters.
- **App list.** Each row shows the app icon, its name, its source (for example `github.com/owner`), the latest version, and the release date.
- **Add button.** Opens the form for adding a new app. See [Adding Applications](Adding-Applications).

Select an app to open its detail view, where you can read release notes and start an update. See [Release Information](Release-Information) and [Downloads and Verification](Downloads-and-Verification).

## Filters

Open the filter icon to show or hide apps by status. The **Views** switch separates your apps into **All** and **Ignored**, where **Ignored** lists apps you have set to ignore updates. Each filter shows the number of matching apps:

- **Intel-only**
- **Discontinued**
- **Check failures**: apps whose last release check returned an error.
- **Favorites**
- **Recent**

![The library filter menu, showing the Views switch and the status filters with counts](images/library-filters.png)
*Figure: the views and filters menu, with a count for each status filter.*

For more specific filtering, the filter sheet accepts text for the app name, the author or organization, and the package identifier. It also has drop-down lists for the source and the category.

## Sorting

Open the sort icon to choose the field the list is ordered by:

- **Name**
- **Author**
- **Last updated**
- **Update status**
- **Pinned**

Choose **Ascending** or **Descending** for the order. Pinned apps are kept at the top of the list whichever field you choose. Your sort choice is saved and restored the next time you open Updainium.

![The library sort menu with the sort fields and the ascending and descending order options](images/library-sort.png)
*Figure: the sort menu, with the sort fields and the order switch.*

## Selecting multiple apps

Use selection mode to act on several apps at once. See [Managing Applications](Managing-Applications) for the batch actions and how to select apps.

## Tips

- Use **Recent** and **Update status** to find apps that changed recently.
- Use **Favorites** and **Pinned** to keep the apps you use most at the top of the list.
- If an app shows a check failure, open it and select **Check release again** after fixing the source.
