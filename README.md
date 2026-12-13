# Happ RPM repository

Static DNF repository for [Happ](https://github.com/Happ-proxy/happ-desktop)
packages, published with GitHub Pages.

> [!IMPORTANT]
> Only the `x86_64` architecture is supported.

## Add the repository

On systems using DNF 5:

```bash
sudo dnf config-manager addrepo --from-repofile=https://nifacy.github.io/happ-rpm/happ.repo
```

On systems using the DNF 4 command syntax:

```bash
sudo dnf config-manager --add-repo https://nifacy.github.io/happ-rpm/happ.repo
```

## Install Happ

```bash
sudo dnf install happ
```

To update an installed package:

```bash
sudo dnf upgrade happ
```

## Reporting issues and suggestions

If you found a bug or have an idea for improvement, please
[open an issue](https://github.com/Nifacy/happ-rpm/issues). Describe what
happened, what you expected, and include any relevant details (distribution
version, `dnf` output, package version). Suggestions for new features or
documentation improvements are welcome as well.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

This repository is licensed under the [MIT License](LICENSE).
