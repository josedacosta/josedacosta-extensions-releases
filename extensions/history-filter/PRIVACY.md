# Privacy

History Filter processes selected browser data on your device so you can keep chosen pages and related traces out of your browser history. The developer does not receive your browsing data.

| Data                                   | Why it is read                                                     | Where it goes                                                                                |
| -------------------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| Address and title of visited pages     | To find the pages you asked to remove                              | Nowhere: checked in memory, never stored by the extension                                    |
| Related Google search address          | To erase an exact site-name search after opening a filtered site   | Held only in worker memory until the next navigation or tab closure                          |
| Previous page and link destination     | To identify the first linked visit from a filtered site            | Held only in worker memory until the next navigation or tab closure                          |
| Your presets, rules and settings       | To apply them                                                      | Stored on this device (`storage.local`), never synced                                        |
| Number of address removal operations   | To show the total in the popup and each tab's count on the icon    | The total stays until reset; tab counts clear when their tabs close; no address list is kept |
| Addresses of closed tabs and downloads | To remove the ones you filter                                      | Nowhere: checked in memory                                                                   |
| Filtered sites open in a tab           | To erase their cookies once the tab is closed, if you asked for it | A private file on this device, cleared after cleanup or when site-data cleanup is disabled   |
| The file you export                    | To move your presets and rules                                     | Where you save it. It names what you filter, so keep it safe                                 |

## Permissions

| Permission                | Use                                                                                                          |
| ------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `history`                 | Receive visits, search past entries, delete matching ones                                                    |
| `tabs`                    | Read the address and title of a tab, because a title is known only after the visit                           |
| `webNavigation`           | Distinguish a clicked link from an address typed after a filtered site, without reading page contents        |
| `storage`                 | Keep your configuration on the device                                                                        |
| `alarms`, `notifications` | Daily update check and its message                                                                           |
| `sessions`                | Remove filtered pages from the recently closed tabs                                                          |
| `browsingData` (optional) | Erase cookies and data of filtered sites. Asked when you turn the switch on, given back when you turn it off |
| `downloads` (optional)    | Remove downloads of filtered sites from the list. Same conditions                                            |

The extension reads page addresses and titles through browser APIs. It does not run scripts on the websites you visit. When you enable site data cleanup, it asks the browser to erase data for eligible sites without reading the contents of their cookies or storage. When you enable download cleanup, it reads download addresses and status to find matching entries. The downloaded files remain on your device.

## Network

The Chrome Web Store build makes no requests to external servers. Chrome handles installation and updates.

The standalone build can check for updates by requesting a public version file from GitHub up to once a day. That request contains no browsing data, account identifier, or configuration. GitHub receives the connection IP address. Turn off “Check for updates” to stop this request.

## Chrome Web Store Limited Use

History Filter uses browser data only to provide its history and trace filtering features. Its use of information received from Google APIs complies with the Chrome Web Store User Data Policy, including its Limited Use requirements. The developer does not sell this data, use it for advertising or credit decisions, or transfer it to third parties.

## Limits

The extension does not erase records kept by your Google account, employer, or network, the downloaded files themselves, or logs outside the browser. People who can access your browser profile can read your settings. An exported backup remains wherever you saved it.

Contact: contact@josedacosta.info
