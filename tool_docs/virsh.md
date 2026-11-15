# virsh

`virsh` is the command line interface used to manage virtual machines (domains) running on top of libvirt (KVM/QEMU).

While `virt-manager` is great if you want a graphical interface, `virsh` is much faster for day-to-day work once your VMs are already created. It allows you to start, stop, inspect, and take snapshots of your machines directly from the terminal without having to open any GUI window.


## Basic VM Lifecycle

Here are the most common commands you will use to control your virtual machines.

### Listing VMs

To see all currently running VMs:
```bash
virsh list
```

To see all VMs, including the ones that are turned off:
```bash
virsh list --all
```

Example output:
```
 Id   Name      State
-------------------------
 1    kali-vm   running
 -    ubuntu    shut off
```


### Starting a VM

To power on a virtual machine:
```bash
virsh start <vm_name>
```

For example, to start `kali-vm`:
```bash
virsh start kali-vm
```


### Shutting down a VM

To send a graceful shutdown signal to the guest OS (like pressing the power button):
```bash
virsh shutdown <vm_name>
```

If the VM is frozen or unresponsive, and you need to force power it off immediately (like pulling the power plug):
```bash
virsh destroy <vm_name>
```

> Note: `destroy` sounds destructive, but it does not delete your VM disk image. It simply forces an immediate cutoff of power.


### Rebooting a VM

To reboot a VM gracefully:
```bash
virsh reboot <vm_name>
```


### Pausing and Resuming

If you want to temporarily freeze the CPU execution of a VM without shutting it down:
```bash
virsh suspend <vm_name>
```

To unfreeze it and resume execution:
```bash
virsh resume <vm_name>
```



## Finding the VM IP Address

If you have `qemu-guest-agent` installed inside the guest or are using the default libvirt NAT network, you can find the IP address of a running VM directly from the terminal:
```bash
virsh domifaddr <vm_name>
```

Example output:
```
 Name       MAC address          Protocol     Address
-------------------------------------------------------------------------------
 vnet0      52:54:00:12:34:56    ipv4         192.168.122.184/24
```

This is very useful to quickly get the IP without opening a GUI or logging in locally to run `ip a`.



## Working with Snapshots

Snapshots are one of the best features of virtual machines. Before running dangerous software, testing exploits, or performing major system updates, you should always take a snapshot. If something breaks, you can revert back to that exact state in seconds.


### Creating a snapshot

To create a named snapshot with a short description:
```bash
virsh snapshot-create-as --domain <vm_name> --name <snapshot_name> --description "<description>"
```

For example, before testing an exploit on `kali-vm`:
```bash
virsh snapshot-create-as --domain kali-vm --name "clean-state" --description "Fresh install before running tests"
```


### Listing snapshots

To see all snapshots available for a specific VM:
```bash
virsh snapshot-list <vm_name>
```

Example output:
```
 Name          Creation Time               State
------------------------------------------------------------
 clean-state   2026-11-15 18:30:00 +0000   shut off
```


### Inspecting snapshot details

To see details about a particular snapshot (such as its description and parent snapshot):
```bash
virsh snapshot-info <vm_name> <snapshot_name>
```


### Reverting to a snapshot

If you want to restore your virtual machine back to a previous snapshot state:
```bash
virsh snapshot-revert <vm_name> <snapshot_name>
```

For example, to revert `kali-vm` back to your clean state:
```bash
# It is recommended to shut down the VM first
virsh shutdown kali-vm

# Revert to the snapshot
virsh snapshot-revert kali-vm clean-state
```


### Deleting a snapshot

Once you no longer need a snapshot and want to free up disk space:
```bash
virsh snapshot-delete <vm_name> <snapshot_name>
```



## Autostart on Host Boot

If you want a VM to start automatically whenever your physical computer boots up:
```bash
virsh autostart <vm_name>
```

To disable autostart:
```bash
virsh autostart --disable <vm_name>
```
