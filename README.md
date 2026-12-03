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
### Download Tex Suite 1.2.2

| System | File | Fingerprint (SHA-256) |
|---|---|---|
| Windows 10 / 11 | [TexOne-Setup-1.2.2.msi](https://github.com/churtex/tex-releases/releases/download/tex-suite-v1.2.2/TexOne-Setup-1.2.2.msi) | `0e45a424c8761a5ae5b675c66ec2e991d94a6a2b3fbffb2d390c2844dfca4c27` |
| Ubuntu, Linux Mint, Debian | [tex-suite_1.2.2-1_amd64.deb](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.2.2/tex-suite_1.2.2-1_amd64.deb) | `85d27b70d3ee1db2f49ca95dca81a9ea84ebbdb10d3817fe01fc1280fdb39710` |
| Fedora, AlmaLinux, openSUSE | [tex-suite-1.2.2-1.x86_64.rpm](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.2.2/tex-suite-1.2.2-1.x86_64.rpm) | `3b452cd4f135eebe907eddf49587f152adde7dd9535a225c828521e37940f548` |
| Any Linux | [tex-suite-1.2.2-linux-x86_64.tar.xz](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.2.2/tex-suite-1.2.2-linux-x86_64.tar.xz) | `553c7fb64c6774d3ed86bf592656c3f69f0e627b0b5699bded421dff46e71751` |

**Check your file before you open it**, whether you downloaded it or got it
from someone on a flash disk; no internet is needed once you have this page:

- Windows: `certutil -hashfile TexOne-Setup-1.2.2.msi SHA256`
- Linux: `sha256sum tex-suite_1.2.2-1_amd64.deb` (or the file you have)

The answer must be exactly the fingerprint above. If it differs, the file
was changed: delete it. Each file also has a `.sig` signature beside it and a
line in [SHA256SUMS](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.2.2/SHA256SUMS), signed with TexOne's release key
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
