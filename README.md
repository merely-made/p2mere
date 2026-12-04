# p2mere

p2mere is the merely-made fork of [p2panda](https://github.com/p2panda/p2panda):
p2panda's data types, sync, storage, discovery and group encryption, published
as `p2mere-*` crates for the Merely stack.

It follows upstream closely and carries the stack's own patches over it.
[UPSTREAM.md](UPSTREAM.md) records the upstream commit each release descends
from, every intake, and every patch with its reason. Library names are
unchanged (`p2panda_core`, `p2panda_sync`, ...), so code written against
p2panda builds against p2mere with only its manifest changed.

## Crates

| Crate | What it is |
| --- | --- |
| [`p2mere-core`](https://crates.io/crates/p2mere-core) | Extensible data types for secure, distributed exchange of data. |
| [`p2mere-sync`](https://crates.io/crates/p2mere-sync) | Local-first sync for append-only logs, and traits to build your own. |
| [`p2mere-store`](https://crates.io/crates/p2mere-store) | Store traits, with a SQLite implementation (on disk or in memory). |
| [`p2mere-stream`](https://crates.io/crates/p2mere-stream) | Processing for streams of operations before they reach the application. |
| [`p2mere-discovery`](https://crates.io/crates/p2mere-discovery) | Confidential topic and node discovery protocol. |
| [`p2mere-blobs`](https://crates.io/crates/p2mere-blobs) | Blob storage, retrieval and synchronisation. |
| [`p2mere-auth`](https://crates.io/crates/p2mere-auth) | Decentralised group management with per-member permissions. |
| [`p2mere-encryption`](https://crates.io/crates/p2mere-encryption) | Group data and message encryption with post-compromise security and optional forward secrecy. |
| [`p2mere-spaces`](https://crates.io/crates/p2mere-spaces) | Data encryption for multi-device groups. |

Since 0.13.0 the fork does not carry upstream's `p2panda-net` or the umbrella
`p2panda` crate. Their networking (address book, mDNS, discovery, gossip and log
sync) now lives in [Murm](https://github.com/merely-made/murm)'s
`murm-overlay`, on an iroh endpoint the host binds.

## Credit and licence

p2mere is p2panda's work, by the p2panda authors, with the merely-made patches
listed in [UPSTREAM.md](UPSTREAM.md). Licensed under either of the
[Apache License, Version 2.0](LICENSES/Apache-2.0.txt) or the
[MIT license](LICENSES/MIT.txt), at your option, as upstream is.

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion by you, as defined in the Apache-2.0 license, shall be dual
licensed as above, without any additional terms or conditions.

---

_p2panda has received funding from the European Union's Horizon 2020 research
and innovation programme within the framework of the NGI-POINTER Project funded
under grant agreement No 871528, NGI-ASSURE No 957073, NGI0-ENTRUST No 101069594
and NGI0-COMMONS No 101135429._
