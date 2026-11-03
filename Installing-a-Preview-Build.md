# Installing a Preview Build

New versions are first published on the [Releases](https://github.com/molitar/update-scanner-reborn/releases) page, marked **Pre-release**, so they can be tested before they go to Mozilla. Once Mozilla has signed a version it appears on the add-on page and Firefox updates it by itself.

A preview build is **not signed by Mozilla yet**, so regular Firefox will not install it the normal way. You can still try it:

## Try it temporarily (works in every Firefox)

1. **Back up your pages first.** Click the toolbar button, open **Menu**, choose **Backup Pages** and save the file. (Update Scanner Reborn also keeps its own automatic backups in your bookmarks, but a file of your own is the safest.)
2. Download the `update_scanner_reborn-<version>.xpi` file from the Pre-release on the Releases page.
3. In Firefox open `about:debugging` and click **This Firefox** in the left column.
4. Click **Load Temporary Add-on...** and choose the downloaded `.xpi` file.
5. The add-on is now running. It stays loaded **until Firefox is restarted**; after a restart, load it again the same way (steps 3 and 4).

If you already have Update Scanner Reborn installed from the Add-ons site, the temporary copy uses the same add-on ID. If anything looks wrong afterwards, remove the temporary copy on the `about:debugging` page and restore your backup with **Restore Pages**.

## Install it permanently (Developer Edition or Nightly only)

Firefox Developer Edition and Nightly can run unsigned add-ons:

1. Open `about:config` and accept the warning.
2. Search for `xpinstall.signatures.required` and set it to `false`.
3. Open the Add-ons page (`about:addons`), click the gear icon and choose **Install Add-on From File...**, then pick the `.xpi`.

Regular Firefox and Firefox ESR ignore this setting.

## Tell me how it went

Please report a **bug** as an [issue](https://github.com/molitar/update-scanner-reborn/issues/new/choose), and share anything else (how it feels to use, questions, ideas for changes) in the [Discussions](https://github.com/molitar/update-scanner-reborn/discussions). It helps to include your Firefox version and the operating system.
