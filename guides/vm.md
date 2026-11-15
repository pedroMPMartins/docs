# Virtual Machines

Virtual Machines are very useful. From testing unsafe software, to being able to exectute scripts under different environments, they have plenty of uses.

Personnaly, I recommend the following stack:
- KVM: kernel hypervisor
- QEMU: hardware emulation
- libvirt: management daemon
- virt-manager: GUI frontend


## Installation

To install and set everything up, run the following commands:
```bash
sudo apt update
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager

# Grant user permissions
sudo usermod -aG libvirt,kvm $USER
sudo systemctl enable --now libvirtd
# Note: you'll need to log out and then back in for group memberships to apply.
```


## Obtaining Pre-build VM Images

You can check official images from the distribution websites. That is the best place to get them, as you will know that they are authentic and verified. You are looking for file with the `.qcow2` extension.



## Creating the VM

After you have the image, you can go to virt-manager and create a new VM using the "Import existing disk image" feature.
I would then recommed the following settings:
- CPU: 2 to 4 vCPUs
- RAM: 4-8 GB RAM
- Network: default NAT network

Try to not overkill with the specs. If you give your VMs too many resources your OS may strugle and end up killing them. Also, try to not run too many VMs at the same time, for the same reason.


## Access VMs through the terminal

Personally, I am not the biggest fan of GUI in VMs. Sometimes they are needed and, if you do need them, use the virt-manager GUI. However, if you just want access to the terminal and the CLI tools, I prefer to access the VM with ssh. You can do it with the following command:
```bash
ssh <username>@<vm_ip_address>
```

In case of a kali-vm, it would look something like this:
```bash
ssh kali@192.168.122.184
```


However, writting that every time you want to access your VM is anoying. So I would recomend the following.

First, edit the file `~/.ssh/config` (with `nano` for example) and add an entry like this:
```
# Kali local VM
Host kali-vm
    HostName 192.168.122.184
    User kali
```

After this, every time you want to access it, you can just do:
```bash
ssh kali-vm
```

It will ask you for you password and then you'll enter it directly.



## Send files to the VM

Sometimes, we want to test software specifically inside the VM due to its environment, so we may need to send files to it. The best way I found, was using the command `rsync`.

You can use an example of this:
```bash
rsync -avz --delete --exclude '.git' ./ kali-vm:~/Desktop/<destination_folder>/
```
That command will send the current folder (with the exception of `.git`) to the VM, while deleting outdated files.

The key flags are:
- `-a`: archive mode, preserves permissions, timestamps, symlinks, recurses.
- `-v`: verbose output.
- `-z`: compress file data during transfer.
- `--delete`: deletes files in the destination that no longer exist in the source.
- `--exclude`: prevents syncing heavy or unwanted directories (such as `.git`, `node_modules`, venvs and others).


You can also do this in reverse. If you want to pull files from your VM into a `/results` directory, invert the paths, for example:
```bash
rsync -avz kali-vm:~/Desktop/<path>/ ./results/
```


## Managing VMs with the CLI

While `virt-manager` is great for initial setup and visual configuration, you don't have to open the GUI every time you want to turn on, shut down, or manage your virtual machines. You can control everything from your terminal using `virsh`.

For a specialized guide on managing VMs and working with snapshots via the CLI, check the [virsh documentation](../tool_docs/virsh.md).

