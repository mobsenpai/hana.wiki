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
sudo nixos-rebuild switch --flake .#hostname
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
