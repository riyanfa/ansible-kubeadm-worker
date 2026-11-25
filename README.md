# Adding a Kubernetes worker with Ansible

I used this playbook to add a fourth AlmaLinux 10 VM to my Kubernetes homelab on Unraid. It sets up CRI-O, configures firewalld for Flannel, and joins the worker to my kubeadm cluster. Running it again gave me `changed=0`.

## Run it

My cluster uses Kubernetes 1.37.2. The playbook assumes swap is off, firewalld is running in the public zone, and you have SSH and sudo access on all nodes. It disables SELinux on the new lab worker and reboots it if needed.

```bash
ansible-galaxy collection install ansible.posix community.general
cp inventory.example.ini inventory.ini
```

Edit the IPs and SSH user in `inv.ini`, then run:

```bash
ansible-playbook -i inventory.ini add-worker.yml -K
```

Run against the whole inventory so the existing nodes allow traffic from the new worker. On the control plane, use `kubectl get nodes -o wide` to check that the worker is Ready.
