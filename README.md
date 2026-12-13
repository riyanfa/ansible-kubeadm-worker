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
ansible-galaxy collection install -r requirements.yml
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

## Grafana, Prometheus, and Alertmanager

[monitoring.yml](monitoring.yml) deploys
[kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/releases/tag/kube-prometheus-stack-96.2.1)
into the `monitoring` namespace after the lab nodes are ready. The stack includes
Prometheus Operator, Grafana with Kubernetes dashboards, Alertmanager with
built-in alert rules, node-exporter, and kube-state-metrics.

Run the playbook with the same inventory as the node playbooks. Ansible
connects over SSH to the first host in `[control_plane]`, installs the pinned
Helm binary there, and deploys the stack using `/etc/kubernetes/admin.conf`.
The `-K` prompt takes the SSH user's sudo password for the control-plane host.
If the earlier standalone `prometheus` release is deployed, remove it first
to free node-exporter's host port.

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory.ini monitoring.yml -K
```

To inspect the deployment, run `kubectl -n monitoring get pods` from a machine
whose kubeconfig points at the lab.

Set chart overrides in [monitoring-values.yml](monitoring-values.yml) and rerun
the playbook to apply them. Change the pinned chart version in the playbook
after reviewing the chart's upgrade notes, including any CRD changes.

Get the generated Grafana admin password, then run each port-forward in its own
terminal.

```bash
kubectl -n monitoring get secret monitoring-grafana \
  -o jsonpath='{.data.admin-password}' | base64 --decode
echo

kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
kubectl -n monitoring port-forward svc/monitoring-prometheus 9090:9090
kubectl -n monitoring port-forward svc/monitoring-alertmanager 9093:9093
```

- [Grafana](http://localhost:3000) uses the `admin` account. Open **Kubernetes / Compute Resources / Cluster** to check the dashboards.
- [Prometheus targets](http://localhost:9090/targets) should show the API server, kubelet, CoreDNS, node-exporter, and kube-state-metrics.
- [Alertmanager](http://localhost:9093) shows active alerts. Configure a receiver in `alertmanager.config` to deliver notifications.

![Grafana Kubernetes / Kubelet dashboard showing four running kubelets and pod and container metrics](pics/kubelet_grafana.png)

The lab values use temporary storage for metrics, Alertmanager state, and
Grafana settings. To retain data across pod replacements, configure PVCs for
`prometheus.prometheusSpec.storageSpec`, `alertmanager.alertmanagerSpec.storage`,
and `grafana.persistence` with a StorageClass available in the lab.

This setup leaves the kubeadm metrics listeners for etcd, the scheduler, the
controller manager, and kube-proxy on loopback. Their chart monitors are
disabled for this configuration.

## One DNS issue I ran into

A pod could reach nginx on another worker by IP, but the Service name timed out. The DNS Service had no endpoints. Both CoreDNS pods were stuck in `ContainerCreating` on the control plane, where Flannel was crash-looping because `br_netfilter` was missing. Installing `kernel-modules-extra` for the running kernel and loading the module brought DNS back. Both playbooks now handle that during node setup.
