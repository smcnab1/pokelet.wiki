# Verify a Pokelet download

Download Pokelet only from [official GitHub Releases](https://github.com/smcnab1/pokelet/releases). The release page is the authority for the current filename, checksum and signing status.

## SHA-256 checksum

If the release includes a `.sha256` file:

1. Download the installer and matching `.sha256` file to the same folder.
2. Open Terminal and navigate to that folder, for example `cd "$HOME/Downloads"`.
3. Run `shasum -a 256 -c 'EXACT-INSTALLER-FILENAME.dmg.sha256'`, replacing the example with the actual checksum filename from the release.
4. Continue only if the output reports `OK`. Otherwise, stop and download the files again.

## Minisign signature

Where a release provides a matching `.minisig` signature:

1. Install [Minisign](https://jedisct1.github.io/minisign/) using a trusted installation method.
2. Obtain Pokelet's [published public key](https://github.com/smcnab1/pokelet/blob/main/security/pokelet-minisign.pub) and verify that you trust the source of that key.
3. Download the installer and its `.minisig` file from the same release.
4. Run `minisign -Vm 'EXACT-INSTALLER-FILENAME.dmg' -p pokelet-minisign.pub` in the folder containing the files and the downloaded public key.
5. Continue only if signature verification succeeds.

A checksum confirms the bytes match the listed digest; it does **not** independently authenticate the publisher. Minisign establishes a signature match only when you have an authentic, trusted public key. Apple code signing and notarisation are separate processes. Not every historical release necessarily has the same verification assets.

For detailed instructions and release-specific limitations, see the [repository verification guide](https://github.com/smcnab1/pokelet/blob/main/docs/VERIFYING_RELEASES.md) and [Installation](https://github.com/smcnab1/pokelet/wiki/Installation).
