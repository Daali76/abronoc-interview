# KVM Host Provisioning & Monitoring (Ubuntu 22.04 / 24.04)

Idempotent Ansible automation for provisioning a hardened KVM/libvirt virtualization host with Prometheus monitoring and Alertmanager alerting.

## Repository Structure

- `ansible.cfg` — Ansible defaults (`roles_path`, privilege escalation, YAML result format)
- `requirements.yml` — Required collections (`ansible.posix`, `community.general`)
- `inventory/hosts.ini` — Target host inventory
- `playbooks/site.yml` — Main playbook (`kvm_host` + `monitoring` roles)
- `roles/kvm_host/` — OS hardening, packages, firewall, NTP, sysctl, journald, and libvirt/KVM setup
- `roles/monitoring/` — `prometheus-node-exporter`, `prometheus-libvirt-exporter`, `prometheus`, `prometheus-alertmanager`, and alert rules
- `docs/screenshots/` — Prometheus active alerts verification screenshot

## Setup & Usage

1. Install required collections:
   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

2. Update `inventory/hosts.ini` with your target host IP and set your SSH public key in `roles/kvm_host/defaults/main.yml` (`kvm_admin_ssh_keys`).

3. Run the playbook (use `-e ansible_user=root` on a fresh host before `opsadmin` is created, then run again as `opsadmin`):
   ```bash
   ansible-playbook playbooks/site.yml -e ansible_user=root
   ansible-playbook playbooks/site.yml
   ```

## Alerting Policy (`roles/monitoring/templates/kvm_host_alerts.yml.j2`)

| Alert | Category | Routing (`page`) | Rationale |
| --- | --- | --- | --- |
| `HostDiskHighLatency`, `HostFilesystemReadOnly`, `HostDiskSpaceCritical` | Disk latency / filesystem | `immediate` | Direct risk of VM I/O stalls or read-only filesystem outage. |
| `HostRaidDegradation` | RAID degradation | `immediate` | Failed/missing disk in `mdadm` array; a second failure causes total data loss. |
| `HostDiskSpaceWarning` | Disk degradation | `business_hours` | Capacity planning threshold before critical exhaustion. |
| `HostHighLoad` | High load | `business_hours` | High CPU load alone without I/O stall or VM failure can wait unless sustained. |
| `HostMemoryPressureCritical` | Memory pressure | `immediate` | Imminent risk of kernel OOM-killing `qemu-system` processes. |
| `HostMemoryPressureWarning` | Memory pressure | `business_hours` | Early capacity warning. |
| `LibvirtExporterDown`, `LibvirtDomainNotRunning` | VM failure | `immediate` | Indicates hypervisor daemon/exporter failure or customer VM crash. |
| `HostNetworkPacketDropsCritical` | Network packet loss | `immediate` | Active customer packet loss. |
| `HostNetworkInterfaceErrors` | Network packet loss | `business_hours` | Low-rate NIC errors for scheduled hardware/cable inspection. |

## Validation & Test Results

### 1. Ansible Idempotency (Second Run)
Executed twice against a clean Ubuntu 24.04 (`aarch64`) test VM. Second run output:
```text
PLAY RECAP *********************************************************************
kvm-node-01                : ok=39   changed=0    unreachable=0    failed=0    skipped=3    rescued=0    ignored=0
```

### 2. Alertmanager Firing Test
Triggered `LibvirtExporterDown` by stopping `prometheus-libvirt-exporter` alongside `HostDiskSpaceCritical` / `HostDiskSpaceWarning` (root disk `< 10%` free) and verified active alerts in Prometheus UI (`docs/screenshots/prometheus_alerts_firing.png`) and Alertmanager using `amtool` and `http://127.0.0.1:9093/api/v2/alerts` *(note: Ubuntu/Debian's `prometheus-alertmanager` package omits the web UI and recommends `amtool`)*:

![Prometheus Firing Alerts](docs/screenshots/prometheus_alerts_firing.png)

```text
$ amtool alert --alertmanager.url=http://127.0.0.1:9093
Alertname              Starts At                Summary                                    State
HostDiskSpaceCritical  2026-11-27 21:20:00 UTC  Disk space critical on 127.0.0.1:9100 (/)  active
HostDiskSpaceWarning   2026-11-27 21:27:00 UTC  Disk space warning on 127.0.0.1:9100 (/)   active
```
```json
[
  {
    "labels": {
      "alertname": "HostDiskSpaceCritical",
      "device": "/dev/sda1",
      "page": "immediate",
      "severity": "critical"
    },
    "receivers": [{ "name": "oncall-pager" }],
    "status": { "state": "active" }
  },
  {
    "labels": {
      "alertname": "LibvirtExporterDown",
      "instance": "127.0.0.1:9177",
      "job": "libvirt_exporter",
      "page": "immediate",
      "severity": "critical"
    },
    "receivers": [{ "name": "oncall-pager" }],
    "status": { "state": "active" }
  }
]
```

### 3. Notes & Unexpected Findings During Testing
- **Chrony vs. `systemd-timesyncd`:** Installing `chrony` removes `systemd-timesyncd`, leaving its unit status as `not-found` in `service_facts`. The `ntp.yml` task was updated to skip when status is `masked` or `not-found`.
- **Libvirtd idle timeout:** Ubuntu's default `libvirtd` socket-activation exits after 120s idle, causing `systemd` `state: started` to report `changed` on subsequent runs. Setting `LIBVIRTD_ARGS=""` in `/etc/default/libvirtd` keeps `libvirtd` continuously active for exporter scraping and ensures `changed=0`.
- **SSH drop-in precedence:** OpenSSH evaluates the first matching directive across `/etc/ssh/sshd_config` and `sshd_config.d/*.conf`. On cloud images where `/etc/ssh/sshd_config` or early drop-ins set `PermitRootLogin`, a `00-hardening.conf` drop-in is required (and `/etc/ssh/sshd_config` itself must not set `PermitRootLogin yes` before `Include`).
