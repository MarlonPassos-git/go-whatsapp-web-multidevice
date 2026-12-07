# Changelog

This changelog covers releases of the MarlonPassos-git fork and follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Tags use the upstream
GoWA version followed by a fork revision, for example `v9.12.0-fork.1`.

## [Unreleased]

## [9.12.0-fork.1] - 2026-12-06

### Added

- Send one header image with text and multiple URL buttons through
  `POST /send/interactive` or the `whatsapp_send` MCP tool. See the
  [request example](docs/interactive-messages.md#header-image-with-url-buttons). [#1](https://github.com/MarlonPassos-git/go-whatsapp-web-multidevice/pull/1)
- Install the Linux amd64 container from GitHub Packages with
  `docker pull ghcr.io/marlonpassos-git/go-whatsapp-web-multidevice:v9.12.0-fork.1`.

[Unreleased]: https://github.com/MarlonPassos-git/go-whatsapp-web-multidevice/compare/v9.12.0-fork.1...main
[9.12.0-fork.1]: https://github.com/MarlonPassos-git/go-whatsapp-web-multidevice/releases/tag/v9.12.0-fork.1
