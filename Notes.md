0. Boot into the NixOS installer

1. Partitions

Create some partitions as follows

- Partition 1 = boot: fat32 mounted at /mnt/boot
- Partition 2 = nix readonly: ext4 mounted at /mnt/nix
- Partition 3 = persist: ext4 mounted at /mnt/persist

2. Mount

mount -t tmpfs none /mnt
mkdir -p /mnt/{boot,nix,persist}
	
mount /dev/sda1 /mnt/boot
mount /dev/sda? /mnt/nix
mount /dev/sda? /mnt/persist

3. Generate initial config

nixos-generate-config --root /mnt

4. Edit hardwareconfig

sudo nano /mnt/etc/nixos/hardware-configuration.nix

- add "    neededForBoot = true;" to /persist
- add options = [ "defaults" "size=2G" "mode=755" ]; to tmpfs on /

---- EITHER COPY configuration.nix AND flake.nix OR


4.1. Add/extract flakes

add to configuration.nix:

{ pkgs, ... }: {
  nix.settings.experimental-features = [ "nix-command" "flakes" ];
}

> nix flake init

4.2. Add HomeManager

https://nix-community.github.io/home-manager/index.xhtml#ch-nix-flakes

> nix flake new /etc/nixos -t github:nix-community/home-manager#nixos

5. Add impermanence to flake.nix

https://nixos.wiki/wiki/Impermanence

-----


6. Edit config as needed

- Add user data (https://github.com/colinramsay/nix-config/blob/main/configuration.nix#L177)


THEN sudo nixos-install

This will get you to a bootable system.



# References

Mount/partitioning scheme:
	
https://carjorvaz.com/posts/installing-nixos-with-root-on-tmpfs-and-encrypted-zfs-on-a-netcup-vps/

Impermanence config: 

{ config, pkgs, ... }:

let
  impermanence = builtins.fetchTarball "https://github.com/nix-community/impermanence/archive/master.tar.gz";
in
{
  imports = [ "${impermanence}/nixos.nix" ];

  # this folder is where the files will be stored (don't put it in tmpfs)
  environment.persistence."/persist" = { 
    directories = [
      "/etc/nixos"    # bind mounted from /persist/etc/nixos to /etc/nixos
      "/etc/NetworkManager"
      "/var/log"
      "/var/lib"
    ];
    files = [

    ];
  };

}


https://nixos.wiki/wiki/Impermanence