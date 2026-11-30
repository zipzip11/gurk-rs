# Arch / Artix package

`PKGBUILD` builds `gurk` from a pinned commit of this fork, in which muted chats
are hidden from the channel list (see [Hidden muted channels](../../README.md#hidden-muted-channels)).

## Build and install

```sh
git clone https://github.com/zipzip11/gurk-rs.git
cd gurk-rs/packaging/arch
makepkg -si
```

`makepkg -si` installs the build dependencies (`cargo`, `git`, `protobuf`), builds
the package and installs it with pacman. Only the pinned commit is fetched for
the build, so the clone above is just a way to get this `PKGBUILD`.

The package is named `gurk-hide-muted` and conflicts with the `gurk` package from
the official repositories; pacman offers to replace an installed `gurk` on
install. SQLCipher is linked statically, so no `sqlcipher` package is needed.

Useful variations:

- `makepkg -si --nocheck` skips `cargo test`, which roughly halves the build time.
- `makepkg -sri` also removes the build dependencies afterwards.

## Updating to a newer commit

```sh
_commit=$(git rev-parse HEAD)                       # in a checkout of the fork
_rev=$(git rev-list --count v0.11.0..HEAD)          # commits since the release
```

Put `_commit` in the `PKGBUILD`, set `pkgver` to `0.11.0.r${_rev}.g${_commit:0:7}`,
reset `pkgrel` to `1` and run `makepkg -si` again.
