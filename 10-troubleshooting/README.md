# Proxmox Homelab – Troubleshooting Handbook

## 1. Purpose

This document records common troubleshooting procedures for the Proxmox DevOps homelab.

The objective is to develop a systematic approach to diagnosing infrastructure problems across:

- Proxmox and virtual machines
- Linux networking
- SSH authentication
- Ansible connectivity
- Kubernetes nodes
- DNS and internet connectivity

The guiding principle is:

**Identify the failing layer before attempting a fix.**

---

## 2. Homelab Infrastructure

### VM inventory

| VM ID | Hostname | Role |
|---|---|---|
| 100 | ubuntu-devops-01 | Ansible controller |
| 101 | ubuntu-devops-02 | Supporting Linux |
| 102 | ubuntu-devops-03 | Docker/Web |
| 110 | k8s-control-01 | Kubernetes control plane |
| 111 | k8s-worker-01 | Kubernetes worker |
| 112 | k8s-worker-02 | Kubernetes worker |

### Network architecture

| Component | Address |
|---|---|
| GL.iNet router | 192.168.8.1 |
| Proxmox host | 192.168.8.102 |
| Ansible controller | 192.168.8.212 (observed) |
| Other VMs | Check GL.iNet DHCP client list |

Proxmox networking:

- `nic0`: Physical Ethernet interface.
- `vmbr0`: Linux bridge connecting the physical interface and VM virtual NICs.
- Proxmox management IP belongs to `vmbr0`.
- `nic0` does not require its own IP address when operating as the bridge port.

---

## 3. Troubleshooting Methodology

Follow this order when investigating an issue:

1. Identify the affected machine or service.
2. Read the complete error message.
3. Check whether the machine is running.
4. Check IP configuration.
5. Test network connectivity.
6. Check routing and DNS.
7. Check whether the required service is listening.
8. Investigate authentication and permissions.
9. Test the application or automation layer.
10. Document the root cause and resolution.

Avoid changing multiple things simultaneously.

---

## 4. Proxmox Troubleshooting

### List virtual machines

Run on the Proxmox host:

```bash
qm list
```

### Check a VM's status

```bash
qm status 100
```

### Restart a VM

```bash
qm reboot 100
```

### Check QEMU Guest Agent

```bash
qm agent 100 ping
```

### Retrieve guest operating system information

```bash
qm agent 100 get-osinfo
```

### Retrieve guest network interfaces

```bash
qm guest cmd 100 network-get-interfaces
```

### Execute a command inside a VM

```bash
qm guest exec 100 -- /usr/bin/id
```

The QEMU Guest Agent can execute commands inside a VM without requiring an interactive Linux login, provided it is installed and running.

---

## 5. Linux Networking Troubleshooting

Run these commands inside the affected Linux VM.

### Check IP addresses

```bash
ip -br addr
```

### Check routing table

```bash
ip route
```

### Test the router

```bash
ping -c 4 192.168.8.1
```

### Test another VM

```bash
ping -c 4 <VM-IP>
```

### Test internet connectivity by IP

```bash
ping -c 4 8.8.8.8
```

### Test DNS resolution

```bash
getent hosts google.com
```

### Inspect listening ports

```bash
ss -tulpn
```

### Common networking errors

| Error | Possible cause |
|---|---|
| Network is unreachable | Missing or incorrect route |
| Destination Host Unreachable | Routing or connectivity problem |
| Request timed out | Firewall, routing or unreachable destination |
| Temporary failure in name resolution | DNS problem |
| Connection refused | Service not listening or rejecting connections |

---

## 6. SSH Troubleshooting

SSH has two separate security concepts:

- Host keys: identify the remote server.
- User authentication keys: prove the client's identity.

These must not be confused.

### Check SSH client keys

```bash
ls -la ~/.ssh/
```

### Check available SSH agent identities

```bash
ssh-add -l
```

### Test SSH connectivity with verbose output

```bash
ssh -v devops@<VM-IP>
```

### Explicitly specify a private key

```bash
ssh -i ~/.ssh/id_ed25519 devops@<VM-IP>
```

### Check authorised public keys on the VM

```bash
cat ~/.ssh/authorized_keys
```

### Check SSH service status

```bash
sudo systemctl status ssh
```

### Common SSH errors

| Error | Meaning |
|---|---|
| Permission denied (publickey) | Client key not authorised or wrong identity |
| Connection timed out | Network or firewall issue |
| Connection refused | SSH service unavailable |
| Host key verification failed | Remote host identity does not match saved record |
| Authenticity of host cannot be established | Host key has not yet been trusted under this address |

### Important: SSH host key verification

After moving VMs to a different network, their IP addresses may change.

SSH may request confirmation of a host's identity again.

Before trusting a new host key:

1. Confirm the IP belongs to the expected VM.
2. Verify its fingerprint through a trusted channel, such as the VM console.
3. Only then accept and save the host key.

`ssh-keyscan` can collect host keys, but does not independently verify that they belong to the intended server.

