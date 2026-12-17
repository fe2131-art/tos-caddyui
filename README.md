# caddyui for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for caddyui 2.78.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/X4Applegate/caddyui
Help / documentation: https://github.com/X4Applegate/caddyui
Source repository: https://github.com/fe2131-art/tos-caddyui
Publisher: fe2131-art

## Package contents

The submitted package (`caddyui-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `caddyui-fe2131art.lang`, `caddyui-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-caddyui#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-caddyui (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: CaddyUI talks to the Caddy admin API of a server you supply yourself (the default is http://caddy:2019); no Caddy server is bundled in this package, and the server address, credentials and traffic stay between your NAS and that server. The app checks for a newer upstream release by querying the Docker Hub tags API (hub.docker.com) when the Operations dashboard is viewed (cached 1 hour). Signed-in pages load the Tailwind runtime from the public CDN (cdn.tailwindcss.com) in your browser; the sign-in and setup pages do not. Optional OIDC sign-in, SMTP notifications, webhooks, DNS-provider APIs for ACME DNS-01 and Turnstile CAPTCHA verification are not configured and stay off unless an administrator configures them. There is no telemetry. Accounts, settings and proxy configuration stay in the app data folder on this NAS. Plain HTTP, trusted LAN only, never expose it to the internet. Healthcheck exemption: the scratch image ships no shell or probe tool and the binary has no probe mode; service start is verified by the live boot check instead.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: CaddyUI talks to the Caddy admin API of a server you supply yourself (the default is http://caddy:2019); no Caddy server is bundled in this package, and the server address, credentials and traffic stay between your NAS and that server. The app checks for a newer upstream release by querying the Docker Hub tags API (hub.docker.com) when the Operations dashboard is viewed (cached 1 hour). Signed-in pages load the Tailwind runtime from the public CDN (cdn.tailwindcss.com) in your browser; the sign-in and setup pages do not. Optional OIDC sign-in, SMTP notifications, webhooks, DNS-provider APIs for ACME DNS-01 and Turnstile CAPTCHA verification are not configured and stay off unless an administrator configures them. There is no telemetry. Accounts, settings and proxy configuration stay in the app data folder on this NAS. Plain HTTP, trusted LAN only, never expose it to the internet.
