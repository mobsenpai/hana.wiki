<div align="justify">
<div align="center">

```ocaml
Welcome to the dotfiles wiki!
```

</div>

# :wrench: <samp>System info</samp>

## :keyboard: <samp>Keybinds</samp>

![hotkeys](https://github.com/MobSenpai/dotfiles/assets/92603465/b301628b-74e5-49bb-b2ad-81e620fae03a)

## :question: <samp>Miscellaneous</samp>

### How to move to a new system?

<p>
Update files in hosts/"system name". Eg. "acer", It is my main system so If I have another secondary system I will just make new host like "secsystem" and update flake, If I have to shift to a new main system I will just update the "acer" folder files.
</p>

### How to nixos rebuild?

```
sudo nixos-rebuild switch --flake .#hostname
```
