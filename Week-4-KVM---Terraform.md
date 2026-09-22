[<> Code](https://github.com/carterHawke-arch/SYS-350)

## New Image
```
wget http://192.168.3.205:3000/win2k25.qcow2 /home/carter/
sudo cp /home/carter/win2k25.qcow /var/lib/libvirt/images/win2k25.qcow
sudo virsh pool-list
sudo virsh pool-refresh <pool_name>
```
## windows server directory
#### main.tf

#### provider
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
#### variables
```
variable "student_name" {
  description = "Your student identifier (e.g., jsmith)"
  type        = string

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "cpu_cores" {
  description = "Number of CPU cores"
  type        = number
  default     = 4
}

variable "ram_size" {
  description = "RAM in KiB (2097152 = 2 GB)"
  type        = number
  default     = 2097152
}

variable "image_path" {
  description = "Path to the qcow2 base image"
  type        = string
  default     = "/opt/images/win2k25.qcow2"
}

variable "vm_name" {
  description = "Name of the virtual machine"
  type        = string
  default     = "dc1"
}
```
#### disk copy
```
resource "terraform_data" "disk" {
  input = {
    name  = "${var.student_name}-${var.vm_name}"
    image = var.image_path
  }

  provisioner "local-exec" {
    command = "sudo cp ${var.image_path} /var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
  }

  provisioner "local-exec" {
    when    = destroy
    command = "sudo rm -f /var/lib/libvirt/images/${self.input.name}.qcow2"
  }
}
```
#### add the domain
```
resource "libvirt_domain" "windows_server" {
  name        = "${var.student_name}-${var.vm_name}"
  type        = "kvm"
  memory      = var.ram_size
  memory_unit = "KiB"
  vcpu        = var.cpu_cores
  autostart   = true

  cpu = {
    mode = "host-passthrough"
  }

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
    boot_devices = [{ dev = "hd" }]
  }

  features = {
    acpi = true
    apic = {}
  }

  devices = {
    disks = [
      {
        source = {
          file = {
            file = "/var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
          }
        }
        driver = { type = "qcow2" }
        target = {
          dev = "sda"
          bus = "sata"
        }
      }
    ]

    interfaces = [
      {
        source = { network = { network = "carterh-lan" } }
        model  = { type = "e1000e" }
      }
    ]

    graphics = [
      {
        spice = {
          auto_port = true
          listen    = "0.0.0.0"
        }
      }
    ]

    serials = [{ type = "pty" }]

    consoles = [
      {
        type   = "pty"
        target = { type = "serial", port = 0 }
      }
    ]
  }

  depends_on = [terraform_data.disk]
}
```
#### outputs
```
output "vm_name" {
  value = "${var.student_name}-${var.vm_name}"
}

output "vnc_display" {
  value = "virsh vncdisplay ${var.student_name}-${var.vm_name}"
}
```
#### create terraform.tfvars
```
student_name = "carterh"
image_path   = "/opt/images/win2k25.qcow2"
cpu_cores    = 4
ram_size     = 2097152
vm_name      = "dc1"
```
## Conversion Sheet

| virt-install Flag | Terraform Argument | Notes |
|---|---|---|
| `--name` | `name` | Direct mapping |
| `--memory` | `memory` | Value in KiB (2097152 = 2 GB) |
| `--vcpus` | `vcpu` | Direct mapping |
| `--disk` / `--cdrom` | `terraform_data` + provisioners + `devices.disks` | Provisioner copies image; domain attaches via devices |
| `--network` | `devices.interfaces` | Use default or custom network |
| `--graphics vnc` | `devices.graphics` with `spice` | Spice with auto_port |
| `--autostart` | `autostart = true` | VM starts with host |