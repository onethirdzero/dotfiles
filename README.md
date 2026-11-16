# dotfiles

Managed via [chezmoi](https://www.chezmoi.io/).

### On a new machine

1. Clone this repo.
2. Run:

```console
cd dotfiles
./bootstrap.sh
```

The bootstrap script calls `chezmoi init`.

4. Download shell history:

```console
atuin login -u <USERNAME>
atuin sync
```

### Packages

Homebrew packages and apps are listed in `.chezmoidata/packages.yaml`, in three groups: `common`, `personal` and `work`.
`common` is always installed. To add a package, add it to a group. The next `chezmoi apply` installs it.

Steps that are not plain packages are in `.chezmoiscripts/run_onchange_after_post-install.sh.tmpl`.

