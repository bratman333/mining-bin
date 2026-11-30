# mining-bin

Static `xmrig` builds for the squatting payload in `ownminer/`.

| file | version | arch | sha256 |
| --- | --- | --- | --- |
| `bin/x86_64` | xmrig 6.27.0 | x86-64, static-pie | `d4eeeea12d4c0f2e9e5c1e5421c7993f2627af00521465c9ad942457e519888c` |

Provenance: the binary is the contents of
`https://github.com/xmrig/xmrig/releases/download/v6.27.0/xmrig-6.27.0-linux-static-x64.tar.gz`,
verified against the `SHA256SUMS` shipped inside that tarball.

There is no static aarch64 build upstream, so the payload does not fetch on
ARM — see `ownminer/OPERATION.md` §12.

Fetch pinned by commit, not by `main`, so the artefact cannot be swapped under
a victim:

    https://raw.githubusercontent.com/bratman333/mining-bin/<commit>/bin/x86_64
