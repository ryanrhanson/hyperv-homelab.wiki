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
Download the 'homelab abomination' script package, either using wget (or git clone) from within WSL itself, or grabbing the files with your browser and copying them into the WSL environment. In my environment, I cloned the repository, so my examples will use `~/homelab-abomination/homelab.sh` within WSL.

## Setting Options
You will need to modify the homelab.sh script itself as part of the setup, as the default paths may not be accurate for your system. At a minimum, these are the ones to look for:  
- LINUX_TEMPLATE_DIR - This is the path to the template directory **as seen by the WSL installation**.
- TEMPLATE_DIR - Path to the template directory **as seen by Windows**.
- VM_BASEDIR - The path to where Hyper-V will be storing its VMs **as seen by Windows**. Each VM goes into a folder with its name, under this base directory.
- PATH_TO_PUBKEY - The path to the public key **as seen by WSL** you will be copying in to the root user on your vm when using the 'prep' command or argument in the script.
- SCRIPT_PATH - The path to the `homelab_scripts` directory **as seen by WSL** that contains the helper scripts used by homelab.sh Unless you move homelab.sh to another location, the default should typically work for you.
- SLEEP_TIME - How long (in seconds) to wait for a vm to boot before attempting further action. Defaults to 45, highly depends on your system.

## WSL Communication
Please note that you will need to run the command shown in `homelab.sh wsl_forward` on boot, in an elevated powershell prompt. This is because the interface for wsl does not persist across reboots. In the future, I'll detail options for having this run automatically. For reference, the command to run in Administrator Powershell is  
`Get-NetIPInterface | where {$_.InterfaceAlias -eq 'vEthernet (WSL)' -or $_.InterfaceAlias -eq 'vEthernet (Default Switch)'} | Set-NetIPInterface -Forwarding Enabled`

## Testing it out
If you already have a template in your templates directory (testable via `homelab.sh templates`) you can try provisioning a vm, using the following as an example (with a Cent8-Base.vhdx template)  
`~/homelab-abomination/homelab.sh provision -n "CentOS 8 Test VM" -m 2048 -c 2 -p -s -t "Cent8-Base.vhdx"`  
This would (on my system) provision a VM named 'CentOS 8 Test VM' with 2048MB of memory and 2 virtual CPUs based off of the 'Cent8-Base.vhdx' template disk, then start it and copy my key in.

```
ryan@Seralia:~$ ~/homelab-abomination/homelab.sh provision -n "CentOS 8 Test VM" -m 2048 -c 2 -p -s -t "Cent8-Base.vhdx"
Waiting 45 seconds for vm to boot.
Copying Public key /home/ryan/.ssh/id_rsa.pub to CentOS 8 Test VM
Logging in once to set hostname.
ryan@Seralia:~$ ~/homelab-abomination/homelab.sh list

Name                      State   CPUUsage(%) MemoryAssigned(M) Uptime             Status             Version
----                      -----   ----------- ----------------- ------             ------             -------
Cent8 Test                Running 0           798               09:11:07.7010000   Operating normally 9.0
CentOS 8 Test VM          Running 0           2048              00:01:38.4440000   Operating normally 9.0
CentTest                  Off     0           0                 00:00:00           Operating normally 9.0
Server 2019 DC Experiment Running 0           984               9.15:48:21.1260000 Operating normally 9.0
Ubuntu                    Running 0           880               01:04:21.9350000   Operating normally 9.0


ryan@Seralia:~$ ~/homelab-abomination/homelab.sh login -n "CentOS 8 Test VM"
You can log in to CentOS 8 Test VM by running ssh root@172.27.186.63.
ryan@Seralia:~$ ssh root@172.27.186.63
Last login: Mon Nov 23 01:58:20 2020 from 172.31.87.103
[root@CentOS-8-Test-VM ~]#
```