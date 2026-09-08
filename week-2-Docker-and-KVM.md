## Installing KVM


#### Update package index and install KVM packages
```
sudo apt update
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients \
bridge-utils virtinst virt-manager cockpit cockpit-machines
```
#### Add your user to the libvirt group
```
sudo usermod -aG libvirt carter
sudo usermod -aG kvm carter
```
#### Start and enable the libvirtd service
```
sudo systemctl enable -now libvirtd
```
#### Verify installation
```
virsh list -all
```


#### Check if KVM is available and hardware acceleration is possible
```
kvm-ok
INFO: /dev/kvm exists
KVM acceleration can be used
```
#### Verify kernel modules are loaded
```
lsmod | grep kvm
```
#### Comprehensive hardware validation
```
sudo virt-host-validate
```

## Nested Virtualization

#### check status
```
cat /sys/module/kvm_intel/parameters/nested
N # N = disabled, Y = enabled
```

#### Enable nested virtualization (temporary, until reboot)
```
sudo modprobe -r kvm_intel
sudo modprobe kvm_intel nested=1
```

#### Make persistent across reboots
```
echo "options kvm_intel nested=1" | sudo tee /etc/modprobe.d/kvm-intel.conf
```

## Creating a Linux VM with virt-install

#### Download Ubuntu Server 22.04 ISO
```
wget -P /var/lib/libvirt/images/ \
https: /releases.ubuntu.com/22.04/ubuntu-22.04.5-live-server-amd64.iso
```
#### Create VM
```
virt-install \
    --name ubuntu-server \
    --ram 4096 \
    --vcpus 4 \
    --disk path=/var/lib/libvirt/images/ubuntu-server.qcow2,size=40,format=qcow2 \
    --cdrom /var/lib/libvirt/images/ubuntu-22.04.5-live-server-amd64.iso \
    --os-variant ubuntu22.04 \
    --network bridge=virbr0 \
    --graphics vnc,listen=127.0.0.1,port=-1 \
    --boot uefi
```

#### Creating a snapshot of a running VM's disk
```
virsh snapshot-create-as -domain ubuntu-server \
    --name "pre-upgrade" \
    --description "Snapshot before system upgrade"

virsh snapshot-list ubuntu-server

virsh snapshot-revert ubuntu-server -snapshotname "pre-upgrade"

virsh snapshot-delete ubuntu-server -snapshotname "pre-upgrade"
```

#### Disk Resizing

```
qemu-img resize /var/lib/libvirt/images/vm-disk.qcow2 +10G
```
notes...

## Installing Docker

```
sudo apt install docker.io docker.compose-v2
```
- Pull an image from a registry
```
docker pull nginx:latest
```
- Run a container (detached, with port mapping)
```
docker run -d \
    --name web-server \
    --p 8080:80 \
    --v /data/nginx/html:/usr/share/nginx/html:ro \
    nginx:latest
```
- List running containers
```
docker ps
```
- List all containers (including stopped)
```
docker ps -a
```
- View container logs
```
docker logs -f web-server
```
- Execute a command in a running container
```
docker exec -it web-server /bin/bash
```
- Stop and remove a container
```
docker stop web-server
docker rm web-server
```
- Remove an image
```
docker rmi nginx:latest
```
<img width="468" height="133" alt="image" src="https://github.com/user-attachments/assets/78cc66f7-7dfb-4775-93bf-b10bf7b8717b" />

<img width="497" height="101" alt="image" src="https://github.com/user-attachments/assets/4d93be73-4a90-40ab-8462-eb3e69c1717e" />

<img width="440" height="51" alt="image" src="https://github.com/user-attachments/assets/7baf7bfa-a968-440c-8bf7-9d938d74beb6" />

<img width="336" height="94" alt="image" src="https://github.com/user-attachments/assets/3b1cc3f6-17ba-45cb-bc62-553e184bb08e" />

<img width="410" height="142" alt="image" src="https://github.com/user-attachments/assets/d6c526bd-29cd-42e1-9ebd-952276da62b5" />

 
