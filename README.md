# Cybersecurity Lab 🛡️

A hands-on cybersecurity lab built with Linux virtual machines for practicing **Linux administration, network security, intrusion detection, log analysis, and defensive security**.

## 🏗️ Lab Architecture

Three virtual machines run on a Linux host using **KVM / libvirt (Virtual Machine Manager)**:

* **Kali Linux:** security testing and vulnerability assessment tooling
* **Linux Server:** server administration, SSH, firewall, and logging
* **Target VM:** a controlled system for authorized testing

### Network

The lab is being built toward a fully isolated private network. The current and planned designs are described in [docs/lab-setup.md](docs/lab-setup.md).

```text
                    Private Lab Network
                           │
                       [Router]
                           │
             ┌─────────────┼─────────────┐
             │             │             │
          [Kali]        [Server]      [Target]
        Security VM    Linux Server   Target VM
```

## 🔐 Security Components

* **Suricata IDS:** network intrusion detection with EVE JSON logging and desktop alerting ([details](docs/suricata-ids.md))
* **UFW firewall** and **SSH hardening** on the Linux server
* **Network segmentation** and Linux system hardening
* **Log analysis** and security monitoring
* **Vulnerability assessment** against the controlled target, in an authorized environment

## 📊 Security Monitoring Dashboard

A host-side dashboard built with **Grafana, Loki, and Promtail** in **Docker** gives a single view of authentication logs, UFW firewall events, and Suricata alerts, including a country-level GeoIP map of traffic sources. Pointing the lab VMs at the same pipeline for centralized logging is the next step.

## 🎯 Objectives

Build practical, demonstrable skills in a controlled environment where security configurations, monitoring systems, and defensive techniques can be safely tested and documented.

## 📚 Skills Demonstrated

* Linux administration (Ubuntu, Kali) and hardening
* Virtualization (KVM / libvirt)
* Networking and network segmentation
* Firewall configuration (UFW)
* Intrusion detection (Suricata) and alert triage
* Log aggregation and security monitoring (Grafana, Loki, Promtail)
* Docker
* Security analysis and technical documentation

## 🚧 Project Status

**In Progress.** Built incrementally. Next steps:

* Centralized logging from all lab VMs
* A fully isolated lab network
* Vulnerability assessment of the target VM
* Custom detection rules and alert analysis
* A honeypot and backups

## 📸 Documentation

* [Lab setup](docs/lab-setup.md)
* [Suricata IDS](docs/suricata-ids.md)
* Screenshots are added to `docs/screenshots/`, with usernames, hostnames, and real IP addresses redacted.

## ⚠️ Disclaimer

All security testing is done only on systems I own or am authorized to test, inside the isolated lab environment.
