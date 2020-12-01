# Overview  
***
For the most part, building a new template is simply installing from an iso on a new vm and saving the vhdx to your template directory, after shutting down the vm. To ensure that it will work with the homelab scripts, there are a few necessary steps, however.

First, you'll want to review the guide available from Microsoft on which distributions and versions are supported[^1].

Establishing a template is fairly straightforward. In each of the example templates, I installed from isos available from each distribution's site.  
[CentOS 8](http://isoredirect.centos.org/centos/8/isos/x86_64/) - "CentOS-8.2.2004-x86_64-minimal.iso"  
[Ubuntu 20.04.1](https://ubuntu.com/download/server)[^2] - "ubuntu-20.04.1-live-server-amd64.iso"  

# Post Install Steps
***
With CentOS, I brought all packages up to date, installed hyperv-tools, hyperv-daemons, and vim, enabled the hyper-v daemons, and then followed an online guide to prepare the VM as a template[^3]. Finally, /etc/machine-id was removed, and a job to create it was added to /etc/crontab.

```
yum -y update
yum -y install hyperv-tools hyperv-daemons vim
systemctl enable hypervkvpd.service hypervvssd.service hypervfcopyd.service
rm -f /etc/machine-id
echo '@reboot root [ ! -f /etc/machine-id ] && systemd-machine-id-setup' >> /etc/crontab
shutdown -r now
```
For Ubuntu, I simply ran the server installation, brought packages up to date, and installed the linux-tools-azure and linux-azure packages (switching to an Azure-optimized kernel), then enabled the hv-kvp-daemon and hv-fcopy-daemon services.   
```
apt update
apt dist-upgrade
apt install linux-tools-azure linux-azure
systemctl enable hv-kvp-daemon hv-vss-daemon hv-fcopy-daemon
shutdown -r now
```
A good test to run before saving the vhdx as a template is to reboot the machine, and see if you are able to get an ip from it using `./homelab.sh login -n "${VM_NAME}"`, or by checking in the Hyper-V Management Console to see if an IP is displayed on the VM's networking tab, as below.  
![hyperv-manager-networking](uploads/554f5684d0c93709c618c9edd69c23a6/hyperv-manager-networking.PNG)
### References
***
[^1]: [Supported Linux and FreeBSD virtual machines for Hyper-V on Windows](https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/supported-linux-and-freebsd-virtual-machines-for-hyper-v-on-windows)
[^2]: You'll need to select "Option 3" for the manual install to download the iso here.
[^3]: [Preparing Linux Template VMs](https://lonesysadmin.net/2013/03/26/preparing-linux-template-vms/)
