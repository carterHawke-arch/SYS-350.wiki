## Terraform Enterprise Build

[Code Here](https://github.com/carterHawke-arch/SYS-350/tree/master/enterprise-build)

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
terraform validate
terraform plan
sudo -v
terraform apply
```

#### Some things I ran into
- **Duplicate blocks:** I pasted the VM section into `main.tf` twice and the `vms` map into tfvars twice. `terraform validate` catches it ("Duplicate resource" or "Attribute redefined"). Found the repeats with `grep -n '^resource\|^output' main.tf` and deleted the second copies.
- **Tainted Windows disks:** the first apply got interrupted mid-copy, so Terraform marked both Windows disk copies tainted and redid them on the next apply.

## Windows Boot Fixes (updated lab guide)

The instructor's updated guide fixed the two Windows problems:
- **Windows Server** sat at the UEFI menu because `win2k25.qcow2` is a **BIOS/MBR** image (checked with `fdisk -l`, it showed `Disklabel type: dos`)
- **Windows 11** looped in Automatic Repair because libvirt's default `qemu64` CPU is missing features Win11 needs

#### win-server profile
`main.tf` (inside `locals`)
```bash
    win-server = {
      image      = var.win_server_image_path
      vcpu       = 2
      memory_mb  = 2048
      disk_bus   = "sata"
      disk_dev   = "sda"
      nic        = "e1000e"
      uefi       = false   # BIOS/MBR image
      loader     = null
      nvram_tmpl = null
      cloud_init = false
    }
```

#### New Windows domain
One resource now handles both Windows VMs. UEFI firmware only attaches when the profile says `uefi = true` (Win11), so Server boots under SeaBIOS.

`main.tf`
```bash
resource "libvirt_domain" "windows" {
  for_each = { for k, v in local.vms : k => v if !v.cloud_init }

  name        = each.key
  memory      = each.value.memory
  memory_unit = "KiB"
  vcpu        = each.value.vcpu
  type        = "kvm"
  autostart   = true
  running     = true

  cpu = {
    mode = "host-passthrough"
  }

  clock = {
    offset = "localtime"
    timer  = [{ name = "hypervclock", present = "yes" }]
  }

  features = {
    acpi = true
    apic = {}
    smm  = each.value.uefi ? { state = "on" } : null
    hyper_v = {
      mode        = "custom"
      relaxed     = { state = "on" }
      vapic       = { state = "on" }
      spinlocks   = { state = "on", retries = 4095 }
      vp_index    = { state = "on" }
      runtime     = { state = "on" }
      synic       = { state = "on" }
      stimer      = { state = "on", direct = { state = "on" } }
      frequencies = { state = "on" }
      tlb_flush   = { state = "on", direct = { state = "on" } }
      ipi         = { state = "on" }
      evmcs       = { state = "on" }
    }
  }

  os = {
    type            = "hvm"
    type_arch       = "x86_64"
    type_machine    = "q35"
    firmware        = each.value.uefi ? "efi" : null
    loader          = each.value.uefi ? each.value.loader : null
    loader_readonly = each.value.uefi ? "yes" : null
    loader_type     = each.value.uefi ? "pflash" : null
    loader_format   = each.value.uefi ? "raw" : null
    nv_ram = each.value.uefi ? {
      nv_ram          = "/var/lib/libvirt/qemu/nvram/${each.key}_VARS.fd"
      template        = each.value.nvram_tmpl
      template_format = "raw"
      format          = "raw"
    } : null
    boot_devices = [{ dev = "hd" }]
  }

  devices = {
    disks = [{
      source = {
        file = {
          file = "/var/lib/libvirt/images/${each.key}.qcow2"
        }
      }
      driver = { type = "qcow2" }
      target = {
        dev = each.value.disk_dev
        bus = each.value.disk_bus
      }
    }]
    interfaces = [{
      model = { type = each.value.nic }
      source = {
        network = { network = libvirt_network.corp.name }
      }
    }]
    graphics = [{
      vnc = { auto_port = true }
    }]
    tpms = [{
      model = "tpm-crb"
      backend = {
        emulator = {
          version = "2.0"
        }
      }
    }]
    serials  = [{ type = "pty" }]
    consoles = [{
      type   = "pty"
      target = { type = "serial", port = 0 }
    }]
  }

  depends_on = [terraform_data.windows_disk]
}
```

| Section | Purpose |
|---|---|
| `for_each ... if !v.cloud_init` | Builds a domain for every Windows VM (BIOS or UEFI), not just UEFI ones |
| `cpu = host-passthrough` | Passes the real CPU through. The default `qemu64` model breaks Windows 11 and Server 2025 |
| `clock` | Windows-style local time plus the Hyper-V clock |
| `features.hyper_v` | Hyper-V enlightenments so Windows runs properly under KVM |
| `features.smm` | Only on for UEFI VMs |
| `os` firmware / loader / `nv_ram` | Only attached when `uefi = true` (Win11). Server boots BIOS |
| `devices.disks` | Attaches the copied golden image from `/var/lib/libvirt/images/` |
| `devices.interfaces` | e1000e NIC on `carter-corp-lan` |
| `devices.graphics` | VNC console |
| `devices.tpms` | TPM 2.0 emulator. Win11 turned on Device Encryption during setup and needs a TPM to boot |
| `depends_on` | Waits for the disk copy before creating the VM |

## Rebuild and Cleanup
The first apply after the change crashed Terraform (a state panic), which left orphan containers, a network, and a volume that Terraform no longer tracked. Fix:

```bash
# orphan containers
docker ps -a --filter name=carter- -q | xargs -r docker rm -f

# orphan libvirt network and volumes
virsh -c qemu:///system vol-delete carter-ubuntu-srv-base.qcow2 --pool carterh-default
virsh -c qemu:///system net-destroy carter-corp-lan
virsh -c qemu:///system net-undefine carter-corp-lan

# cache sudo so the Windows disk copy doesn't time out?
sudo -v
terraform apply
```

| Problem | Fix |
|---|---|
| `already in use` / `already exists` | Leftovers not in state. delete the orphans |
| Tainted `windows_disk` | Terraform re-copies it on the next apply |

## Verification

```bash
virsh -c qemu:///system list --all
virsh -c qemu:///system net-dhcp-leases carter-corp-lan
```

| VM | IP | Hostname |
|---|---|---|
| Windows 11 | 192.168.11.191 | DESKTOP-8QM7O7H |
| Windows Server | 192.168.11.198 | WIN-7A8NTFQTR7H |
| Ubuntu | 192.168.11.143 | carter-ubuntu-srv |

#### VMs running:

#### VM IPs:

## Accessing the VMs

#### Ubuntu (SSH)
From the hypervisor, using the password hashed into cloud-init:
```bash
ssh carter@192.168.11.143
cloud-init status
```

#### Windows (VNC console)
Find each VM's display:
```bash
virsh -c qemu:///system vncdisplay carter-win-srv
virsh -c qemu:///system vncdisplay carter-win11
```

From my laptop, opened a tunnel and left running:
```bash
ssh -L 5902:localhost:5902 -L 5903:localhost:5903 carter@192.168.3.211
```

Then connect a VNC viewer to `127.0.0.1:5902` and `127.0.0.1:5903`. Log in with admin

#### Allow ping and RDP on each Windows VM
Admin PowerShell:
```powershell
# allow ping
New-NetFirewallRule -DisplayName "Allow ICMPv4" -Protocol ICMPv4 -IcmpType 8 -Action Allow

# enable Remote Desktop
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

| Command | Purpose |
|---|---|
| `New-NetFirewallRule ... ICMPv4` | Windows blocks ping by default. This allows echo requests (type 8) |
| `fDenyTSConnections = 0` | Turns Remote Desktop on |
| `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"` | Opens port 3389 in the firewall |


## Verification
```bash
virsh list --all
```

<img width="472" height="150" alt="image" src="https://github.com/user-attachments/assets/dbb80d70-b09c-4dd4-825a-34185d9532d0" />


## Windows 11
<img width="794" height="565" alt="image" src="https://github.com/user-attachments/assets/13ee3df2-6be2-4af9-857b-2ac2465013f4" />

## Windows Server
<img width="1218" height="688" alt="image" src="https://github.com/user-attachments/assets/f1bf5fa7-512b-4400-8ef7-471598f2671a" />

## Ubuntu pinging windows11 and srv
<img width="747" height="443" alt="image" src="https://github.com/user-attachments/assets/1da43780-a2f4-4f75-b139-5d0ec16222e6" />


#### Enable RDP
Admin PowerShell on each Windows VM:

```powershell
# Turn on Remote Desktop
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0

# Open the RDP firewall rules
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

# Confirm it's listening on 3389
Get-NetTCPConnection -LocalPort 3389 -State Listen
```

| Command | Purpose |
|---|---|
| `fDenyTSConnections = 0` | Turns Remote Desktop on |
| `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"` | Opens port 3389 in the Windows firewall |
| `Get-NetTCPConnection -LocalPort 3389 -State Listen` | Confirms RDP is listening (state `Listen` on `0.0.0.0` and `::`) |Then in Remote Desktop 

Connection (`mstsc`):

| VM | Connect to |
|---|---|
| Windows Server | `localhost:13389` |
| Windows 11 | `localhost:13390` |

| Tunnel part | Meaning |
|---|---|
| `-L 13389:192.168.11.198:3389` | Laptop port 13389 → hypervisor → Windows Server's RDP port |
| `-L 13390:192.168.11.191:3389` | Laptop port 13390 → hypervisor → Windows 11's RDP port |
| `carter@192.168.3.211` | The hypervisor the tunnel goes through |

Local ports 13389/13390 are used instead of 3389 to avoid collision.

#### RDP Windows Server:
<img width="781" height="538" alt="image" src="https://github.com/user-attachments/assets/7e30f2a7-b6bc-4929-9729-91ffa26c9c5e" />

#### RDP Windows 11:
<img width="776" height="541" alt="image" src="https://github.com/user-attachments/assets/67fa35db-a5f7-41ea-be7d-e7e42f0556ed" />

## Add/Remove Demo
The whole point of the `services` map is that tfvars controls what runs. To remove a service, comment it out and apply. No `terraform destroy` needed.

#### 1. Comment out code-server
`terraform.tfvars`
```hcl
#  codeserver = {
#    image   = "codercom/code-server:latest"
#    network = "devops"
#    ports   = [{ internal = 8080, external = 9008 }]
#    env = {
#      PASSWORD = "passwd"
#    }
#  }
```

#### 2. Plan
```bash
terraform plan
```
Only `docker_container.service["codeserver"]` is marked for destruction. Nothing else changes.

#### Plan (1 to destroy):

#### 3. Apply
```bash
terraform apply
```

#### Apply (1 destroyed):

#### 4. Verify only code-server is gone
```bash
docker ps | grep carter
```

#### Containers without code-server:
<img width="1273" height="346" alt="image" src="https://github.com/user-attachments/assets/83a79817-c7ed-493a-9682-6873681b7e2e" />

#### 5. Add it back
Uncomment the block, then:
```bash
terraform apply
```

#### Apply (1 added):

#### Containers with code-server back:
<img width="1271" height="382" alt="image" src="https://github.com/user-attachments/assets/23d32e01-b03d-430b-bbcc-eec758cbf56e" />

| Step | Result |
|---|---|
| Comment out `codeserver` + apply | Only `carter-codeserver` destroyed, other containers stay Up |
| Uncomment + apply | `carter-codeserver` recreated |

