Setting up Ubuntu Server on my PC to make it into a GPU enabled deep learning machine that I can SSH into.

# Install Ubuntu

1. [Download the desired Ubuntu ISO](https://releases.ubuntu.com/20.04/)
2. [Create a bootable USB Drive](https://ubuntu.com/tutorials/create-a-usb-stick-on-macos)
3. Plug in the USB and from the BIOS boot from the USB drive. You should just be able to just follow the instructions at this point, but here’s a link to the [guide](https://www.notion.so/Linux-Server-b8d925a7bdf244f6a8bb3647918d5ee2?pvs=21) if you need it. During the setup, I:
    1. Highly highly recommend installing on a completely separate hard drive ESPECIALLY if you are dual booting with windows (this will save you from pain and suffering when inevitably, one day you want to remove and/or reinstall linux from you dual booted device)
    - Use all default settings
    - If connected to wifi or ethernet, run updates
    - Don't install additional software

# Basic Setup

## Always Sudo
First let's add ourselves to `sudoers` so we don't need to keep retyping the password on a sudo command:
```shell
echo "$USER ALL=(ALL:ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/$USER
```

## Wifi
Next, if we don't have an ethernet connection, and need to connect to wifi without `nmtui`, then we can modify `/etc/netplan/00-installer-config-wifi.yaml` to something like:
```yaml
network:
  version: 2
  wifis:
    wlp2s0: # you may need to change this to the correct device identifier for your network card
      access-points:
        <WIFI NAME>:
          password: <WIFI PASSWORD>
      dhcp4: true
      addresses: [192.168.3.XX/24] # choose XX to be whatever static IP you'd like
      gateway4: 192.168.3.1 # this may also be 192.168.1.1, depending on your router configuration
```

Then, run:
```bash
sudo netplan apply
```

And check everything is up and running with:
```bash
ping 8.8.8.8
```

If we're using wifi instead of an ethernet connection, we should also set `optional: true` in `/etc/netplan/00-installer-config.yaml`. Otherwise, on startup, the Ubuntu will stall for 2 minutes saying "A start job is running for wait for network to be configured".
```shell
# add "optional: true" to the ethernet device
sudo vim /etc/netplan/00-installer-config.yaml
```

## Disable `cloud-init`
Let's also disable `cloud-init` as we won't need it and it slows down startup times:
```shell
sudo touch /etc/cloud/cloud-init.disabled
```

## Update and Reboot
Finally, let's run some updates and reboot:
```
sudo apt update -y && sudo apt upgrade -y
sudo reboot
```

# SSH

Install and verify SSH is running:

```bash
sudo apt install openssh-server # might alread be installed
sudo systemctl status ssh # verify it is running
```

Get private ip (local ip) of linux server

```bash
hostname -I # should start with 192.168
```

Using another device connected to the same wifi network as the server, ssh into the server.

```bash
ssh username@local_ip
```

For better security, setup up ssh login via ssh key and then disable password login altogether. First, let's add our ssh key to the server. From your laptop:

```bash
ssh-copy-id 192.168.X.XX
```

Then, add the following to the bottom of `/etc/ssh/sshd_config:`

```bash
# Only allow ssh via ssh-key
PermitRootLogin no
ChallengeResponseAuthentication no
PasswordAuthentication no
UsePAM no
PubkeyAuthentication yes

# Keep idle ssh connections alive
ClientAliveInterval 60
TCPKeepAlive yes
ClientAliveCountMax 10
```

And apply these changes:

```shell
sudo netplan apply
```

## Static IP
Now, the machines local ip address may change every now and then, which is annoying. We should instead assign it a static ip by adding the following lines to the corresponding device in `/etc/netplan/00-installer-config-wifi.yaml` (`00-installer-config.yaml` if using ethernet):

```yaml
addresses: [192.168.X.XX/24] # replace with desired ip address
gateway4: 192.168.Y.YY # replace with output of ip route
```

For more details [see this article](https://linuxize.com/post/how-to-configure-static-ip-address-on-ubuntu-20-04/). Then let's apply our changes once more.

```bash
sudo netplan apply
```

Verify that our static IP was added:

```bash
hostname -I
```

And finally, test our new static ip:

```bash
ssh username@static_ip
```

# Github

Let's setup access to github so we can clone repos over ssh.

First, we generate an ssh key (passphrase is optional):
```shell
ssh-keygen -t rsa -b 4096
```

Then, we copy the output of:
```shell
cat ~/.ssh/id_rsa.pub
```

And [add it as new ssh key to our github](https://github.com/settings/ssh/new).

# Dotfiles
See [github.com/jaymody/dotfiles](https://github.com/jaymody/dotfiles)

Zsh is probably not installed, so we'll need to run before setting up the dotfiles:
```shell
sudo apt install zsh
```

# Nvidia Drivers
```
sudo apt search "nvidia-headless-.*-server$" # use the version with the latest number
sudo apt install --no-install-recommends nvidia-headless-470-server nvidia-utils-470-server
sudo reboot # you'll need to reboot for changes to take affect
nvidia-smi # after rebooting, verify that everything installed correctly
```

# Other
## Uninstalling Ubuntu
If you just want to reinstall Ubuntu, you shouldn’t need to uninstall Ubuntu before reinstalling it (during the install, you can just select the already existing Ubuntu drive and it should just overwrite and wipe everything). However, if you want to reclaim that storage space in Windows, here’s the how to uninstall Ubuntu:

1. In `Disk Management` , find the disk with Ubuntu installed on it and remove all volumes.
2. There is probably gonna be an EFI partition that cannot be removed (the “Remove volume” option is greyed out). In this case, we’ll need to manually remove the partition. In Command Line or Power shell (with admin privileges), run ([source](https://www.winability.com/delete-protected-efi-disk-partition/)](https://www.winability.com/delete-protected-efi-disk-partition/)):
    
```powershell
diskpart
list disk
select disk <DISK NUMBER> # MAKE SURE YOU SELECT THE CORRECT DISK, it should be the one with the most free storage
clean
exit
```
    
3. Go back to `Disk Management`, it should prompt you to initialize the newly freed up disk. Create a new simple volume from it and now you can use that volume as you wish. 

Now, if shit goes wrong (which happens if you restarted windows before deleting the EFI volume, or if you didn't correctly delete the EFI volume) you’ll probably find yourself face to face with `grub`.  No worries, just restart your computer and boot from the windows drive instead of the Ubuntu one. This only works if you installed Ubuntu on a separate drive from Windows, if you did the 2 operating systems same hard drive crap, you’re in god’s hands now. Maybe one of these articles might help:

- https://unix.stackexchange.com/questions/259069/how-to-start-a-windows-partition-from-the-grub-command-line
- https://dev.to/spectrumcetb/how-to-remove-ubuntu-completely-from-a-dual-boot-pc-uefi-3f12
- https://askubuntu.com/questions/429610/uninstall-grub-and-use-windows-bootloader
