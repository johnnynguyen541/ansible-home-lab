# ansible-home-lab

Sets up SSH, Tailscale, remote desktop and a kubeadm Kubernetes cluster on Ubuntu and Raspberry Pi OS (64-bit).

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
ansible-playbook playbooks/remote-desktop.yml -K                  # RDP (Ubuntu), VNC (Pi)
ansible-playbook playbooks/k8s.yml -K                             # the cluster
ansible-playbook playbooks/site.yml -K                            # everything
```

The Pi reboots once during `k8s.yml` if its memory cgroup was off.

## Connecting from a Mac

At home, connect to a machine's LAN IP. Anywhere else, turn on Tailscale on
the Mac and use the machine's Tailscale name, which is its inventory name
(`ubuntu-server`, `pi-01`).

### Tailscale

Install Tailscale on the Mac from the App Store, from
https://tailscale.com/download/mac, or with `brew install --cask tailscale`.
Open it and sign in with the same account as your tailnet.

`tailscale.yml` connects the servers. Each machine's first run needs a reusable
auth key from https://login.tailscale.com/admin/settings/keys in
`tailscale_auth_key`. Copy the full `tskey-auth-...` value; the short key ID
in the key list won't work. After that you can clear it.

### SSH (Ubuntu)

1. On the Mac, print your public key (create one with `ssh-keygen -t ed25519`
   if it's missing):
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
2. Add it under `ssh_authorized_keys` for the host in `inventory/hosts.yml`, then
   run `ansible-playbook playbooks/ssh.yml -K`.
3. From the Mac, `ssh <user>@<address>` should log in without the server's
   password. A key passphrase prompt is normal.
4. Once that works, set `ssh_password_authentication: false` and run the
   playbook again. It refuses to do this while the user has no keys.

### Remote desktop

`remote-desktop.yml` sets up GNOME Remote Login (RDP) on Ubuntu and wayvnc on
the Pi. TigerVNC doesn't fit: Ubuntu's GNOME is Wayland-only, and Raspberry Pi
OS ships wayvnc.

**Ubuntu**

1. In `inventory/hosts.yml`, set `remote_desktop_rdp_user` and
   `remote_desktop_rdp_password`. This is a login for the connection itself,
   not your Ubuntu account; pick any name and a new password.
2. Run `ansible-playbook playbooks/remote-desktop.yml -K --limit ubuntu`.
3. On the Mac, install **Windows App** (Microsoft, free) from the App Store.
4. Click **+** → **Add PC** and enter the address.
5. Connect. Enter the connection login from step 1, and accept the certificate
   warning: it's self-signed, so it appears on first connect.
6. At the Ubuntu login screen, log in with your normal account.

Remote Login starts its own session. If you're already logged in at the
machine, it offers to **Force Stop** that session, which quits every app in it
(Firefox, terminals, unsaved work). Click Cancel and use Desktop Sharing below
instead, or log out at the machine first.

After the Ubuntu login screen, GNOME hands the connection over to the new
session with a one-time login. Windows App on the Mac may not complete this
hand-off: it asks for credentials again, showing a random username, and then
shows a black screen. If that happens, use Desktop Sharing below, or connect
with FreeRDP, which completes the hand-off:

```bash
brew install freerdp
sdl-freerdp /v:<address> /u:<remote_desktop_rdp_user> /cert:ignore
```

**Ubuntu: share the session you're already logged into (Desktop Sharing)**

Use this when you stay logged in at the machine and want to pick up where you
left off: same apps, same Firefox tabs. It isn't automated by the playbook.

1. On the Ubuntu machine, open **Settings → System → Remote Desktop →
   Desktop Sharing**.
2. Turn on **Desktop Sharing** and **Remote Control**, and set a username and
   password under Login Details. Like Remote Login's, this is a login for the
   connection only.
3. Note the port shown there. It's usually **3390**, because Remote Login
   already uses 3389.
4. In Windows App, click **+** → **Add PC** and enter `<address>:3390`.
5. Connect with the login from step 2.

You see and control the machine's own screen. It has to be unlocked; if it's
locked, unlock it remotely with your Ubuntu password. If ufw is on, allow the
port: `sudo ufw allow 3390/tcp`.

**Raspberry Pi** (needs Raspberry Pi OS with desktop, not Lite)

1. Without a monitor attached, set `remote_desktop_pi_resolution` (for example
   `1920x1080`) for the Pi in `inventory/hosts.yml`.
2. Run `ansible-playbook playbooks/remote-desktop.yml -K --limit pi`.
3. On the Mac, install **RealVNC Viewer** (free) from
   https://www.realvnc.com/en/connect/download/viewer/
4. Enter the address and log in with the Pi's username and password.

macOS's built-in Screen Sharing usually can't connect to wayvnc because it
doesn't support wayvnc's encryption, so use RealVNC Viewer.

## Layout

| Path | Purpose |
| --- | --- |
| `inventory/hosts.yml` | Real hosts, IPs, users, keys (gitignored) |
| `inventory/group_vars/` | Shared, non-secret settings |
| `playbooks/` | Which groups get which roles |
| `roles/` | The actual setup, organized by function |
