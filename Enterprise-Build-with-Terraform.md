## Terraform Enterprise Build

Create a working directory to hold main.tf and terraform.tf

```
enterprise-build/
├── main.tf
├── terraform.tfvars
```

#### Building main.tf
`main.tf`
```bash
# main.tf: Phase 1, providers and student_name

terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }
  }
}

provider "docker" {
  # Local Docker daemon on the hypervisor host. No extra config needed.
}

provider "libvirt" {
  uri = "qemu:///system"
}

variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}
```

| Block | Type | Purpose |
|---|---|---|
| `terraform` | Settings | Declares the three required providers and their version constraints: `kreuzwerker/docker` (-> 3.0), `dmacvicar/libvirt` (-> 0.9), and `hashicorp/tls` (-> 4.0). |
| `provider "docker"` | Provider | Connects Terraform to the local Docker daemon on the hypervisor host. No extra config needed. |
| `provider "libvirt"` | Provider | Connects Terraform to KVM through `qemu:///system`, the same URI `virsh` uses. |
| `variable "student_name"` | Variable | Your student identifier, used as the `${var.student_name}-` prefix on every named resource. Validation enforces 2-10 lowercase letters. |

Initialize providers and create .terraform.lock.hcl
```bash
terraform init
```

#### Variables and Locals
`main.tf`
```bash
# main.tf: Phase 2, variables and locals

variable "services" {
  description = "Docker services on the host. Key = short name (gitea, wordpress)."
  type = map(object({
    image   = string
    network = string
    ports   = optional(list(object({
      internal = number
      external = number
    })), [])
    env = optional(map(string), {})
  }))
  default = {}
}

variable "vms" {
  description = "KVM virtual machines. Key = domain name (prefix with student_name)."
  type = map(object({
    os        = string
    memory_mb = optional(number)
    vcpu      = optional(number)
  }))
  default = {}

  validation {
    condition = alltrue([
      for v in values(var.vms) :
      contains(["win-server", "win11", "ubuntu-server"], v.os)
    ])
    error_message = "OS must be one of: win-server, win11, ubuntu-server"
  }
}

variable "networks" {
  description = "Docker network segments. Each becomes student_name-NAME-net"
  type        = list(string)
  default     = ["devops", "internal", "web"]
}

variable "corp_octet" {
  description = "Third octet of the KVM NAT subnet (192.168.CORP_OCTET.0/24). Student A: 50. Student B: 51."
  type        = number
  default     = 11

  validation {
    condition     = var.corp_octet >= 1 && var.corp_octet <= 254
    error_message = "corp_octet must be between 1 and 254."
  }
}

variable "cloud_image_path" {
  description = "Path to the Ubuntu cloud image on the hypervisor host"
  type        = string
  default     = "/opt/images/ubuntu-26.04-server-cloudimg-amd64.img"
}

variable "win_server_image_path" {
  description = "Path to the golden Windows Server qcow2 on the hypervisor host"
  type        = string
  default     = "/opt/images/orig/windows-server-2022.qcow2"
}

variable "win11_image_path" {
  description = "Path to the golden Windows 11 qcow2 on the hypervisor host"
  type        = string
  default     = "/opt/images/orig/aliyah-win11.qcow2"
}

locals {
  os_defaults = {
    win-server = {
      image      = var.win_server_image_path
      vcpu       = 2
      memory_mb  = 2048
      disk_bus   = "sata"
      disk_dev   = "sda"
      nic        = "e1000e"
      uefi       = true
      loader     = "/usr/share/OVMF/OVMF_CODE_4M.ms.fd"
      nvram_tmpl = "/usr/share/OVMF/OVMF_VARS_4M.ms.fd"
      cloud_init = false
    }
    win11 = {
      image      = var.win11_image_path
      vcpu       = 4
      memory_mb  = 4096
      disk_bus   = "sata"
      disk_dev   = "sda"
      nic        = "e1000e"
      uefi       = true
      loader     = "/usr/share/OVMF/OVMF_CODE_4M.ms.fd"
      nvram_tmpl = "/usr/share/OVMF/OVMF_VARS_4M.ms.fd"
      cloud_init = false
    }
    ubuntu-server = {
      image      = var.cloud_image_path
      vcpu       = 2
      memory_mb  = 2048
      disk_bus   = "virtio"
      disk_dev   = "vda"
      nic        = "virtio"
      uefi       = false
      loader     = null
      nvram_tmpl = null
      cloud_init = true
    }
  }

  # Merged VM map: student overrides win, profile defaults fill the rest
  vms = { for name, cfg in var.vms : name => {
    os         = cfg.os
    image      = local.os_defaults[cfg.os].image
    memory     = (coalesce(cfg.memory_mb, local.os_defaults[cfg.os].memory_mb)) * 1024
    vcpu       = coalesce(cfg.vcpu, local.os_defaults[cfg.os].vcpu)
    disk_bus   = local.os_defaults[cfg.os].disk_bus
    disk_dev   = local.os_defaults[cfg.os].disk_dev
    nic        = local.os_defaults[cfg.os].nic
    uefi       = local.os_defaults[cfg.os].uefi
    loader     = local.os_defaults[cfg.os].loader
    nvram_tmpl = local.os_defaults[cfg.os].nvram_tmpl
    cloud_init = local.os_defaults[cfg.os].cloud_init
  } }
}
```
| Block | Type | Purpose |
|---|---|---|
| `variable "services"` | Variable | Map of Docker services (key = short name like `gitea`). Each entry sets image, network segment, and optional ports and env vars. Drives `docker_container.service`. |
| `variable "vms"` | Variable | Map of KVM VMs (key = full domain name). Each entry sets an OS profile plus optional memory and vCPU overrides. Validation limits OS to `win-server`, `win11`, or `ubuntu-server`. |
| `variable "networks"` | Variable | List of Docker network segment names (default `devops`, `internal`, `web`). Each becomes `<student_name>-<name>-net`. |
| `variable "corp_octet"` | Variable | Third octet of the KVM NAT subnet (`192.168.X.0/24`) so two students on one host don't collide. Validated to 1-254. |
| `variable "cloud_image_path"` | Variable | Path to the Ubuntu cloud image on the host. |
| `variable "win_server_image_path"` | Variable | Path to the golden Windows Server qcow2 on the host. |
| `variable "win11_image_path"` | Variable | Path to the golden Windows 11 qcow2 on the host. |
| `locals` | Locals | `os_defaults` stores per-OS hardware profiles (image, vCPU, memory, disk bus, NIC, UEFI/BIOS, cloud-init flag). `local.vms` merges each tfvars VM with its profile using `coalesce()` and converts memory from MB to KiB. |

