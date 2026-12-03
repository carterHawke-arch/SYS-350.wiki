## Ansible and Windows (Module 11 Enrichment)

[Code Here](https://github.com/carterHawke-arch/automation-pd/tree/master/ansible-windows)

In this lab Terraform builds two Windows VMs and writes the Ansible inventory for them. Ansible then connects over WinRM, turns the Server Core VM into a domain controller for `carter.local`, and joins the Windows 11 VM to that domain.

```
automation-pd/
└── ansible-windows/
    ├── main.tf
    ├── terraform.tfvars
    ├── .gitignore
    ├── tests/smoke.sh
    └── ansible/
        ├── build-domain.yml
        ├── join-domain.yml
        ├── inventory.ini
        ├── group_vars/all.yml
        ├── group_vars/windows.yml
        ├── host_vars/dc.yml
        └── host_vars/client.yml
```

| Host | VM | IP | Role |
|---|---|---|---|
| `dc` | `carter-win2025core` | 192.168.122.20 | Domain controller |
| `client` | `carter-win11` | 192.168.122.21 | Domain member |

## Terraform Handoff

`main.tf` builds both VMs from the golden images and pins each one to a static IP. At the end of `terraform apply`, it writes `ansible/inventory.ini`.

<img width="819" height="424" alt="image" src="https://github.com/user-attachments/assets/7f3d82fa-db25-4b9c-888e-30b9fa6351da" />

The inventory groups the hosts and passes shared values like `ad_domain` and `dc_ip` to every playbook. It's generated, so I never edit it by hand.

<img width="884" height="694" alt="image" src="https://github.com/user-attachments/assets/c9b20b5b-7d5e-4968-aac0-c0729485ab5a" />

| File | What It Holds |
|---|---|
| `group_vars/all.yml` | Domain and safe mode passwords |
| `group_vars/windows.yml` | WinRM settings: ntlm, http, port 5985 |
| `host_vars/dc.yml` | DC login: `Administrator@carter.local` |
| `host_vars/client.yml` | Client login: `carter\Administrator` |

## WinRM Bootstrap

Ansible can't reach a guest until WinRM is on. I opened each console with TigerVNC and ran:

```powershell
Enable-PSRemoting -Force -SkipNetworkProfileCheck
New-NetFirewallRule -DisplayName WinRM-Any -Direction Inbound -Protocol TCP -Action Allow -LocalPort 5985 -Profile Any
```

### DC
WinRM was already on in the Server image, so the first command printed nothing.

<img width="967" height="448" alt="image" src="https://github.com/user-attachments/assets/cf60a8ff-b22d-46e6-b7c3-b4708c2a1e45" />

### Client
WinRM started off on Windows 11, so the command turned it on.

<img width="780" height="171" alt="image" src="https://github.com/user-attachments/assets/80913b77-e9e9-4b9d-9afb-2c300cb9a670" />

<img width="1067" height="485" alt="image" src="https://github.com/user-attachments/assets/b2bb9381-ab9b-4f3b-a67b-31f1052f4e22" />

### Port Check
Port 5985 answered on both guests.

<img width="842" height="71" alt="image" src="https://github.com/user-attachments/assets/b59dedc6-00e6-4fa3-b4dc-0a8686a15f9a" />

### Why the Flags Matter
- **`-SkipNetworkProfileCheck`:** `Enable-PSRemoting` won't run on a Public network, and the lab NIC is usually Public. Firewall rules also depend on the network profile, which changes to Domain after promotion, so the `WinRM-Any` rule uses `-Profile Any` to keep 5985 open either way.
- **`LocalAccountTokenFilterPolicy`:** `Enable-PSRemoting` sets this so a local admin gets full rights over a remote login. Without it, `win_ping` works but other modules fail. That's what let Ansible manage the client as `champuser` before the join.

## First Contact

`win_ping` checks that Ansible can log in and run PowerShell. Before the domain existed, I passed the image logins with `-e`.

<img width="886" height="249" alt="image" src="https://github.com/user-attachments/assets/23961a93-d8e5-4d54-97b4-43576b313c6c" />

`-a` passes an argument to a module. This returned the DC's random install name. The `dc` group/host warning is expected.

<img width="886" height="103" alt="image" src="https://github.com/user-attachments/assets/13df076a-6d1b-4478-8b83-1d18919d6e17" />

## Building the Domain

`build-domain.yml` runs only on the DC, in this order:

| play | Why |
|---|---|
| Rename to `dc` | The DC's name is locked in when the forest is created |
| Enable Administrator | It becomes the domain admin account |
| Point DNS at itself | Promotion fails if the DC can't resolve through itself |
| Install AD DS and DNS | The roles the domain needs |
| Create the forest | Builds `carter.local` |
| Open AD ports | Rules must cover the Domain profile after promotion |
| Verify | Fails the play if the domain isn't `carter.local` |

The run finished with `failed=0`. I only ran it once, since running the forest task again can break the domain.

<img width="883" height="522" alt="image" src="https://github.com/user-attachments/assets/fc6efe89-6be4-4425-bda9-247e3b2ed54f" />

The verify text doesn't print by default, so I checked it with an ad-hoc command using the new domain login. `DomainRole=5` means domain controller.

<img width="884" height="106" alt="image" src="https://github.com/user-attachments/assets/36ee0575-b262-4659-b88b-95f3032ddd2c" />

## Joining Windows 11

`join-domain.yml` runs only on the client, in this order:

| play | Why |
|---|---|
| Rename to `client` | Renaming after the join leaves stale records |
| Point DNS at the DC | The client finds the domain through DNS |
| Join the domain | Uses the domain Administrator |
| Reboot (20 min timeout) | The module's built-in 10-minute wait is too short |
| Verify | Fails the play if the client isn't joined |

### First Run
The join shows `changed`.

<img width="884" height="425" alt="image" src="https://github.com/user-attachments/assets/2ec02eb0-01a8-46bd-ac73-2bd4fd76f8ea" />

### Second Run
This run logged in as `carter\Administrator`. The join shows `ok` because the client is already joined.

<img width="882" height="413" alt="image" src="https://github.com/user-attachments/assets/52587167-13fe-4221-8776-2e8ff1bc5638" />

## Verification

<img width="884" height="337" alt="image" src="https://github.com/user-attachments/assets/b63720ea-b1d3-4201-b6c4-ec71dae10b82" />

<img width="807" height="166" alt="image" src="https://github.com/user-attachments/assets/1ac45568-d26c-469f-ba8c-8f120b72e5fa" />

<img width="885" height="99" alt="image" src="https://github.com/user-attachments/assets/4b19193d-18c9-478e-9977-32207d4172e3" />

<img width="492" height="279" alt="image" src="https://github.com/user-attachments/assets/69301bc5-9768-4afe-bfc8-3d7ab3c0cb41" />

---

| Problem | Fix |
|---|---|
| The guide only includes part of `main.tf` | Used my CI/CD `main.tf` and swapped its Docker Windows containers for KVM VMs |
| No `default` network on the server | Terraform creates `carter-ad` |
| DC wouldn't boot ("No bootable option") | The Server image is BIOS, so the DC boots BIOS and Windows 11 boots UEFI |
| No display for `virt-viewer` | Switched to VNC and used TigerVNC through an SSH tunnel |
| Old `smoke.sh` checked Docker containers | Rewrote it to check the VMs, WinRM, AD ports and `win_ping` |
| DC login changes during promotion | Set the domain password to the image password |

## Reflection

Most of my problems weren't in the playbooks. They were ... missing network, a disk that wouldn't boot, and a console I couldn't open. Each error pointed to the cause once I looked in the right place. Checking port 5985 before running Ansible showed me whether a problem was the login or the playbook. Having Terraform write the inventory also meant the playbooks never needed a hardcoded IP.