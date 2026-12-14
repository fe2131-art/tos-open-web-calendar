# open-web-calendar for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for open-web-calendar 1.51,
packaged unmodified from the official upstream Docker image.
Official site: https://open-web-calendar.quelltext.eu/
Help / documentation: https://github.com/niccokunzmann/open-web-calendar
Source repository: https://github.com/fe2131-art/tos-open-web-calendar
Publisher: fe2131-art

## Package contents

The submitted package (`openwebcalendar-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `openwebcalendar-fe2131art.lang`, `openwebcalendar-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-open-web-calendar#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-open-web-calendar (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no update checks. The server fetches calendar files only from the URLs a visitor enters (ICS, CalDAV or specification URLs, including addresses on your local network), and caches what it fetched in the app data folder on this NAS for up to 10 minutes by default; it contacts no other service and sends nothing anywhere else. There is no login: anyone who can reach port 19198 can view calendars and can ask this server to fetch internal addresses, so keep port 19198 on a trusted LAN only and never expose it directly to the internet. The connection is plain HTTP. Calendar URLs inside share links are encrypted with a random key generated on first start into cache/.secrets/owc-encryption-key.txt in the app data folder (mode 600, never printed to the log); there is no default key. This package is not affiliated with or endorsed by the Open Web Calendar project (Nicco Kunzmann).

## Licence

Upstream licence: GPL-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no update checks. The server fetches calendar files only from the URLs a visitor enters (ICS, CalDAV or specification URLs, including addresses on your local network), and caches what it fetched in the app data folder on this NAS for up to 10 minutes by default; it contacts no other service and sends nothing anywhere else. There is no login: anyone who can reach port 19198 can view calendars and can ask this server to fetch internal addresses, so keep port 19198 on a trusted LAN only and never expose it directly to the internet. The connection is plain HTTP. Calendar URLs inside share links are encrypted with a random key generated on first start into cache/.secrets/owc-encryption-key.txt in the app data folder (mode 600, never printed to the log); there is no default key. This package is not affiliated with or endorsed by the Open Web Calendar project (Nicco Kunzmann).