## terarform.tfvars
```
# terraform.tfvars: student (carter)

student_name = "carter"

# Docker segments. Each becomes jsmith-NAME-net
networks = ["devops", "internal", "web"]

# KVM NAT subnet third octet. Student A uses 50, Student B uses 51.
corp_octet = 50

# services and vms are added in Lessons 4-6
# services = { ... }
# vms      = { ... }

services = {
  gitea = {
    image   = "gitea/gitea:latest"
    network = "devops"
    ports = [
      { internal = 9000, external = 9000 }
    ]
  }
}
```

Create or edit `terraform.tfvars`. Set your real `student_name`, your `networks` list, and your `corp_octet`.

## Docker Networks & Gitea

- Create Docker networks from the networks list
- Drive docker_container from the services map
- Deploy Gitea as the first single-container service
- Verify with terraform plan, apply, and docker ps

`main.tf`
```bash
resource "docker_network" "segment" {
  for_each = toset(var.networks)

  name   = "${var.student_name}-${each.value}-net"
  driver = "bridge"
}

resource "docker_container" "service" {
  for_each = var.services

  name  = "${var.student_name}-${each.key}"
  image = each.value.image

  networks_advanced {
    name = "${var.student_name}-${each.value.network}-net"
  }

  dynamic "ports" {
    for_each = each.value.ports
    content {
      internal = ports.value.internal
      external = ports.value.external
    }
  }

  env = [for k, v in each.value.env : "${k}=${v}"]

  restart = "unless-stopped"
}
```

| Block | Type | Purpose |
|---|---|---|
| `docker_network.segment` | Resource (`for_each`) | Creates one bridge network per entry in `var.networks` to segment the Docker services. |
| `docker_container.service` | Resource (`for_each`) | Creates one container per entry in `var.services`, attaches it to its segment network, and uses dynamic blocks for ports and a `for` expression for env vars. Restart policy is `unless-stopped`. |

