# gatus for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for gatus 5.38.0,
packaged unmodified from the official upstream Docker image.
Official site: https://gatus.io/
Help / documentation: https://gatus.io/
Source repository: https://github.com/fe2131-art/tos-gatus
Publisher: fe2131-art

## Package contents

The submitted package (`gatus-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `gatus-fe2131art.lang`, `gatus-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-gatus#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-gatus (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Gatus contacts only the endpoints listed in its configuration (the shipped configuration monitors the upstream demo endpoints) and any alerting providers the user configures; it sends no analytics or telemetry. Root-start exemption: the official image is built FROM scratch with no non-root user defined, so the single static binary can only run as root; the package mounts no volumes and writes no files. Healthcheck exemption: the scratch image ships no shell or probe tool and the binary has no probe mode; service start is verified by the live boot check instead.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Gatus contacts only the endpoints listed in its configuration (the shipped configuration monitors the upstream demo endpoints) and any alerting providers the user configures; it sends no analytics or telemetry.
