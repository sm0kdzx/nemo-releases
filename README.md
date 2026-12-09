# nemo-releases

Release files for the project. Binaries only; no source code is kept here.

## Files

| File | What it is |
|---|---|
| `nemod` | the node |
| `nemo-genesis` | genesis block tool |
| `nemo-stratum` | stratum adapter for the pool and miners |
| `nemo-wallet` | wallet (Linux) |
| `nemo-wallet.exe` | wallet for 64-bit Windows (not signed with a Windows code-signing certificate, so Windows SmartScreen warns; compare its hash first) |
| `nemo-bridge` | bridge worker |
| `nemo-checker` | automatic checker signer |
| `nemo-proof` | proof page server |
| `nemo-watch` | bridge deposit watcher |
| `nemo-api` | bridge API |
| `nemo-pool` | mining pool |
| `SHA256SUMS` | sha256 of the eleven binaries |
| `SHA256SUMS.sig` | SSH signature of `SHA256SUMS` |
| `allowed_signers` | the public key that signs releases |
| `MANIFEST` | toolchain and package versions used for the Linux build |
| `MANIFEST-windows` | toolchain and package versions used for the Windows build |
| `SOURCE` | commit and tree ids the binaries were built from |

All binaries are Linux x86_64 except `nemo-wallet.exe`, which is Windows x86_64.

## Verify

Download every file of the release into one directory, then:

```sh
ssh-keygen -Y verify -f allowed_signers -I luis -n nemo-release \
  -s SHA256SUMS.sig < SHA256SUMS
sha256sum -c SHA256SUMS
```

The first command must print `Good "nemo-release" signature for luis`. The second must report `OK` for every file you downloaded (add `--ignore-missing` if you downloaded only some of them).

Signer: Luis. Key fingerprint:

```
SHA256:GzaB04ZbAFPgyImHo9GyvN72dads3yf21n7Xw6IOPqg
```

Check that `ssh-keygen -lf allowed_signers` shows this fingerprint.