#### Plan and apply
```bash
terraform plan
terraform apply
```
## Verify
```bash
# Containers running
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
```
<img width="990" height="92" alt="image" src="https://github.com/user-attachments/assets/ed2202c1-df43-431f-a01b-9c1c16120664" />

```bash
# Networks created
docker network ls --filter name=carter
```
<img width="677" height="105" alt="image" src="https://github.com/user-attachments/assets/604e180f-d33c-40bc-9bcf-ea304d81340a" />

## Gitea
```bash
# Browser: open the Gitea URL on your host IP
# http://192.168.3.211:9000   (carter)
```

## Wordpress and MySQL
`terraform.tfvars`
```bash
# terraform.tfvars: extend services

services = {
  gitea = {
    image   = "gitea/gitea:latest"
    network = "devops"
    ports = [{ internal = 3000, external = 9000 }]
  }

  mysql = {
    image   = "mysql:8.0"
    network = "web"
    ports = [{ internal = 3306, external = 9006 }]
    env = {
      MYSQL_ROOT_PASSWORD = "rootpass"
      MYSQL_DATABASE      = "wordpress"
      MYSQL_USER          = "wpuser"
      MYSQL_PASSWORD      = "wppass"
    }
  }

  wordpress = {
    image   = "wordpress:latest"
    network = "web"
    ports = [{ internal = 80, external = 3007 }]
    env = {
      WORDPRESS_DB_HOST     = "carter-mysql"
      WORDPRESS_DB_USER     = "wpuser"
      WORDPRESS_DB_PASSWORD = "wppass"
      WORDPRESS_DB_NAME     = "wordpress"
    }
  }
}
```

#### Apply and verify
```bash
terraform apply
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```
<img width="890" height="144" alt="image" src="https://github.com/user-attachments/assets/926a24c7-28cd-465c-80dd-05997c0adead" />

```
# Browser: WordPress setup wizard
# http://192.168.3.211:9007   (carter)
```

If the browser shows a database error, the usual cause is a mismatch between `WORDPRESS_DB_HOST` and the actual MySQL container name. Run `docker ps --format '{{.Names}}'` and compare. WordPress also needs a minute after MySQL starts before the wizard succeeds.

## Network Isolation test

Containers on `carter-devops-net` cannot reach containers on `carter-web-net`. Test it from Gitea:
```bash
# From the host: get the MySQL container IP on the web segment
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' carter-mysql

# Try to reach MySQL from a container on a different network
docker run --rm --network carter-devops-net curlimages/curl \
  curl -m 3 http://172.18.0.2:9306 || echo "Blocked (expected)"
```
<img width="1142" height="247" alt="image" src="https://github.com/user-attachments/assets/558feb16-6510-44ee-9048-2c00518bd7a6" />

## Apply Pattern to remaining services

`terraform.tfvars`
```bash
# terraform.tfvars: extend services
services = {
  # ...existing gitea, mysql, wordpress...

  drawio = {
    image   = "jgraph/drawio:latest"
    network = "devops"
    ports   = [{ internal = 8080, external = 9001 }]
  }

  vaultwarden = {
    image   = "vaultwarden/server:latest"
    network = "internal"
    ports   = [{ internal = 80, external = 9002 }]
    env = {
      ADMIN_TOKEN                    = "labadmintoken"
      I_REALLY_WANT_VOLATILE_STORAGE = "true"
    }
  }

  stirlingpdf = {
    image   = "frooodle/s-pdf:latest"
    network = "internal"
    ports   = [{ internal = 8080, external = 9003 }]
  }

  privatebin = {
    image   = "privatebin/nginx-fpm-alpine:latest"
    network = "internal"
    ports   = [{ internal = 8080, external = 9004 }]
  }
 
  grafana = {
    image   = "grafana/grafana:latest"
    network = "devops"
    ports   = [{ internal = 3000, external = 9005 }]
    env = {
      GF_SECURITY_ADMIN_PASSWORD = "passwd"
    }
  }

  codeserver = {
    image   = "codercom/code-server:latest"
    network = "devops"
    ports   = [{ internal = 8080, external = 9008 }]
    env = {
      PASSWORD = "passwd"
    }
  }
}
```

