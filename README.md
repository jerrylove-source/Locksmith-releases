# Locksmith releases

Installers for Locksmith, which hands your apps (Sync, Cascade) narrow Backblaze B2 keys, each one
approved by you, and the update feed that installed copies read. This repository holds releases
only; there is no source here.

To install, download `Locksmith-<version>-x64.msi` from the newest release and run it. It installs
for you alone, with no administrator rights. Once installed, Locksmith checks for new versions
itself and installs them in place (Settings → Updates).

Each release's `latest.json` is signed with Locksmith's release key, and installed copies refuse
any update that isn't. The installer itself isn't code-signed, so the first time Windows may say
"Windows protected your PC": choose More info → Run anyway.
