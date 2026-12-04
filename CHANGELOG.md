# Changelog

All notable changes to [anacrolix/fuse](https://github.com/anacrolix/fuse) are documented in this file.

## [v0.5.0] - 2026-12-02

Adds fuse3 support on Linux and fixes open flags on ARM.

This is v0.5.0 rather than v0.4.0 because the Go module proxy still serves a v0.4.0 (the same
commit as v0.3.1) from a tag that is no longer in the repository, and `go get @latest` resolves to
it. Anyone on that v0.4.0 also picks up v0.3.2's protocol race fixes, which made `Conn` no longer
comparable.

**Behaviour changes:**

- On Linux, `fusermount3` is preferred when it's installed, falling back to `fusermount` (#13,
  `9e1272b`). Thanks to @liberodark

Changes:

- linux: strip the right `O_LARGEFILE` bit on arm and arm64. The old code cleared `0x8000`, which
  is `O_NOFOLLOW` there (`cf18b37`)
- Fix flaky poll tests and a nil dereference in `TestMountpointDoesNotExist` (`8777a95`,
  `1ecb045`), and add the missing anacrolix/sync requirement to go.mod (`9b743fb`)
