# Infrastructure & HomeLab Portfolio

**Willkommen in der Dokumentation meiner privaten Infrastruktur.**

Dieses Repository dient nicht nur der Dokumentation, sondern als **Proof-of-Concept** für meine Arbeitsweise als **Fullstack Developer & Infrastructure Developer**. Es demonstriert, wie ich kosteneffiziente, skalierbare und sichere Systeme architektoniere und betreibe.

Mein Fokus liegt hierbei auf **Systemdenken**: Jede Komponente wurde bewusst gewählt, um eine Balance aus Wartbarkeit, Sicherheit (Zero Trust) und Performance zu gewährleisten.

## 📐 Architektur Übersicht

```mermaid
---
config:
  layout: fixed
  theme: neo-dark
---
flowchart TB
 subgraph subGraph0["Zero Trust Zone"]
        D["App: Infisical - private intern"]
        C["SwarmIngress - Traefik"]
        E["App: Nextcloud - private extern"]
        F["App: Portfolio - public"]
        J["Keycloak"]
  end
 subgraph subGraph1["Management Plane"]
        H["Swarm Worker Nodes"]
        G["Ansible Control Node"]
        I["CloudLB"]
        K["RaspberryPis"]
  end
    A["Public User"] -- HTTPS --> B["Cloud-LB - HAProxy"]
    B -- VPN Tunnel --> C
    C -- Routing --> D & E & F
    E -.- J
    D -.- J
    G -- VPN Tunnel --> H & I & K
```

## 📑 Inhaltsverzeichnis & Dokumentation

Um die Tiefe der Architektur verständlich zu machen, habe ich die Dokumentation in logische Module unterteilt:

1. [**Architektonische Entscheidungen**](01_ARCHITECTURE_DECISIONS.md)
   _Warum Docker Swarm statt Kubernetes? Warum Hybrid-Cloud? Wie gehe ich mit Load Balancing ohne statische IP um?_
   Hier lege ich meine Design-Patterns offen und begründe technische Kompromisse (Cost-Benefit-Analysis).

2. [**Zero Trust Networking & Security**](02_ZERO_TRUST_NETWORKING_SECURITY.md)
   _Wie sichere ich hybride Netzwerke ab?_
   Details zu Netbird (Mesh-VPN), Keycloak (Identity Management/OIDC), Infisical (Secrets) und meiner Domain-Separation-Strategie zur Minimierung des "Blast Radius".

3. [**Server Provisioning & Hardening**](03_SERVER_PROVISIONING_HARDENING.md)
   _Wie wird "Metal" zu Infrastruktur?_
   Einblick in meine Ansible-Automatisierung, das Härtungskonzept (CIS-Orientierung) und den Maintenance-Workflow.

4. [**Docker Swarm & Domain-Strategie**](04_DOCKER_SWARM_DOMAIN_STRATEGY.md)
   _Orchestrierung und Routing._
   Wie ich Traefik für dynamisches Service-Discovery nutze und warum ich strikte Domain-Trennung (kevinpoppe.com vs. teleturbis.\*) betreibe.

5. [**Roadmap & Perspektive**](05_ROADMAP_PERSPEKTIVE.md)
   _Der Weg zu Cloud-Native._
   Offene Punkte, bekannte technische Schulden (und deren Mitigation) sowie der geplante Pfad zu Terraform und Kubernetes.

## 🔭 System-Überblick (Quick Facts)

- Infrastruktur-Typ: Hybrid (On-Premise Keller-Server & Hetzner Cloud).
- Betriebssystem: Ubuntu Server (Headless) & PIOS (Raspberry Pis).
- Orchestrierung: Docker Swarm.
- Observability: Prometheus, Grafana, Loki, Node-Exporter.
- Security: Wazuh (HIDS/SIEM), Keycloak (IAM), Infisical (Secrets).
- CI/CD: GitLab Runner mit strikten Quality Gates (Linting, Audit, E2E-Tests).
