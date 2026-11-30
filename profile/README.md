<a href="https://github.com/hidetxt/hidetxt"><img src="https://raw.githubusercontent.com/hidetxt/.github/main/profile/hero.png" alt="HideTXT: one-time secrets the server can't read" width="100%"></a>

**HideTXT sends passwords, API keys and private notes as links that work once.** The note is encrypted in the browser and the key never reaches the server, so the server can't read it. Run your own copy from [hidetxt/hidetxt](https://github.com/hidetxt/hidetxt).

[![Source](https://img.shields.io/badge/Source-hidetxt%2Fhidetxt-161618?style=flat-square&logo=github)](https://github.com/hidetxt/hidetxt)
[![Release](https://img.shields.io/github/v/release/hidetxt/hidetxt?style=flat-square)](https://github.com/hidetxt/hidetxt/releases/latest)
[![Install](https://img.shields.io/badge/Install-one_command-2563eb?style=flat-square)](https://github.com/hidetxt/hidetxt#install)
[![License](https://img.shields.io/badge/License-AGPL--3.0-22c55e?style=flat-square)](https://github.com/hidetxt/hidetxt/blob/main/LICENSE)

| | |
|---|---|
| Encryption | AES-256-GCM in the browser, key only in the link's `#fragment` |
| After reading | the ciphertext is deleted from the server |
| Link previews | can't burn a note: reading takes a click |
| Self-hosting | one Go binary with SQLite, HTTPS built in |
| Tracking | none: no analytics, no third-party scripts |
| License | AGPL-3.0 |

Found a security issue? Report it privately from the [Security tab](https://github.com/hidetxt/hidetxt/security) of the repository.
