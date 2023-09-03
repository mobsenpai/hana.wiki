<div align="justify">
<div align="center">

```ocaml
Welcome to the dotfiles wiki!
```

</div>

# 🔧 <samp>System info</samp>

## ⌨️ <samp>Keybinds</samp>

![hotkeys](https://github.com/MobSenpai/dotfiles/assets/92603465/b301628b-74e5-49bb-b2ad-81e620fae03a)

## ❓ <samp>Miscellaneous</samp>

### How to move to a new system?

<p>
Update files in hosts/"system name". Eg. "acer", It is my main system so If I have another secondary system I will just make new host like "secsystem" and update flake, If I have to shift to a new main system I will just update the "acer" folder files.
</p>

### How to nixos rebuild?

```
sudo nixos-rebuild switch --flake .#hostName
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
Tmux (super + s)
Control+B c to create a new window
Control+B p to switch to the previous window
Control+B n to switch to the next window
Control+B 0-9 to switch to a window by index number.

Git PAT

```
git remote set-url origin https://<TOKEN>@github.com/<USERNAME>/<REPOSITORYNAME>.git
```
