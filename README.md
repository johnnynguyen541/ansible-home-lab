# ansible-home-lab

Sets up Tailscale and a kubeadm Kubernetes cluster on Ubuntu and Raspberry Pi OS (64-bit).

## Getting started

Ansible runs on the Ubuntu machine and sets up the Pi over SSH.

### Ubuntu

```bash
sudo apt install ansible-core
ansible-galaxy collection install -r requirements.yml   # ansible-core leaves these out

cp inventory/hosts.example.yml inventory/hosts.yml   # gitignored
chmod 600 inventory/hosts.yml                        # then fill in real values
```

When Ansible runs on this machine, set `ansible_connection: local` for it in
`inventory/hosts.yml`.

### Raspberry Pi

Flash 64-bit Raspberry Pi OS with SSH turned on (Raspberry Pi Imager → OS
customisation → Services). Then, from the Ubuntu machine:

```bash
ssh-copy-id <user>@<pi-address>   # fill in pi-01's ansible_host and ansible_user first
ansible all -m ping
```

## Run

`-K` asks for your sudo password. If the machines have different ones, set
`ansible_become_password` per host in `inventory/hosts.yml`.

```bash
ansible-playbook playbooks/ssh.yml -K                             # SSH server (Ubuntu)
ansible-playbook playbooks/tailscale.yml -K                       # both machines
ansible-playbook playbooks/tailscale.yml -K --limit ubuntu        # one platform
ansible-playbook playbooks/k8s.yml -K                             # the cluster
ansible-playbook playbooks/site.yml -K                            # everything
```

The Pi reboots once during `k8s.yml` if its memory cgroup was off.

## Layout

| Path | Purpose |
| --- | --- |
| `inventory/hosts.yml` | Real hosts, IPs, users, keys (gitignored) |
| `inventory/group_vars/` | Shared, non-secret settings |
| `playbooks/` | Which groups get which roles |
| `roles/` | The actual setup, organized by function |