---

## 7. Ansible Troubleshooting

Ansible controller:

- VM ID: 100
- Hostname: ubuntu-devops-01
- Working directory: `~/ansible-lab`
- Inventory: `inventory.ini`

### Inspect inventory

```bash
cat inventory.ini
```

### Display inventory graph

```bash
ansible-inventory -i inventory.ini --graph
```

### List managed hosts

```bash
ansible all -i inventory.ini --list-hosts
```

### Test all managed hosts

```bash
ansible all -i inventory.ini -m ping
```

### Run with verbose debugging

```bash
ansible all -i inventory.ini -m ping -vvv
```

### Test one host

```bash
ansible <hostname> -i inventory.ini -m ping
```

### Check Ansible version

```bash
ansible --version
```

### Common Ansible errors

| Error | Investigation |
|---|---|
| UNREACHABLE | Check IP, routing and SSH |
| Permission denied (publickey) | Check SSH identity and authorised keys |
| Host key verification failed | Verify and update trusted host keys |
| Could not resolve hostname | Check inventory hostname and DNS |
| FAILED | SSH may work, but the requested task failed |

Ansible's `ping` module tests connectivity and Python execution on the managed host. It is not the same as the ICMP network ping command.

---

## 8. Today's Incident: Network Migration and SSH Recovery

### Incident

After moving the Proxmox server from the previous Windows ICS network to the GL.iNet router, the virtual machines received new IP addresses.

This caused SSH and Ansible connectivity issues.

### Symptoms

- Old VM IP addresses were no longer valid.
- SSH authentication from Proxmox root failed.
- VM console access was available, but the Linux password was forgotten.
- Ansible reported SSH host authenticity prompts for new IP addresses.
- Interactive host-key prompts conflicted when Ansible ran multiple connections concurrently.

### Root cause

There were multiple independent issues:

1. VM IP addresses changed after the network migration.
2. Proxmox root and the HP laptop used different SSH private keys.
3. The Proxmox root RSA public key was not authorised for the VM's `devops` account.
4. SSH had saved host identities under previous IP addresses.
5. Ansible inventory still needed to reflect the new network addresses.

### Recovery process

1. Verified that all VMs were running using `qm list`.
2. Identified VM100 as the Ansible controller.
3. Used the Proxmox web console to inspect the VM.
4. Identified that the HP laptop held the existing `proxmox-homelab` SSH private key.
5. Reconnected from the HP laptop using the existing key.
6. Updated Ansible inventory with the current VM addresses.
7. Resolved new SSH host-key prompts.
8. Re-ran the Ansible ping test.
9. Confirmed successful connectivity to all inventory hosts.

### Lessons learned

- Keep SSH private keys in a secure and accessible location.
- Understand which client machine owns each private key.
- Keep VM IP addresses stable through DHCP reservations or static addressing.
- Update Ansible inventory after network changes.
- Understand the difference between SSH host keys and user authentication keys.
- Use verbose debugging before modifying authentication settings.
- Keep an offline copy of important recovery procedures.

---

## 9. Kubernetes Node Troubleshooting

### Check node connectivity from Ansible

```bash
ansible k8s -i inventory.ini -m ping
```

Replace `k8s` with the actual inventory group name if different.

### Check kubelet

```bash
sudo systemctl status kubelet
```

### Check containerd

```bash
sudo systemctl status containerd
```

### Check Kubernetes node status

```bash
kubectl get nodes -o wide
```

### Check pods

```bash
kubectl get pods -A
```

### Check cluster events

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

### Check node resources

```bash
free -h
df -h
```

---

## 10. Offline Troubleshooting Toolkit

When internet access is unavailable, use local documentation and installed command help.

### Linux manual pages

```bash
man ssh
man ip
man systemctl
man journalctl
```

### Command help

```bash
ssh -h
ansible --help
qm help
```

### Ansible documentation

```bash
ansible-doc ping
ansible-doc command
ansible-doc copy
```

### Useful local logs

```bash
journalctl -xe
journalctl -u ssh -n 50
journalctl -u kubelet -n 50
journalctl -u containerd -n 50
```

---

## 11. Incident Documentation Template

For every new incident, record:

### Incident title

**Date:**

**Affected machine/service:**

**Symptoms:**

**Error message:**

**Initial observations:**

**Diagnostic commands:**

**Root cause:**

**Resolution:**

**Verification:**

**Preventive action:**

---

## 12. Operating Principles

1. Diagnose before changing configuration.
2. Change one thing at a time.
3. Preserve existing SSH keys unless replacement is necessary.
4. Never expose private SSH keys in Git.
5. Verify IP addresses before changing inventory.
6. Confirm service health after every repair.
7. Document incidents while the details are fresh.
8. Prefer repeatable, automated recovery procedures over manual guesswork.

**Goal:** Build the ability to independently diagnose, troubleshoot and recover Linux, networking, automation and Kubernetes infrastructure.
