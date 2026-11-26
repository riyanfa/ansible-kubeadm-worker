# Kubernetes on AlmaLinux with Ansible

I run Kubernetes on AlmaLinux 10 VMs on my Unraid server. I used Ansible to add a fourth node. The playbook configures CRI-O, opens the firewall rules for kubelet and Flannel, and joins the worker with kubeadm.

## Lab results

All four nodes reported Ready:

```text
NAME            STATUS   ROLES           AGE     VERSION
k8s-cp1.local   Ready    control-plane   3d15h   v1.37.2
k8s-w1.local    Ready    <none>          38s     v1.37.2
k8s-w2.local    Ready    <none>          2m35s   v1.37.2
k8s-w3.local    Ready    <none>          24h     v1.37.2
```

I ran the worker playbook again. It made zero changes:

```text
Host            ok   changed   unreachable   failed
k8s-cp1.local    3         0             0        0
k8s-w1.local     2         0             0        0
k8s-w2.local     2         0             0        0
k8s-w3.local    14         0             0        0
```

## Run it

Start with AlmaLinux 10 VMs, swap off, firewalld running in the public zone, and an SSH user with sudo access on each VM. The control-plane playbook sets SELinux to permissive on a fresh host, and the worker playbook disables it and may reboot the new worker.

```bash
ansible-galaxy collection install ansible.posix community.general
cp inventory.example.ini inventory.ini
```

Edit the addresses and SSH users in `inventory.ini`. Put the worker you want to join under `[new_worker]`.

For a fresh cluster, set up the control plane first:

```bash
ansible-playbook -i inventory.ini control-plane.yml -K
```

To add a worker to a running cluster:

```bash
ansible-playbook -i inventory.ini add-worker.yml -K
```

Run the worker playbook against the whole inventory so existing nodes also get the new peer's firewall rules. Only the VM in `[new_worker]` runs the join. Add `-k` if you use an SSH password.

## One DNS issue I ran into

A pod could reach nginx on another worker by IP, but the Service name timed out. The DNS Service had no endpoints. Both CoreDNS pods were stuck in `ContainerCreating` on the control plane, where Flannel was crash-looping because `br_netfilter` was missing. Installing `kernel-modules-extra` for the running kernel and loading the module brought DNS back. Both playbooks now handle that during node setup.
