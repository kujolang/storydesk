# Runtime requirement

Install the [Kujo 1.11.0 release](https://github.com/kujolang/kujo/releases/tag/v1.11.0) for your platform and verify its checksum.
CI installs the same release on Linux, macOS and Windows.

    export KUJO_BIN=/absolute/path/to/kujo
    bash scripts/validate.sh

Use `kujo.exe` on Windows. The runtime upgrade does not migrate or rewrite
StoryDesk records, metadata, checkpoints, or databases. It supplies native
bounded directory enumeration, byte accounting and native database close; StoryDesk does not fall
back to an unbounded directory listing. Earlier StoryDesk commits retain their
original runtime requirement. Do not assume a version string alone proves the
required capability; use the pinned build and repository verification gate.

`db_close` releases native resources and invalidates every retained alias. Repeated
close remains successful. StoryDesk fixtures use that runtime contract directly;
no reference-clearing workaround is needed. A regression test keeps aliases alive,
checks use-after-close rejection, and deletes the SQLite file immediately. CI runs
this test on Linux, macOS and Windows. See the [upstream contract](https://github.com/kujolang/kujo/blob/82c79a67849d8b8c1ddf6998df3a64dea2c7aadc/docs/DATABASE_LIFECYCLE.md).
