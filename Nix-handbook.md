- [x] Instead of changing font size or xcursor size use, dpi settings which will help to keep it global, in a way that you can use the same configuration on small screens and large screens.

- [x] How to nixos rebuild?
```
sudo nixos-rebuild switch --flake .#hostName
```

- [x] How to use nix shell to install packages?
```
nix shell nixpkgs#packageName
```

- [x] Change channels directly from terminal
```
$ nix-env -f channel:nixos-unstable -iA unrar
```

- [x] How to cleanup nixos
```
nix-collect-garbage -d
sudo nix-collect-garbage -d
```

- [x] Git PAT
```
git remote set-url origin https://<TOKEN>@github.com/<USERNAME>/<REPOSITORYNAME>.git
```