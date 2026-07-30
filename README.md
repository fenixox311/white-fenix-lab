# 🐦‍🔥 White Fenix Lab

> Homelab de infraestructura para Cloud / AI Engineering y Seguridad, construido desde cero sobre Proxmox. Documentado día a día como un proyecto profesional.

[![Proxmox](https://img.shields.io/badge/Proxmox-VE%209.2-orange)](https://www.proxmox.com/)
[![pfSense](https://img.shields.io/badge/pfSense-2.7.2-blue)](https://www.pfsense.org/)
[![Docker](https://img.shields.io/badge/Docker-LXC-2496ED)](https://www.docker.com/)
[![Status](https://img.shields.io/badge/progreso-Semana%201%20completada-success)]()

---

## ¿Qué es esto?

**White Fenix Lab** es un laboratorio de infraestructura autoalojado que estoy construyendo a lo largo de 65 sesiones, siguiendo un plan estructurado para desarrollar habilidades reales de **Cloud / AI Engineering** (≈80%) y **Seguridad** (≈20%).

No es un tutorial copiado: cada día resuelvo problemas reales, documento los errores y las decisiones de diseño, y dejo evidencia con capturas. El objetivo es construir como profesional y entregar como ingeniero.

---

## Arquitectura de red

![Topología de red](docs/images/network-topology.png)

La red está segmentada en **5 zonas** mediante VLANs en pfSense, con un firewall que controla qué puede hablar con qué. La VLAN de seguridad (SEC) está **completamente aislada** para hacer pentesting sin riesgo para el resto del lab.

| Segmento | VLAN | Subred | Propósito | Internet |
|---|---|---|---|---|
| **MGMT** | nativa | `10.0.10.0/24` | Gestión (Proxmox, Pi-hole) | Sí |
| **CLOUD** | 20 | `10.0.20.0/24` | Kubernetes, CI/CD, servicios | Sí |
| **AI** | 30 | `10.0.30.0/24` | Modelos, agentes, Ollama | Sí |
| **SEC** | 40 | `10.0.40.0/24` | Pentesting (Kali) — **aislada** | ❌ |
| **STORAGE** | 50 | `10.0.50.0/24` | MinIO, datos | Sí |

➡️ Detalle completo en [`docs/architecture.md`](docs/architecture.md)

---

## Stack tecnológico

| Capa | Tecnologías |
|---|---|
| **Virtualización** | Proxmox VE 9.2, LXC, KVM |
| **Red / Seguridad** | pfSense, VLANs 802.1Q, reglas de firewall, DNS Resolver |
| **Servicios** | Pi-hole (DNS + ad-block), Nginx Proxy Manager, Docker |
| **Hardware** | Ryzen 5 3600X · 16 GB RAM · GTX 1650 · SSD 500 GB + HDD 2 TB |

---

## Progreso por días

### Semana 1 — Fundación ✅

| Día | Tema | Documento |
|---|---|---|
| 1 | Instalación de Proxmox VE | [day-01-proxmox.md](docs/day-01-proxmox.md) |
| 2 | Almacenamiento e ISOs | [day-02-storage.md](docs/day-02-storage.md) |
| 3 | Despliegue de pfSense | *(incluido en arquitectura)* |
| 4 | Segmentación de red (VLANs) | [day-04-vlans.md](docs/day-04-vlans.md) |
| 5 | Pi-hole como DNS | [day-05-pihole.md](docs/day-05-pihole.md) |
| 5b | Nginx Proxy Manager (Docker en LXC) | [day-05b-npm.md](docs/day-05b-npm.md) |

### Próximamente

- **Semana 2** — WireGuard VPN, Portainer, hardening y backups
- **Fase 1** — Seguridad: Wazuh SIEM, SOC automatizado, pentesting
- **Fase 2** — Cloud/DevOps: K3s, Terraform, Ansible, GitOps
- **Fase 3** — IA y agentes: Ollama, RAG, automatización

---

## Decisiones de ingeniería destacadas

Algunas de las decisiones de diseño que documento en detalle:

- **MGMT como red nativa (sin etiquetar)** en lugar de una VLAN etiquetada, para separar el plano de gestión del de las VLANs y eliminar el riesgo de quedar sin acceso (lockout) ante un error de configuración.
- **DNS reenviado vía pfSense** (no directo a Pi-hole) para que las VLANs usen el filtrado sin abrir ningún puerto hacia la red de gestión, manteniendo la segmentación intacta.
- **Aislamiento de la VLAN de pentesting** mediante una única regla de bloqueo + deny implícito, dejando a Kali sin internet ni acceso al resto del lab.
- **Docker dentro de LXC** con `nesting` habilitado, en lugar de una VM dedicada, optimizando el uso de RAM.

---

## Sobre la documentación

Cada sesión genera un informe con objetivo, tareas completadas, **errores encontrados y sus soluciones**, decisiones de diseño y lecciones aprendidas. Las IPs mostradas son privadas (RFC1918, no enrutables desde internet); no se publican credenciales, claves ni certificados.

---

*White Fenix Lab — Construido para aprender como profesional, entregar como ingeniero. 🐦‍🔥*


## 🛡️ Fase 1 — Seguridad (en curso)

SOC funcional construido sobre la infraestructura base:

| Componente | Rol | Estado |
|---|---|---|
| Kali Linux (VLAN 40) | Atacante / pentesting | ✅ |
| Metasploitable 2 (VLAN 40) | Objetivo vulnerable | ✅ |
| Wazuh SIEM | Detección a nivel host (HIDS) | ✅ |
| Suricata (pfSense) | Detección a nivel red (NIDS) — 22k+ reglas | ✅ |
| Syslog pfSense → Wazuh | Alertas unificadas en un dashboard | ✅ |
| Active Response · Telegram · TheHive | Respuesta y notificación | 🔜 |

**Aprendizaje clave:** HIDS y NIDS detectan superficies distintas. El escaneo nmap
invisible para el agente en el host fue cazado por Suricata en el perímetro.
Detección en capas > una sola herramienta.