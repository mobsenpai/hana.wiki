<div align="justify">
<div align="center">

```ocaml
Welcome to the dotfiles wiki!
```

</div>

# 🔧 <samp>System info</samp>

### These are my personal ideologies towards using nixos

<p>

Instead of changing font size or xcursor size use, dpi settings which will help to keep it global, in a way that you can use the same configuration on small screens and large screens.

My hardware-configuration file is very universal as it uses variable names for disks so can be used without changing anything.

</p>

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

I use .setup and so the same is configured in my bash.nix file. If you want your own folder name then also change the name in bash.nix.

### How to use nix shell to install packages?

```
nix shell nixpkgs#packageName
```

### Change channels directly from terminal

```
$ nix-env -f channel:nixos-unstable -iA unrar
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

Nix develop with vscode?
To use the development environment packages (shell.nix) we need to first do `nix develop` inside a terminal and then run `codium .` to open vscode in the dev environment with all packages available.


1. Download minimal iso

2. Boot into the installer.

3. Switch to root user: `sudo su -`

4. Partitioning

   We create a 512MB EFI boot partition (`/dev/sda3`), 2GB swap partition on (`/dev/sda2`) and the rest will be our filesystem (`/dev/sda1`). `replace sda* with your disk name - use lsblk`

   Format disk as gpt

   ```bash
   $ parted /dev/sda -- mklabel gpt
   ```

   Make the above mentioned partitions:

   ```bash
   $ parted /dev/sda -- mkpart primary 512MiB -2GiB
   $ parted /dev/sda -- mkpart primary linux-swap -2GiB 100%
   $ parted /dev/sda -- mkpart ESP fat32 1MiB 512MiB
   $ parted /dev/sda -- set 3 esp on
   ```

   Assing the partitions the respective types. (`/dev/sda1 type = ext4 label = root`), (`/dev/sda2 type = swap label = swap`), (`/dev/sda3 type = efiboot label = boot`). Labelling will later help in hardware-config.nix

   ```bash
   $ mkfs.ext4 -L root /dev/sda1
   $ mkswap -L swap /dev/sda2
   $ mkfs.fat -F 32 -n boot /dev/sda3
   ```

   Mount partitions

   ```bash
   $ mount /dev/disk/by-label/root /mnt
   $ mkdir -p /mnt/boot
   $ mount /dev/disk/by-label/boot /mnt/boot
   $ swapon /dev/sda2
   ```

5. Enable flakes & git

   ```bash
   $ nix-shell -p nixFlakes
   $ nix-env -iA nixos.git
   ```

6. Install nixos from flake

   ```bash
   $ nixos-install --flake 'github:MobSenpai/dotfiles#hp'
   ```

   or

   ```bash
   $ cd
   $ git clone https://github.com/MobSenpai/dotfiles.git
   $ cd dotfiles
   $ nixos-install --flake .#hp
   ```

7. Reboot, login as normal user. By default `initialPassword` is used, you can change username and password to your own

8. Install the home manager configuration

   ```bash
   $ home-manager switch --flake 'github:yashraj/dotfiles#yashraj@hp'
   ```

   or (if already have dotfiles locally)

   ```bash
   $ cd dotfiles
   $ home-manager switch --flake .#yashraj@hp
   ```

9. Start hyprland by running `Hyprland` in the TTY session
