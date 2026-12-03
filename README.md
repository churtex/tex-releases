# Tex releases

Downloads of the **Tex** apps by **Churtex**: offline-first, private by design.

Each app has its own releases here, tagged with its name and version
(for example `tex-suite-v0.41.0`). The apps check this page for updates
only when you allow them to.

## Tex Suite

Your films, music, books, files and private life in one app that works
without the internet: Media, Books, Pedia, Tools, Edu, Anivo and the Vault
(contacts, 2FA codes, passwords), always encrypted.

- Releases: tags `tex-suite-v*`
- Systems: Windows and Linux (Android coming)

<!-- downloads -->
### Download Tex Suite 1.2.0

| System | File | Fingerprint (SHA-256) |
|---|---|---|
| Windows 10 / 11 | [TexOne-Setup-1.2.0.msi](https://github.com/churtex/tex-releases/releases/download/tex-suite-v1.2.0/TexOne-Setup-1.2.0.msi) | `3dcce8a08c4ec302c57affdd8a78f579eb7e2ac42a380c52ccdb41aba7cfd8f7` |
| Ubuntu, Linux Mint, Debian | [tex-suite_1.2.0-1_amd64.deb](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.2.0/tex-suite_1.2.0-1_amd64.deb) | `d69580d2ff288874b0c2757ead0a6e2fb9f02f5c14a432b8948766df16cdc520` |
| Fedora, AlmaLinux, openSUSE | [tex-suite-1.2.0-1.x86_64.rpm](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.2.0/tex-suite-1.2.0-1.x86_64.rpm) | `5f557a5cfd087d530e48bc2a5cfe4e47d04032d85d411e8c84c7a9fd34717284` |
| Any Linux | [tex-suite-1.2.0-linux-x86_64.tar.xz](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.2.0/tex-suite-1.2.0-linux-x86_64.tar.xz) | `66679112cd5ceb198e4cc9167cd11456fbd56a4ba5cc47fe0f702889a15cb5ba` |

**Check your file before you open it**, whether you downloaded it or got it
from someone on a flash disk; no internet is needed once you have this page:

- Windows: `certutil -hashfile TexOne-Setup-1.2.0.msi SHA256`
- Linux: `sha256sum tex-suite_1.2.0-1_amd64.deb` (or the file you have)

The answer must be exactly the fingerprint above. If it differs, the file
was changed: delete it. Each file also has a `.sig` signature beside it and a
line in [SHA256SUMS](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.2.0/SHA256SUMS), signed with TexOne's release key
(its public key: `91bb465c0e903b6b5638682723e511ab7e83171aea40e2a358b424556c5b9e13`).
Once installed, Tex Suite checks its own signature at every start, and a
changed copy refuses to create a library. Windows may show "Windows
protected your PC" the first time: choose **More info → Run anyway** (the
installer is not yet signed with a Microsoft certificate).
<!-- /downloads -->

## More Tex apps

Coming.

---

Support: support@churtex.org · https://churtex.org
