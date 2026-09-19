## Quick cleanup
```
docker system prune -a --volumes -f

virsh list --state-running --name | xargs -I {} virsh destroy {}
virsh list --all --name | xargs -I {} virsh undefine {} --remove-all-storage

virsh net-list --name | xargs -I {} virsh net-destroy {}
virsh net-list --all --name | xargs -I {} virsh net-undefine {}

virsh pool-list --name | xargs -I {} virsh pool-destroy {}
virsh pool-list --all --name | xargs -I {} virsh pool-undefine {}
```
#### Verification
```
=== Docker ===
docker ps -a
docker volume ls
docker network ls
docker images

=== libvirt ===
virsh list --all
virsh net-list --all
virsh pool-list --all
brctl show
ls /var/lib/libvirt/images/
systemctl is-active libvirtd
```
## Installing Terraform

#### Add HashiCorp repository and install
```
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update
sudo apt install -y terraform
```
#### Verify installation
```
terraform -version
```

## Shared Server Setup

#### Create a project directory for each stack
```
mkdir ~/terraform-docker && cd ~/terraform-docker
mkdir ~/terraform-libvirt && cd ~/terraform-libvirt

mkdir ~/terraform-infra && mv terraform-docker terraform-libvirt ~/terraform-infra
```
## Configure git
```
cd ~/terraform-infra

git init

cat > .gitignore << 'EOF'
.terraform/
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
*.tfvars
!example.tfvars
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
EOF
```
- create and add ssh key

#### Required student_name variable (every configuration)
```
variable "student_name" {
  type        = string
  description = "carterh"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}
```
#### Coordinate ports with your partner before applying
```
# terraform.tfvars (student A: carter)
student_name = "carterh"
web_port     = 9999
ssh_port     = 2222

# terraform.tfvars (student B: trevor)
student_name = ""
web_port     = 10000
ssh_port     = 2223
```

## Terraform + Docker

#### Create main.tf with provider block
```
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}
```
#### Add the docker_image resource
```
resource "docker_image" "nginx" {
  name = "nginx:latest"
}
```
#### Add the docker_network resource
```
resource "docker_network" "lan" {
  name = "${var.student_name}-sys350-lan"
}
```
#### Add the docker_volume resource
```
resource "docker_volume" "web_data" {
  name = "${var.student_name}-nginx-html"
}
```
#### Add the docker_container resource
```
resource "docker_container" "web_server" {
  name  = "${var.student_name}-web-server"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = var.host_port
  }

  networks_advanced {
    name = docker_network.lan.name
  }

  volumes {
    volume_name    = docker_volume.web_data.name
    container_path = "/usr/share/nginx/html"
    read_only      = false
  }
}
```
#### Add variable and output blocks
```
variable "host_port" {
  description = "Port on the host (coordinate with your partner)"
  type        = number
  default     = 8080
}

output "container_ip" {
  value = docker_container.web_server.network_data[0].ip_address
}
```
#### Initialize, plan, and apply
```
terraform init
terraform plan
terraform apply
```
- Type yes when prompted

#### Verify the container is running
```
docker ps
terraform state list
```
<img width="1468" height="242" alt="image" src="https://github.com/user-attachments/assets/5c52c188-8c85-48c7-a7ab-bca94a4a5bc3" />

#### Tear down when done
```
terraform destroy
```

## Terraform + libvirt

#### Create main-libvirt.tf 
```
terraform {
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}

# Shared server: your student identifier prefixes all resource names
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "vm_memory" {
  description = "VM memory in KiB"
  type        = number
  default     = 1048576 # 1 GB
}

variable "vm_vcpu" {
  description = "Number of virtual CPUs"
  type        = number
  default     = 4
}
```
- Network (replaces virsh net-define lan.xml + virsh net-start lan)
```
resource "libvirt_network" "lan" {
  name      = "${var.student_name}-lan"
  autostart = true

  forward = {
    mode = "nat"
  }

  ips = [
    {
      address = "192.168.100.1"
      prefix  = 24
      family  = "ipv4"

      dhcp = {
        ranges = [
          {
            start = "192.168.100.100"
            end   = "192.168.100.254"
          }
        ]
      }
    }
  ]
}
```
- Storage pool (replaces virsh pool-define-as default dir /var/lib/libvirt/images)
```
resource "libvirt_pool" "default" {
  name = "${var.student_name}-default"
  type = "dir"

  target = {
    path = "/var/lib/libvirt/images"
    permissions = {
      owner = 64055
      group = 64055
      mode  = "0750"
    }
  }
}
```
- Base image (replaces wget + manual qcow2 download)
```
resource "libvirt_volume" "ubuntu_base" {
  name = "ubuntu-base.qcow2"
  pool = "${var.student_name}-default"

  target = {
    format = {
      type = "qcow2"
    }
  }

  create = {
    content = {
      url = "https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img"
    }
  }

  depends_on = [libvirt_pool.default]
}
```
- VM disk (replaces qemu-img create -b + virt-install --disk)
```
resource "libvirt_volume" "ubuntu_disk" {
  name     = "${var.student_name}-ubuntu-server.qcow2"
  pool     = libvirt_pool.default.name
  capacity = 42949672960 # 40 GB

  target = {
    format = {
      type = "qcow2"
    }
  }

  backing_store = {
    path = libvirt_volume.ubuntu_base.path
    format = {
      type = "qcow2"
    }
  }
}
```
- VM domain (replaces virt-install)
```
resource "libvirt_domain" "ubuntu_server" {
  name   = "${var.student_name}-ubuntu-server"
  memory = var.vm_memory
  vcpu   = var.vm_vcpu
  type   = "kvm"

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
  }

  devices = {
    disks = [
      {
        source = {
          volume = {
            pool   = "${var.student_name}-default"
            volume = libvirt_volume.ubuntu_disk.name
          }
        }
        target = {
          bus = "virtio"
          dev = "vda"
        }
        driver = {
          type = "qcow2"
        }
      }
    ]

    interfaces = [
      {
        type  = "network"
        model = { type = "virtio" }
        source = {
          network = {
            network = libvirt_network.lan.name
          }
        }
      }
    ]

    graphics = [
      {
        vnc = {
          auto_port = true
          listen    = "127.0.0.1"
        }
      }
    ]
  }

  running = true
}

output "lan_network_name" {
  value = libvirt_network.lan.name
}

output "vm_name" {
  value = libvirt_domain.ubuntu_server.name
}
```
#### create terraform.tfvars
```
student_name = "carterh"
```

#### AppArmor quick fix
```
sudo vi /etc/libvirt/qemu.conf
```
- find the line with security_driver and set it to "none"
- write and quit
```
sudo systemctl restart libvirtd
```

#### Try it
```
terraform init
terraform plan
terraform apply
```
<img width="1068" height="214" alt="image" src="https://github.com/user-attachments/assets/5c9f4002-698c-4d33-a312-7b146ac8c980" />

```
virsh list --all
```

<img width="844" height="100" alt="image" src="https://github.com/user-attachments/assets/23533d64-71f7-4869-b9c0-6c6d2dd3f6fe" />

```
virsh net-list --all
```

<img width="904" height="105" alt="image" src="https://github.com/user-attachments/assets/2cee55c2-cf23-4abb-8fb5-22fc366dd046" />


## Version Control
```
terraform fmt # formats code
terraform validate # validate syntax
```