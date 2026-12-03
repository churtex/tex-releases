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
### Download Tex Suite 1.2.1

| System | File | Fingerprint (SHA-256) |
|---|---|---|
| Windows 10 / 11 | [TexOne-Setup-1.2.1.msi](https://github.com/churtex/tex-releases/releases/download/tex-suite-v1.2.1/TexOne-Setup-1.2.1.msi) | `77bd20d46f809c58627ace8022a5d0b4972ba6afea4cd753d3a58a6f0cc6531d` |
| Ubuntu, Linux Mint, Debian | [tex-suite_1.2.1-1_amd64.deb](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.2.1/tex-suite_1.2.1-1_amd64.deb) | `06ebad1a0bd44117244891f6b0bb3c930e9cf07f683fb2424e9aa039620ca557` |
| Fedora, AlmaLinux, openSUSE | [tex-suite-1.2.1-1.x86_64.rpm](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.2.1/tex-suite-1.2.1-1.x86_64.rpm) | `402f966413eae72227058f38c96bbd1eff1db7b3943e30abb39f3672cf82742e` |
| Any Linux | [tex-suite-1.2.1-linux-x86_64.tar.xz](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.2.1/tex-suite-1.2.1-linux-x86_64.tar.xz) | `c2dbdda72cf83caa2ec1042a006aa0ef29b06894463e91c6dd7546712882fcb2` |

**Check your file before you open it**, whether you downloaded it or got it
from someone on a flash disk; no internet is needed once you have this page:

- Windows: `certutil -hashfile TexOne-Setup-1.2.1.msi SHA256`
- Linux: `sha256sum tex-suite_1.2.1-1_amd64.deb` (or the file you have)

The answer must be exactly the fingerprint above. If it differs, the file
was changed: delete it. Each file also has a `.sig` signature beside it and a
line in [SHA256SUMS](https://github.com/churtex/tex-releases/raw/main/tex-suite/1.2.1/SHA256SUMS), signed with TexOne's release key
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
