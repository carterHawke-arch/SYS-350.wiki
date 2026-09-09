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
#### Navigate to Virtual Machines at the local address of the server at port 9090 to finish configuring the vm

<img width="794" height="314" alt="image" src="https://github.com/user-attachments/assets/cce7fb22-38c0-4ee6-b1ac-ac220118bc0b" />

#### Creating a snapshot of a running VM's disk
```
virsh snapshot-create-as -domain ubuntu-server \
    --name "pre-upgrade" \
    --description "Snapshot before system upgrade"

virsh snapshot-list ubuntu-server

```
<img width="515" height="155" alt="image" src="https://github.com/user-attachments/assets/22dec21b-6f73-42d5-b7cf-d0ad116cfac7" />

```
virsh snapshot-revert ubuntu-server -snapshotname "pre-upgrade"

virsh snapshot-delete ubuntu-server -snapshotname "pre-upgrade"
```

#### Disk Resizing

```
qemu-img resize /var/lib/libvirt/images/vm-disk.qcow2 +10G
```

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


####

```
YAML
services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    depends_on:
      - app

  app:
    image: python:3.12-slim
    environment:
      - DATABASE_URL=postgres: /db:5432/myapp
    volumes:
      - app-data:/app/data

  db:
    image: postgres:15
    volumes:
      - pg-data:/var/lib/postgresql/data
    environment:
      - POSTGRES_PASSWORD=secret

volumes:
  app-data:
  pg-data:
```

- Start all services defined in docker-compose.yml
```
docker compose up -d
```

<img width="322" height="174" alt="image" src="https://github.com/user-attachments/assets/d2226391-0fb1-44e4-aab1-37ec08b26e04" />


- View running services
```
docker compose ps
```

<img width="1099" height="101" alt="image" src="https://github.com/user-attachments/assets/5465da18-682a-449c-942c-5e7d4d29d1d8" />


- View logs for all services
```
docker compose logs -f
```

<img width="1090" height="142" alt="image" src="https://github.com/user-attachments/assets/5277a6bf-1f31-4560-b13f-f21e1ad0e2d5" />


- Stop and remove all services
```
docker compose down
```
- Stop and remove including volumes
```
docker compose down -v
```

## Docker snapshot and recovery

- Export container configuration
```
docker inspect mycontainer > backups/mycontainer-config.json
```
- Save a container image to a tar file
```
docker save myimage:latest | gzip > backups/myimage-latest.tar.gz
```
- Backup named volumes
```
docker run -rm \
-v myvolume:/data:ro \
-v $(pwd)/backups:/backup \
alpine tar czf /backup/myvolume-backup.tar.gz -C /data .
```
- Restore a saved image
```
docker load < backups/myimage-latest.tar.gz
```
- Restore a volume from backup
```
docker run -rm \
-v myvolume:/data \
-v $(pwd)/backups:/backup \
alpine tar xzf /backup/myvolume-backup.tar.gz -C /data
```

