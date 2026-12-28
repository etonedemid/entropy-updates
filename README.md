# Entropy updates

The signed packages of [Entropy](https://github.com/etonedemid/entropy). Every computer with Entropy gets its updates from here:

```
entropy update
```

- [`packages`](https://github.com/etonedemid/entropy-updates/releases/tag/packages) holds every package and its signature.
- The [latest release](https://github.com/etonedemid/entropy-updates/releases/latest) holds the signed list that says which of them are current.
  Its text names the commit of the source.

## The key

One key signs all of it. `entropy-keyring` installs the public half, and pacman refuses anything without its signature.

```
D5B2 A0FA 6671 CBBB 9377  A84F B16C 539E E7F4 719D
```

Report a problem in the [source repository](https://github.com/etonedemid/entropy/issues).
