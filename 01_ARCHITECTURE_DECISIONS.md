# 🏛️ Architektonische Entscheidungen

In diesem Kapitel beschreibe ich die fundamentalen Design-Entscheidungen meiner Infrastruktur. Mein Ziel war es, ein **wartbares, sicheres System** zu schaffen, das professionellen Standards genügt, aber im Kontext eines Homelabs wirtschaftlich bleibt.

## 1. Hybrid-Cloud Ansatz & Load Balancing

Da ich lokal über keine statische IP verfüge (Consumer-ISP), aber dennoch hochverfügbare Services anbieten möchte, setze ich auf ein Hybrid-Modell.

**Das "Double-Hop" Load Balancing**

Eine bewusste Entscheidung für Stabilität und Sicherheit:

- Entrypoint (Cloud): Ein kleiner Hetzner-Server (CX23) fungiert als reiner Load Balancer mit HAProxy.
  - Zweck: Er bietet eine statische IP, DDoS-Grundschutz und puffert TCP-Verbindungen.
  - Health-Checks: Er prüft, ob das Swarm-Netzwerk erreichbar ist, bevor Traffic weitergeleitet wird.
- Ingress (Swarm): Der Traffic wird via VPN-Tunnel an das Docker Swarm Cluster weitergeleitet, wo Traefik den Empfang übernimmt.
  - Zweck: SSL-Terminierung (Let's Encrypt), Routing basierend auf Host-Regeln und Middleware-Pipelines (Auth, Compress, RateLimit).

```mermaid
flowchart TD
    A[Public User] --> | HTTPS | B[Cloud-LB - HAProxy]
    B --> | VPN Tunnel | C[SwarmIngress - Traefik]
    C --> |Service Discovery| D[App1]
    C --> |Service Discovery| E[App2]
    C --> |Service Discovery| F[App3]
```

<br/>

**Implementierung (Auszug haproxy.cfg)**
Der HAProxy leitet TCP-Traffic transparent weiter, damit Traefik das SSL-Termination übernehmen kann (SNI-Routing).

```
global
    log stdout format raw local0
    maxconn 10000

defaults
    log     global
    mode    tcp
    option  dontlognull
    timeout connect 5s
    timeout client  50s
    timeout server  50s

# Frontend: accept incoming HTTPS connections on port 443
frontend fe_https_passthrough
    bind *:443
    default_backend be_https_targets

# Backend: forward to Swarm Ingress nodes via VPN IPs
backend be_https_targets
    balance roundrobin
    option tcp-check
    default-server check inter 2s fall 3 rise 2

    server server1 100.x.x.1:443
    server server2 100.x.x.2:443
    server server3 100.x.x.3:443
```

## 2. Orchestrierung: Docker Swarm vs. Kubernetes

Aktuell betreibe ich das Cluster mit Docker Swarm.

- **Entscheidungsgrundlage**: Für die aktuelle Größe und die Ressourcen (teilw. Raspberry Pis) bietet Swarm das beste Verhältnis aus **Performance** und **Management-Overhead**. Es erlaubt mir, "Rolling Updates" und Service-Scaling zu nutzen, ohne die Komplexität von etcd/K8s-Control-Planes auf kleiner Hardware managen zu müssen.
- **Strategie**: Swarm dient als stabile Basis. Der Wechsel auf Kubernetes ist als nächster Evolutionsschritt geplant (siehe Roadmap), sobald die Hardware-Basis (SSD-IOPS für etcd) erweitert wurde.

## 3. Storage-Strategie (Cost vs. Availability)

Als zentralen Speicher nutze ich einen **NFS-Server** im RAID5-Verbund.

- **Trade-Off**: Ich bin mir bewusst, dass dies einen **Single-Point-of-Failure (SPOF)** darstellt.

- **Mitigation**:
  - RAID5 schützt vor Disk-Ausfall.
  - Regelmäßige Cold-Backups auf externe Ziele sichern die Daten (RPO ~24h).
  - Business Context: Für ein privates Lab ist dies die wirtschaftlichste Lösung. In einem Kundenprojekt würde hier zwingend ein Distributed Storage (z.B. Ceph) oder Cloud-native Storage (AWS EBS/S3) zum Einsatz kommen, um Hochverfügbarkeit (HA) zu garantieren.
