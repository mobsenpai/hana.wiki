<div align="justify">
<div align="center">

```ocaml
Welcome to the dotfiles wiki!
```
</div>

# 🔧 <samp>System info</samp>

## ⌨️ <samp>Keybinds</samp>
![hotkeys](https://github.com/MobSenpai/dotfiles/assets/92603465/6701f929-b088-4e16-86a8-07da31673833)

## ❓ <samp>Miscellaneous</samp>
### How to move to a new system?
<p>
Update files in hosts/"system name". Eg. "acer", It is my main system so If I have another secondary system I will just make new host like "secsystem" and update flake, If I have to shift to a new main system I will just update the "acer" folder files.
</p>

### How to nixos rebuild?
```
sudo nixos-rebuild switch --flake .#hostName
```
If I have flake.nix file in a seperate directory, say ".setup", then
```
sudo nixos-rebuild switch --flake .setup#hostName
```
### How to use nix shell to install packages?
```
nix shell nixpkgs#packageName
```
### How to cleanup nixos
```
nix-collect-garbage -d
sudo nix-collect-garbage -d
```

## ❓ <samp>Efficient usage (WIP)</samp>
Git PAT
```
git remote set-url origin https://<TOKEN>@github.com/<USERNAME>/<REPOSITORYNAME>.git
```
Neofetch bug: wallpaper image not changing.
```
neofetch --clean
```
nix develop directly in neovim [figsoda/nix-develop](https://github.com/figsoda/nix-develop.nvim)
```
:NixDevelop ~/path_to_flake_config
```