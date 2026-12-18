# smechos-mock-config

[mock](https://rpm-software-management.github.io/mock/) configuration for building SmechOS Rolling packages.

| File | Builds against |
| ---- | -------------- |
| `smechos-rolling-testing-x86_64.cfg` | Fedora Rawhide's build root plus the `rolling-testing` repository |
| `smechos-rolling-x86_64.cfg` | Fedora Rawhide's build root plus the promoted `rolling` repository |

Both set the dist tag to `.smech1`.

## Use

```
sudo cp smechos-*.cfg /etc/mock/
mock -r smechos-rolling-testing-x86_64 --rebuild package.src.rpm
```

## Status

- **Stage 0.** Fedora's own binaries still provide the build root. A later stage will replace the Fedora base
  with SmechOS packages only (the design document, section 4).
- Untested so far: `mock` is not installed on the author's machines yet. Treat the first runs as the test.
- `gpgcheck=0` until the repository has a production signing key.
- Copr cannot read these files. For Copr, `smechos-rpm-macros` (in `smechos-rpm-recipes`) sets the dist tag instead.

## License

MIT, see `LICENSE`. Contributions need a sign-off, see `DCO.md`.
