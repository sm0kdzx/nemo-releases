# Third-party notices

The NEMO binaries (nemod and the other released programs) are built from a fork of Zebra by the Zcash Foundation, which is dual-licensed MIT OR Apache-2.0. LICENSE-MIT and LICENSE-APACHE are the Zebra licence texts and apply to the Zebra code in the binaries.

The binaries also statically include about 730 Rust crates. Almost all are MIT, Apache-2.0 or BSD/ISC/Zlib/Unicode/CC0 style licences, each of which asks that its notice travels with binaries; their texts and authors are in the crates' own repositories under the names and versions listed in the project's Cargo.lock.

Two crates, imbl and imbl-sized-chunks, are under MPL-2.0 and option-ext is under MPL-2.0; they are used unmodified, and their source is available from their upstream projects (crates.io). No GPL, AGPL or LGPL-only crate is included (r-efi is offered under MIT OR Apache-2.0 as well).
