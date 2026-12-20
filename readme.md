xibao-generator-flake
========

`xibao-generator-flake` wraps around
[onion108/xibao-gen](https://github.com/onion108/xibao-gen).

## Run

```
nix run github:Futarimiti/xibao-gen-flake
```

If that errs "wrong length for hash algorithm 'sha1'", it's because your nix
installation is not up to date with the master branch and does not support
SHA-256 git repos. Try nightly nix:

```
nix shell github:NixOS/nix/master -c nix run github:futarimiti/xibao-gen-flake
```

## Binary cache

https://futarimiti.cachix.org
