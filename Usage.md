General usage details for the various homelab commands.

[[_TOC_]]

# Listing VMs
`homelab list` - Pulls a list of VMs known to Hyper-V, listing their current state, uptime, allocated cores, maximum ram, and known, non link-local IPs.

![List of VMs][homelab-list]

[homelab-list]: uploads/990dd5bc7f3a8252cc65d4e36059807b/homelab-list.PNG "List of VMs"
# Listing Templates
`homelab templates` Pulls a list of vhdx files in the homelab's template directory, with 'distrover' and 'description' extended attributes.

![List of templates][homelab-templates]

[homelab-templates]: uploads/5ae5ce547b0f52ea25cda09aa43647d7/homelab-templates.PNG "List of Templates"
# Provisioning a VM
`homelab provision -n $VM_NAME -t $TEMPLATE -m $MEMORY -c $CORES` - Provisions a new VM from template.
### Provisioning arguments 
- `-n|--name` - Name of the new VM - **Required**
- `-t|--template` - Filename of the template to build from - **Required**
- `-c|--cores` - CPU cores to allocate - **Required**
- `-m|--memory` - Maximum RAM to allocate - **Required**
- `-p|--prep` - Run `homelab prep` on the VM once started
- `-s|--start` - Start the VM once provisioned.

![Provision a new VM][homelab-provision]

[homelab-provision]: uploads/cb3a6d50612307eb57fd0375a18c6d1e/homelab-provision.PNG "Provision a VM"
# Starting the VM
`homelab start -n $VM_NAME` - Start a VM
### Start arguments
- `-n|--name` - Name of the VM to start - **Required**
- `-p|--prep` - Run `homelab prep` on the VM once started

![Start a VM][homelab-start]

[homelab-start]: uploads/e23ff71396ea7c908bdf451aa01c37fe/homelab-start.PNG "Start a VM"
# Preparing the VM
`homelab prep -n $VM_NAME` - Prepare a VM for login (Copies public key to root, sets hostname to VM name)
### Prep arguments
- `-n|--name` - Name of the VM to prep - **Required**

![Prep a VM][homelab-prep]

[homelab-prep]: uploads/674ecda2804ef77f913b171b22cfe3c8/homelab-prep.PNG "Prep a VM"
# Logging in
`homelab login -n $VM_NAME` - Log into the vm over ssh. Defaults to root user.
### Login arguments
- `-n|--name` - Name of the VM - **Required**
- `-u|--user` - Username to log in with. Defaults to root.

![Log in][homelab-login]

[homelab-login]: uploads/45b4c0139f2402ce6369ec0c3852bc8c/homelab-login.PNG "Log in"
# VM Console
`homelab console -n $VM_NAME` - Starts vmconsole.exe for the given VM.
### Console arguments
-  `-n|--name` - Name of the VM - **Required**

![Access VM Console][homelab-console]

[homelab-console]: uploads/e969c3314fb03d51bc6b49f9792d861c/homelab-console.PNG "Access VM Console"
# Stopping the VM
`homelab stop -n $VM_NAME` - Stops the VM
### Stop arguments
- `-n|--name` - Name of the VM - **Required**
- `-d|--destroy` -Destroy the VM

![Stop the VM][homelab-stop]

[homelab-stop]: uploads/7a1651a0ae5096f0ee5eda56cdb1a110/homelab-stop.PNG "Stop the VM"
# Destroying the VM
`homelab destroy -n $VM_NAME` - Destroy the VM
### Destroy arguments
- `-n|--name` - Name of the VM - **Required**

![Destroy the VM][homelab-destroy]

[homelab-destroy]: uploads/1738a1349a1d50f546c30c3a768df800/homelab-destroy.PNG "Destroy the VM"
# Template Information
`homelab mod_template -t $TEMPLATE_NAME` - Modify the given template's extended attributes
### Template modification arguments
- `-t|--template` - Template filename to modify - **Required**
- `--distrover` - Modify 'distrover' field
- `--description` - Modify 'description' field

![Modify template attributes][homelab-mod-templates]

[homelab-mod-templates]: uploads/7dda402eacf61f3059decf89404b2149/homelab-mod-templates.PNG "Modify template attributes"
# WSL Forwarding
`homelab wsl_forward` - Prints out command or registers scheduled task to forward traffic between WSL and Hyper-V guests
### WSL forwarding arguments
- `--create_task` - Creates scheduled task to set up traffic forwarding on login, and runs it now.

![WSL Forwarding Command][homelab-wsl-forward]

[homelab-wsl-forward]: uploads/953e90a83938da10bf1162528d52f359/homelab-wsl.PNG "WSL Forwarding Command"