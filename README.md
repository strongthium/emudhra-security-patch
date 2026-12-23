<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

# emudhra-security-patch

[![Build and release](https://github.com/strongthium/emudhra-security-patch/actions/workflows/release.yml/badge.svg?branch=deploy)](https://github.com/strongthium/emudhra-security-patch/actions/workflows/release.yml)
[![Latest release](https://img.shields.io/github/v/release/strongthium/emudhra-security-patch?label=release)](https://github.com/strongthium/emudhra-security-patch/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

`emudhra-patch` finds eMudhra's G3B and G3C intermediate CA certificates in a computer's trust stores, along with
the roots that issued them, and distrusts them. It runs on Windows and Linux and is one file with no runtime to
install. The certificates it looks for are in [`badcerts.txt`](badcerts.txt), a text file you can edit.

**[The manual](docs/README.md)** goes through every command, with what each part does and how to use it.

## What it distrusts

| Certificate | Kind |
|---|---|
| EM EV / OV / DV TLS CA – G3B (eMudhra BV) | TLS intermediates |
| EM EV / OV / DV TLS CA – G3C (eMudhra Inc) | TLS intermediates |
| EM OV CS CA – G3B (eMudhra BV), EM OV CS CA – G3C (eMudhra Inc) | code signing intermediates |
| emSign Root TLS CA - G3, self-signed and cross-signed | the root of the six TLS intermediates |
| emSign Root CS CA - G3, self-signed and cross-signed | the root of the two code signing intermediates |
| emSign ECC Root CA - G3 | the root that cross-signed both, and the one Windows, Mozilla, Apple and the Linux distributions trust |

Distrusting **emSign ECC Root CA - G3** distrusts everything eMudhra issued under it, not only the certificates
above. To keep it, put `#` in front of its line in `badcerts.txt`.

It also distrusts any certificate it finds that has the same key as one on the list (another issue or
cross-signature of the same CA), and the certificates that issued those, up to the root.

## Using it

Download the build for your system from [Releases](../../releases), unpack it, and run:

```
emudhra-patch scan       # where each certificate is; changes nothing
emudhra-patch revoke     # distrusts them (as administrator on Windows, root on Linux)
emudhra-patch restore    # undoes revoke from the backup it made
emudhra-patch about      # who makes this, and whether there's a newer version
emudhra-patch update     # installs the newer version and its list: it asks first
```

`scan` exits with 2 when something on the list is still trusted, so a script or a monitoring check can use it.
`revoke --yes` runs without asking. `--list <file>` uses another list; the PEMs are read from `certs/` beside it.
On Windows, `--current-user` changes only your own certificate stores and needs no administrator.

`about` and `update` ask `api.github.com` for the latest version, and nothing else ever connects to anything. `update`
downloads the release for this system, checks it against the release's `SHA256SUMS`, and replaces the program, and
`badcerts.txt` and `certs/` when they're beside it. A list that was edited is kept as `badcerts.txt.old`. Nothing it
distrusted is touched: run `scan` afterwards to see the new list against this computer. The checksums come with the
release, so they catch a damaged download, not a tampered release. `update --yes` runs without asking.

### On Windows

Each certificate is removed from every store that trusts it: Root, AuthRoot, CA, TrustedPublisher, TrustedPeople
and My, for the machine and for the current user. All of the listed certificates are then added to the machine's
**Disallowed** store, which Windows checks before any other store. That holds even for a root this computer doesn't
have yet: Windows Update fetches trusted roots only when they're first needed, and once a root is in Disallowed
Windows won't trust it after it arrives.

Removing a root from the current user's Root store makes Windows ask for confirmation. Answer yes.

### On Linux

It needs OpenSSL 3 (`libssl.so.3`), as .NET does. Fedora 45 and later, and Arch Linux, come with OpenSSL 4, which .NET
can't use yet, so install OpenSSL 3 beside it first: `sudo dnf install openssl3-libs` on Fedora,
`sudo pacman -S openssl-3` on Arch. Without it, the program says so and stops.

| Distribution | What changes |
|---|---|
| Debian, Ubuntu | the root is deselected in `/etc/ca-certificates.conf` (a `!` in front of it), then `update-ca-certificates` |
| Fedora, RHEL, Arch, openSUSE | every listed certificate goes into the p11-kit blocklist (`/etc/pki/ca-trust/source/blocklist`, `/etc/ca-certificates/trust-source/blocklist`, `/etc/pki/trust/blacklist`), then `update-ca-trust` |
| all of them | a listed certificate in the machine's own anchors (`/usr/local/share/ca-certificates`, `.../source/anchors`) is taken out of its file |

### What it doesn't touch

These keep their own lists of roots:

- Firefox and Thunderbird, unless they use the system's roots (`security.enterprise_roots.enabled` on Windows)
- Java's `cacerts`, unless it's built from the system's (Debian, Fedora and Arch do that)
- Linux NSS databases (`~/.pki/nssdb`)
- Docker images and other containers, which have trust stores of their own

### The backup

`revoke` keeps a copy of everything it removes or changes, plus `manifest.txt`, a list of each change. `restore`
undoes the changes, last one first. The backup is in `%ProgramData%\Strongthium\emudhra-security-patch`
(`%LocalAppData%\...` with `--current-user`) on Windows and in `/var/lib/emudhra-security-patch` on Linux.

## Changing the list

Each line of `badcerts.txt` is one certificate, with its fields separated by tabs:

```
Name	Kind	Reference	Serial	SHA-256 fingerprint
```

Certificates are matched by their SHA-256 fingerprint. Put a certificate's PEM in `certs/<SHA-256>.pem` and it is
distrusted on computers that don't have it yet. Without a PEM, it's only removed where it's found. `emudhra-patch`
checks that each PEM matches its fingerprint and serial.

## Building

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```
dotnet build src/EmudhraPatch
dotnet publish src/EmudhraPatch -c Release -r win-x64 -o out     # or linux-x64, win-arm64, linux-arm64
```

`master` holds the source. A push to `deploy` (a merge into it counts) runs
[`.github/workflows/release.yml`](.github/workflows/release.yml), which:

1. builds the four platforms;
2. tests revoke and restore on Ubuntu, Fedora, Arch and Windows ([`tests/`](tests));
3. publishes a release with the files and their `SHA256SUMS`.

## Strongthium open-source tools

The other free, MIT-licensed tools from Strongthium Labs, each built by GitHub Actions from its source at [github.com/strongthium](https://github.com/strongthium):

<table>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/cd-keeper"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/cd.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/cd.svg" width="48" height="48" alt="Strongthium CD Keeper icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/cd-keeper"><b>Strongthium CD Keeper</b></a><br>
      <sub><b>CD ripper for Windows.</b> Audio CDs backed up to FLAC one after another, checked against CTDB and tagged from your own Music ID.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/folder-size"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/treemap.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/treemap.svg" width="48" height="48" alt="Strongthium Folder Size icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/folder-size"><b>Strongthium Folder Size</b></a><br>
      <sub><b>Fast disk space analyzer for Windows.</b> Every folder added up, largest first, as a tree, a treemap, the largest files and the space by type.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/health-reminder"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/pill.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/pill.svg" width="48" height="48" alt="Strongthium Health Reminder icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/health-reminder"><b>Strongthium Health Reminder</b></a><br>
      <sub><b>Medication reminder, pill identifier and meal planner for Windows.</b> Insistent reminders of pills, meals and water, with a picture of the very pill to take.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/host-dossier"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/dossier.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/dossier.svg" width="48" height="48" alt="Strongthium Host Dossier icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/host-dossier"><b>Strongthium Host Dossier</b></a><br>
      <sub><b>Domain and IP lookup tool for Windows and Linux.</b> WHOIS, DNS, TLS, open ports and every mail record of a domain or an address, in one report.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/music-id"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/music.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/music.svg" width="48" height="48" alt="Strongthium Music ID icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/music-id"><b>Strongthium Music ID</b></a><br>
      <sub><b>Song identification server for Linux and Windows.</b> A song found by its fingerprint or its names, from MusicBrainz and AcoustID data kept on your own machine.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/outbound-watch"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/outbound.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/outbound.svg" width="48" height="48" alt="Strongthium Outbound Watch icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/outbound-watch"><b>Strongthium Outbound Watch</b></a><br>
      <sub><b>Outbound connection monitor for Windows.</b> Where every program on your PC connects to, live and as history, and a warning when one goes somewhere new.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/paste-file"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/clipboard.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/clipboard.svg" width="48" height="48" alt="Strongthium Paste File icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/paste-file"><b>Strongthium Paste File</b></a><br>
      <sub><b>Paste clipboard content as files, for Windows.</b> A copied picture, Excel cells or text, pasted or dragged into a folder as a new file, ready to be named.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/raw-convert"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/camera.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/camera.svg" width="48" height="48" alt="Strongthium RAW Convert icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/raw-convert"><b>Strongthium RAW Convert</b></a><br>
      <sub><b>Batch CR2 to PNG and TIFF converter for Windows.</b> Folders of Canon RAW photos made lossless PNG or TIFF at full size, with the date, camera and GPS kept.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/video-dispatch"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/video.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/video.svg" width="48" height="48" alt="Strongthium Video Dispatch icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/video-dispatch"><b>Strongthium Video Dispatch</b></a><br>
      <sub><b>TikTok and YouTube uploader and video editor for Windows.</b> One video queued to TikTok, YouTube and Shorts, cut and trimmed with Windows' own tools.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/webdav-server"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/webdav.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/webdav.svg" width="48" height="48" alt="Strongthium WebDAV Server icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/webdav-server"><b>Strongthium WebDAV Server</b></a><br>
      <sub><b>Self-hosted WebDAV server for Linux and Windows.</b> Files by user or by path, Nextcloud-compatible, with bans and IP, ASN and country whitelists.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/which-windows"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/usb.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/usb.svg" width="48" height="48" alt="Strongthium Which Windows icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/which-windows"><b>Strongthium Which Windows</b></a><br>
      <sub><b>Windows installer USB and ISO version checker, for Windows.</b> Which Windows a setup USB drive or ISO installs: every edition, with its version, build and date.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://github.com/strongthium/word-link"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/link.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/link.svg" width="48" height="48" alt="Strongthium Word Link icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://github.com/strongthium/word-link"><b>Strongthium Word Link</b></a><br>
      <sub><b>Clue finder for word-association party games, for Windows.</b> The board by colour in, a one-word clue out: the word that links the most of yours and keeps clear of the rest.</sub>
    </td>
  </tr>
</table>

## More from Strongthium

Strongthium Labs also makes software for running your own servers and Windows PCs, for talking to your customers, for billing your hours, and for playing the music you own, at [strongthium.com](https://strongthium.com):

<table>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/linux-server-firewall"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/guard.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/guard.svg" width="48" height="48" alt="Strongthium Guard icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/linux-server-firewall"><b>Strongthium Guard</b></a><br>
      <sub><b>Linux server firewall.</b> Locks down your Linux servers, reads their logs and shuts out whoever attacks them, within seconds.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/self-hosted-mail-server"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/mail.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/mail.svg" width="48" height="48" alt="Strongthium Mail icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/self-hosted-mail-server"><b>Strongthium Mail</b></a><br>
      <sub><b>Self-hosted mail server for Linux and Windows.</b> Receives, checks and sends your mail, and tells you exactly why it refused what it refused.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/self-hosted-live-chat"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/chat.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/chat.svg" width="48" height="48" alt="Strongthium Chat icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/self-hosted-live-chat"><b>Strongthium Chat</b></a><br>
      <sub><b>Self-hosted live chat for Linux and Windows.</b> A chat on your websites and text messages in one inbox, answered from Windows or a browser.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/windows-ssh-client"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/remote.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/remote.svg" width="48" height="48" alt="Strongthium Remote icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/windows-ssh-client"><b>Strongthium Remote</b></a><br>
      <sub><b>Windows SSH client.</b> SSH terminal, file manager, editor, server task manager, database client and remote desktop in tabs, in one program.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/twilio-sms-desktop-app"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/sms.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/sms.svg" width="48" height="48" alt="Strongthium SMS icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/twilio-sms-desktop-app"><b>Strongthium SMS</b></a><br>
      <sub><b>Twilio text messages for Windows.</b> Sends and receives your own Twilio account's texts from Windows, and blocks senders by number or by country.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/time-tracking-invoicing-software"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/work.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/work.svg" width="48" height="48" alt="Strongthium Work icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/time-tracking-invoicing-software"><b>Strongthium Work</b></a><br>
      <sub><b>Time tracking and invoicing for Windows.</b> Logs the hours you work for each client, and turns them into invoices e-mailed as PDF, alone or with a team.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/windows-registry-editor"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/registry.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/registry.svg" width="48" height="48" alt="Strongthium Registry icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/windows-registry-editor"><b>Strongthium Registry</b></a><br>
      <sub><b>Windows registry editor.</b> Shows what each key and value means, finds any key in seconds, and backs up every change before it's made.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/cfml-server"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/dotcf.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/dotcf.svg" width="48" height="48" alt="Strongthium DotCF icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/cfml-server"><b>Strongthium DotCF</b></a><br>
      <sub><b>CFML server for Windows and Linux.</b> Runs applications written for Adobe ColdFusion and Lucee on .NET, web server and all, in one program.</sub>
    </td>
  </tr>
  <tr>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/self-hosted-music-server"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/music-server.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/music-server.svg" width="48" height="48" alt="Strongthium Music icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/self-hosted-music-server"><b>Strongthium Music</b></a><br>
      <sub><b>Self-hosted music server for Windows and Linux.</b> Streams the songs you own to any browser, with karaoke, radios, podcasts and a studio to make your own.</sub>
    </td>
    <td width="64" align="center" valign="top">
      <a href="https://strongthium.com/video-conferencing-dial-up-modem"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/dark/convey.svg"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/icons/light/convey.svg" width="48" height="48" alt="Strongthium Convey icon"></picture></a>
    </td>
    <td valign="top">
      <a href="https://strongthium.com/video-conferencing-dial-up-modem"><b>Strongthium Convey</b></a><br>
      <sub><b>Video conferencing for Windows.</b> Video, sound and text chat between Windows PCs, over the Internet, a dial-up modem or a cable.</sub>
    </td>
  </tr>
</table>

## License

MIT, see [LICENSE](LICENSE).
