# Host Machine Preparation
***
## System Requirements
- Windows 10 Professional or Enterprise
- Windows Subsystem for Linux, version 2
- Ubuntu 20.04 WSL Image
- Sufficient system resources for virtual machines.
## Recommended Additions
- [Windows Terminal](https://docs.microsoft.com/en-us/windows/terminal/get-started)

First, you will need to enable the Hyper-V hypervisor and management console, following the directions here - [Enable Hyper-V](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v)  
Second, you will need to enable Windows Subsystem for Linux (WSL) version 2, and install the Ubuntu 20.04 WSL app from the Microsoft Store - [Install WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10)  
Third, add your local user to the Hyper-V Administrators windows group. I used `lusrmgr.msc` to do this by modifying the group, but it can also be done via powershell. You will need to log out and back in to apply this change.

### Using WSL
While a full guide to WSL is beyond the scope of this script, it is essentially a very lightweight Ubuntu VM running on Hyper-V, with access to your Windows directories under /mnt/${drive_letter}. You can also run Windows applications from within WSL by including .exe, and it will open them in Windows. `notepad.exe` is a good way to test this. Beyond that, it is essentially a small Linux machine with ssh and all of the other standard terminal utilities. Additionally, if you install [Docker for Windows](https://docs.docker.com/docker-for-windows/install/), it has WSL 2 integration, allowing you to manipulate containers from your WSL 2 environment. I personally do a lot of my testing this way to avoid cluttering my WSL 2 environment.

Once this has been done and you are able to load both the Hyper-V management console and a wsl bash prompt, you may proceed to installing the homelab scripts.

# Installation
Download the 'hyperv homelab' script package, either using wget (or git clone) from within WSL itself, or grabbing the files with your browser and copying them into the WSL environment. In my environment, I cloned the repository, so my examples will use `~/hyperv-homelab/homelab.sh` within WSL.

## Setting Options
You will need to modify the homelab.sh script itself as part of the setup, as the default paths may not be accurate for your system. At a minimum, these are the ones to look for:  
- TEMPLATE_DIR - Path to the template directory **as seen by Windows**.
- VM_BASEDIR - The path to where Hyper-V will be storing its VMs **as seen by Windows**. Each VM goes into a folder with its name, under this base directory.
- PATH_TO_PUBKEY - The path to the public key **as seen by WSL** you will be copying in to the root user on your vm when using the 'prep' command or argument in the script.
- SCRIPT_PATH - The path to the `homelab_scripts` directory **as seen by WSL** that contains the helper scripts used by homelab.sh. Defaults to $(homelab.sh directory)/homelab_scripts
- SLEEP_TIME - How long (in seconds) to wait for a vm to boot before attempting further action. Defaults to 45, highly depends on your system.

## WSL Communication
Please note that you will need to run the command shown in `homelab.sh wsl_forward` on boot, in an elevated powershell prompt. This is because the interface for wsl does not persist across reboots. For reference, the command to run in Administrator Powershell is  
`Get-NetIPInterface | where {$_.InterfaceAlias -eq 'vEthernet (WSL)' -or $_.InterfaceAlias -eq 'vEthernet (Default Switch)'} | Set-NetIPInterface -Forwarding Enabled`

Alternatively, you can run `homelab.sh wsl_forward --create_task`, and a scheduled task will be registered to run this command on logon to Windows.

## Testing it out
If you already have a template in your templates directory (testable via `homelab.sh templates`) you can try provisioning a vm, using the following as an example (with a Cent8-Base.vhdx template)  
`~/hyperv-homelab/homelab.sh provision -n "CentOS 8 Test VM" -m 2048 -c 2 -p -s -t "Cent8-Base.vhdx"`  
This would (on my system) provision a VM named 'CentOS 8 Test VM' with 2048MB of memory and 2 virtual CPUs based off of the 'Cent8-Base.vhdx' template disk, then start it and copy my key in.

```
ryan@Seralia:~$ ~/hyperv-homelab/homelab.sh provision -n "CentOS 8 Test VM" -m 2048 -c 2 -p -s -t "Cent8-Base.vhdx"
Waiting 45 seconds for vm to boot.
Copying Public key /home/ryan/.ssh/id_rsa.pub to CentOS 8 Test VM
Logging in once to set hostname.
ryan@Seralia:~$ ~/hyperv-homelab/homelab.sh list

Name                        State Uptime   CPUs Max RAM IP Address(es)
----                        ----- ------   ---- ------- --------------
Cent8-Test                Running 03:23:35    2 2048MB  172.17.83.171
Server 2019 DC Experiment     Off 00:00:00    2 4096MB
Ubuntu-Test               Running 03:16:16    2 2048MB  172.17.93.147

ryan@Seralia:~$ ~hyperv-homelab/homelab.sh login -n "CentOS 8 Test VM"
Last login: Mon Nov 30 22:11:15 2020 from 172.18.43.26
[root@Cent8-Test ~]#

ryan@Seralia:~$ ssh root@172.17.83.171
Last login: Mon Nov 23 01:58:20 2020 from 172.18.43.26
[root@CentOS-8-Test-VM ~]#
```
