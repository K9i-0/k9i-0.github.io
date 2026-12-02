# k9i-0.github.io

Keeps old `k9i-0.github.io/ccpocket/…` URLs working after the CC Pocket
repository was renamed to [Sozoro](https://github.com/K9i-0/sozoro).

- `ccpocket/sparkle/appcast.xml`: the Sparkle feed that macOS builds before
  1.192.0 read. It only needs to offer one release that reads the new feed at
  `sozoro.k9i.app`.
- `ccpocket/**/index.html`: forward to <https://sozoro.k9i.app>.
