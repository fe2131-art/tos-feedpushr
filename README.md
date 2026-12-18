# feedpushr for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for feedpushr 3.4.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/ncarlier/feedpushr
Help / documentation: https://github.com/ncarlier/feedpushr
Source repository: https://github.com/fe2131-art/tos-feedpushr
Publisher: fe2131-art

## Package contents

The submitted package (`feedpushr-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `feedpushr-fe2131art.lang`, `feedpushr-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-feedpushr#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-feedpushr (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the packaged default fetches only the RSS/Atom feeds you subscribe to, and delivers new articles to output destinations you configure (HTTP endpoint, SMTP server, or Readflow). The built-in feed search queries rsssearchhub.com only when you use the Explore search in the UI. WebSub is used only if you set a public URL. No telemetry, automatic update check, or error reporting is sent by default (Sentry is disabled unless you set a DSN). No personal data is sent to the developer or any third party. Outbound destinations are the feed hosts you subscribe to; no fixed region applies. The web UI has no login; anyone on the LAN can view and manage feeds, so use it on a trusted LAN only and never expose it to the internet. No Docker socket is mounted. This package is not affiliated with or endorsed by the Feedpushr project. Healthcheck exemption: the distroless image ships no shell or probe tool and the binary has no probe mode; service start is verified by the live boot check instead.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the packaged default fetches only the RSS/Atom feeds you subscribe to, and delivers new articles to output destinations you configure (HTTP endpoint, SMTP server, or Readflow). The built-in feed search queries rsssearchhub.com only when you use the Explore search in the UI. WebSub is used only if you set a public URL. No telemetry, automatic update check, or error reporting is sent by default (Sentry is disabled unless you set a DSN). No personal data is sent to the developer or any third party. Outbound destinations are the feed hosts you subscribe to; no fixed region applies. The web UI has no login; anyone on the LAN can view and manage feeds, so use it on a trusted LAN only and never expose it to the internet. No Docker socket is mounted. This package is not affiliated with or endorsed by the Feedpushr project.
