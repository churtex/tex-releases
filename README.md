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
### Download Tex Suite 1.1.0

| System | File | Fingerprint (SHA-256) |
|---|---|---|
| Ubuntu, Linux Mint, Debian | [tex-suite_1.1.0-1_amd64.deb](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.1.0/tex-suite_1.1.0-1_amd64.deb) | `45c84033def1a9590ea84351faaff6b3036b613b770070d125c0481824bafb06` |
| Fedora, AlmaLinux, openSUSE | [tex-suite-1.1.0-1.x86_64.rpm](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.1.0/tex-suite-1.1.0-1.x86_64.rpm) | `94455160c6b00c3e824932a625211dd61cf8f4aa5d4db11e22121d0a93ffbb0c` |
| Any Linux | [tex-suite-1.1.0-linux-x86_64.tar.xz](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.1.0/tex-suite-1.1.0-linux-x86_64.tar.xz) | `8454c7971877c43b8f8dbc01d77b78070e78af97a96bc2abca7dd12858a75351` |

**Check your file before you open it**, whether you downloaded it or got it
from someone on a flash disk; no internet is needed once you have this page:

- Windows: `certutil -hashfile Churtex-Setup-1.1.0.msi SHA256`
- Linux: `sha256sum tex-suite_1.1.0-1_amd64.deb` (or the file you have)

The answer must be exactly the fingerprint above. If it differs, the file
was changed: delete it. Each file also has a `.sig` signature beside it and a
line in [SHA256SUMS](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.1.0/SHA256SUMS), signed with Churtex's release key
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
