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
# terraform.tfvars (student A: jsmith)
student_name = "jsmith"
web_port     = 8080
ssh_port     = 2222

# terraform.tfvars (student B: mgarcia)
student_name = "mgarcia"
web_port     = 8081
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
terraform plan -var="student_name=jsmith"
terraform apply -var="student_name=jsmith" -var="host_port=8080"
```
#### Verify the container is running
```
docker ps
terraform state list
```
#### Tear down when done
```
terraform destroy -var="student_name=jsmith"
```

## Terraform + libvirt

#### Create main-libvirt.tf with provider block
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
```
#### Add the libvirt_network resource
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
#### Add the libvirt_pool resource