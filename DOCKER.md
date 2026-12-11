# Docker

Multi-arch images (`linux/amd64`, `linux/arm64`) are published to
`ghcr.io/cramt/m365-copilot-proxy`.

## Variants

- `latest`: full image, includes Chromium for automated email + password + TOTP sign-in.
- `slim`: browserless image for deployments using an existing MSAL token cache or an external Selenium Grid.

The slim image omits Chromium and its OS dependencies. It cannot perform the built-in
Playwright browser login. Use the full image if the proxy must perform automated
credential-based sign-in itself.

## Run

```sh
mkdir -p ~/.config/opencode-m365
# create secrets.json as described under "Configure credentials" in the README

docker run --rm --init -p 127.0.0.1:4141:4141 \
  --user "$(id -u):$(id -g)" \
  -v "$HOME/.config/opencode-m365:/home/nitro/.config/opencode-m365" \
  ghcr.io/cramt/m365-copilot-proxy:latest
```

For the browserless variant, replace `:latest` with `:slim`. Mount a valid
`msal-cache.json` or configure an external Selenium Grid with
`M365_BROWSER_PROVIDER=selenium` and `M365_SELENIUM_URL`.

Point any OpenAI-compatible client at `http://localhost:4141/v1`.

## Sign-in

The full image ships Chromium for automated (email + password + TOTP) sign-in
using `secrets.json`. There is no display, so interactive approval does not work
inside the container. For push-only MFA or FIDO2, sign in on a desktop first and
mount the resulting `msal-cache.json`.

## Network exposure

Anyone who can reach the port spends your M365 account. The example publishes it
on loopback only. To expose it further, set `M365_PROXY_KEY`.

## Tags

- `latest`: newest full build from the default branch
- `nightly`, `YYYYMMDD`: scheduled full builds (02:00 UTC)
- `sha-<commit>`: a specific full image commit
- `slim`: newest browserless build
- `slim-sha-<commit>`: a specific browserless image commit