| Service | Image | Segment | Internal | External (A) |
|---|---|---|---|---|
| Gitea | `gitea/gitea:latest` | devops | 3000 | 9000 |
| Draw.io | `jgraph/drawio:latest` | devops | 8080 | 9001 |
| Vaultwarden | `vaultwarden/server:latest` | internal | 80 | 9002 |
| StirlingPDF | `frooodle/s-pdf:latest` | internal | 8080 | 9003 |
| PrivateBin | `privatebin/nginx-fpm-alpine:latest` | internal | 8080 | 9004 |
| MySQL | `mysql:8.0` | web | 3306 | 9006 |
| WordPress | `wordpress:latest` | web | 80 | 9007 |
| 2 more: | from [selfh.st/apps](https://selfh.st/apps/) | ------- | ---- | ---- |
| Grafana | `grafana/grafana:latest` | devops | 3000 | 9005 |
| code-server | `codercom/code-server:latest` | devops | 8080 | 9008 |

<img width="764" height="216" alt="image" src="https://github.com/user-attachments/assets/266d29ea-11cf-492b-bb0f-7df8c60657f8" />

## Container Functionality Screenshots
#### Gitea:
<img width="887" height="220" alt="image" src="https://github.com/user-attachments/assets/b76076c6-feca-4439-8206-dfaa0c850fd2" />

#### Draw.io:
<img width="850" height="199" alt="image" src="https://github.com/user-attachments/assets/274c1f40-9d45-467d-8e1b-6da5a0fb0379" />

#### Vaultwarden:
<img width="900" height="176" alt="image" src="https://github.com/user-attachments/assets/343ebeb4-2f25-4d8e-83b1-ef6fa39de4c0" />

#### StirlingPDF:
<img width="906" height="503" alt="image" src="https://github.com/user-attachments/assets/7005a0a6-4335-4600-bffc-19874f1b266d" />

#### PrivateBin:
<img width="904" height="214" alt="image" src="https://github.com/user-attachments/assets/aa23ddd7-fa16-4a8f-b14f-9bc264e192b5" />

#### MySQL:
See Wordpress ->
#### WordPress:
<img width="909" height="174" alt="image" src="https://github.com/user-attachments/assets/2f8a61f8-dc28-400c-b8f4-689f0647f6f6" />

#### Grafana:
<img width="905" height="481" alt="image" src="https://github.com/user-attachments/assets/83872b51-8918-4090-94bc-47d10f4724a2" />

#### code-server:
<img width="910" height="375" alt="image" src="https://github.com/user-attachments/assets/d90e662c-6607-4012-9372-9540eba8d3b0" />

## KVM and Cloud-Init

- Create the NAT network for the corporate LAN segment
- How `cloud-init` works on first boot: user-data, passwords, SSH keys
- Author `cloud-init-server.yaml` for the Ubuntu guest
- Build volumes and cloud-init disks with `for_each`
- Copy Windows golden images and define all three domains

All three VMs sit on one NAT network. The third octet comes from `corp_octet` so two students on one host use different subnets:

`main.tf`
```bash
# main.tf: Phase 4, libvirt network, cloud-init, volumes, domains

resource "libvirt_network" "corp" {
  name      = "${var.student_name}-corp-lan"
  autostart = true

  forward = {
    mode = "nat"
  }

  ips = [{
    address = "192.168.${var.corp_octet}.1"
    prefix  = 24
    family  = "ipv4"
    dhcp = {
      ranges = [{
        start = "192.168.${var.corp_octet}.100"
        end   = "192.168.${var.corp_octet}.254"
      }]
    }
  }]
}
```

- Terraform's `libvirt_cloudinit_disk` resource builds a small ISO and attaches it to the VM. That ISO holds three logical files:

| File | Source in Terraform | What It Carries |
|---|---|---|
| `user-data` | `user_data = templatefile("cloud-init-server.yaml", ...)` | Your YAML: users, passwords, SSH keys, packages, commands |
| `meta-data` | `meta_data = yamlencode({...})` | Instance ID and local hostname |
| `network-config` | Optional (DHCP is the default on these VMs) | Static network settings if you need them |

- Before creating cloud-init-server.yaml, generate a SHA-512 hash on the hypervisor host. openssl passwd -6 prompts for the password and prints the hash:

`cloud-init-server.yaml`
```bash
# users block: hash goes in hashed_passwd
users:
  - default
  - name: ${student_name}
    lock_passwd: false
    hashed_passwd: $6$rounds=65536$sys350salt$K3f...longhash...==
    ssh_authorized_keys:
      - ${ssh_public_key}

ssh_pwauth: true

# runcmd: chpasswd -e accepts an already-hashed password
runcmd:
  - echo 'root:$6$rounds=65536$sys350salt$K3f...longhash...==' | chpasswd -e
  - systemctl restart sshd
```

| Block | Type | Purpose |
|---|---|---|
| `libvirt_network.corp` | Resource | NAT network `carter-corp-lan` for all three VMs, gateway `.1`, DHCP `.100` to `.254` on `192.168.50.0/24`. |
| `tls_private_key.deploy` | Resource | ED25519 SSH keypair. The public key goes into cloud-init. |
| `output "deploy_private_key_pem"` | Output | The private key (sensitive), exported with `terraform output -raw` for key-based SSH. |
| `libvirt_cloudinit_disk.init` | Resource (`for_each`, Ubuntu only) | Builds the cloud-init ISO from `cloud-init-server.yaml` plus per-VM meta-data. |
| `libvirt_volume.ubuntu_base` | Resource (`for_each`, Ubuntu only) | Base qcow2 volume from the Ubuntu cloud image. |
| `libvirt_volume.vm_disk` | Resource (`for_each`, Ubuntu only) | 20 GB copy-on-write disk backed by the base volume. |
| `terraform_data.windows_disk` | Resource (`for_each`, Windows only) | Copies the golden Windows image with `sudo cp` and removes the copy on destroy. |
| `libvirt_domain.windows` | Resource (`for_each`, UEFI VMs) | Windows VMs: q35, UEFI with OVMF, SATA disk, e1000e NIC on the corp LAN. |
| `libvirt_domain.ubuntu` | Resource (`for_each`, cloud-init VMs) | Ubuntu VM: q35, BIOS, virtio disk, cloud-init ISO as a CD-ROM, virtio NIC. |
| `output "docker_services"` | Output | Container name, image, network, and ports for every service. |
| `output "kvm_vms"` | Output | Memory and vCPU summary for the Ubuntu VM. |
| `output "corp_network"` | Output | Name of the KVM NAT network. |

## terraform.tfvars: Images and VMs
Images are all in `/opt/images/`. The Ubuntu one is the **cloud image**, not the live-server installer ISO (I learned that the hard way). The ISO has no cloud-init, so it won't work here.
```bash
# VM images
cloud_image_path      = "/opt/images/ubuntu-cloud-srv"
win_server_image_path = "/opt/images/win2k25.qcow2"
win11_image_path      = "/opt/images/win11.qcow2"

# KVM virtual machines
vms = {
  "carter-win-srv" = {
    os = "win-server"
  }
  "carter-win11" = {
    os = "win11"
  }
  "carter-ubuntu-srv" = {
    os        = "ubuntu-server"
    memory_mb = 2048
    vcpu      = 1
  }
}
```

Check that Terraform resolves the right image paths:
```bash
terraform console
> local.vms["carter-ubuntu-srv"].image
> local.vms["carter-win-srv"].image
> local.vms["carter-win11"].image
```

#### Validate, plan, apply
```bash
terraform init
terraform validate
terraform plan
sudo -v
terraform apply
```

#### Some things I ran into
- **Duplicate blocks:** I pasted the VM section into `main.tf` twice and the `vms` map into tfvars twice. `terraform validate` catches it ("Duplicate resource" or "Attribute redefined"). Found the repeats with `grep -n '^resource\|^output' main.tf` and deleted the second copies.
- **Tainted Windows disks:** the first apply got interrupted mid-copy, so Terraform marked both Windows disk copies tainted and redid them on the next apply. `sudo -v` before applying keeps `sudo cp` from hanging on a password prompt.

## Verification
```bash
virsh -c qemu:///system list --all
```
#### VMs running:
`carter-win-srv` and `carter-win11` are up and running. (`ubuntu-server` in that list isn't mine.)

> **🚧 In progress:** The Ubuntu VM (`carter-ubuntu-srv`) hasn't been created yet. The apply failed with `Storage pool 'default' not found`, since this host doesn't have a libvirt storage pool named `default`, and the Ubuntu volumes need one. Next up: figure out the default pool (`virsh pool-list --all`), re-apply to create the Ubuntu VM, then finish the cloud-init, SSH, and ping checks below.

