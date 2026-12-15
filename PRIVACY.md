# New Tab: Custom URL privacy policy

## What the extension saves

The extension uses browser storage to remember your chosen address, typing preference, theme, background setting and color, and sync preference. It has no ads, analytics or tracking. The developer does not collect or sell your settings.

## Sync and local storage

Settings are saved locally. If you turn on sync, the browser may copy **the full saved address, including any query string or file path**, and the other settings to your browser profile and other devices. A new installation can pick up settings already synced to the profile. Avoid addresses containing access tokens or other private information. Version 1.1 rejects addresses with an embedded username or password.

In version 1.1 of the Chrome extension, turning sync off and saving removes the synced copy and keeps the settings on this device. After confirmation, **Reset all** removes the six settings from local and sync storage.

## Destinations and file access

Chrome visits your chosen address when you open a new tab. That destination can receive ordinary browser requests. The extension does not inject scripts into websites, read your history or send the address to the developer. Its own pages load packaged assets and make no background network requests.

Chrome uses the `file:///*` permission to make **Allow access to file URLs** available. The extension checks this setting before opening a selected local file. It does not read or upload file contents. Sync can include the saved file path as described above.

The browser controls which new-tab pages, local files and sync options an extension can use. A build without local-file access cannot open a saved file. A build using only local storage does not copy settings through browser sync.

## Optional feedback after removal

The Chrome Web Store build registers a feedback page when Chrome installs or updates the extension and when the browser starts. Registration does not open the page. If the browser opens [the feedback form](https://molodchyk.com/extensions/uninstall/) after removal, the website receives an ordinary page request. The page reads the product identifier, distribution source, extension version and browser interface language from the URL fragment. That fragment contains no saved destination, file path or other user settings.

You can close the page without answering. If you send the form, Formspree processes the product, source, version, language, your selected reason and any comments, feature request or reply address you enter for the developer. Please leave private information out of your feedback.

These feedback details apply to the Chrome Web Store package even if you install it in another compatible browser. Browser-specific packages without this registration do not open a feedback page after removal.
