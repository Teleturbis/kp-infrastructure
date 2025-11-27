# 🐳 Docker Swarm & Domain-Strategie

Die Applikationsschicht wird über Docker Swarm orchestriert. Hier liegt der Fokus auf **Service Discovery** und logischer Trennung.

## Domain-Separation & "Blast Radius"

Ich verfolge eine strikte **Split-Domain-Strategie**, um interne Dienste vor öffentlicher Sichtbarkeit zu schützen und Sicherheitszonen zu schaffen. Dies ist eine bewusste Governance-Entscheidung.

<!-- | Domain         | Zone          | Zweck & Erreichbarkeit                                                                                                            | -->
<!-- | -------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------- | -->
<!-- | kevinpoppe.com | Public        | Öffentliches Portfolio, Linkhub. Für jeden erreichbar.                                                                            | -->
<!-- | teleturbis.de  | Private (Ext) | Private Dienste (Nextcloud, Keycloak), die ich mobil nutzen muss. Öffentlich erreichbar, aber auth-geschützt.                     | -->
<!-- | teleturbis.com | Secure (Int)  | Sensible Management-Dienste (Portainer, Infisical, Registry, Traefik-Dashboard). DNS löst auf LAN-IP auf. Nur via VPN erreichbar. | -->

```mermaid
---
config:
  theme: neo-dark
  layout: elk
---
flowchart TB
 subgraph subGraph0["Public Zone (.com)"]
        Portfolio["Portfolio WebApp"]
        Linkhub["Linkhub App"]
  end
 subgraph subGraph1["Private Zone (.de)"]
        Nextcloud["Nextcloud"]
        Keycloak["Keycloak"]
        Kimai["Kimai"]
  end
 subgraph subGraph2["Secure Internal Zone (.com)"]
        Portainer["Portainer"]
        Infisical["Infisical"]
        Registry["Registry"]
  end
    Traefik["Traefik Proxy"] -- "Host: kevinpoppe.com" --> subGraph0
    Traefik -- "Host: teleturbis.de + OIDC" --> subGraph1
    Traefik -- "Host: teleturbis.com + VPN IP" --> subGraph2
    NFS["NFS"] -.- subGraph0 & subGraph1 & subGraph2
```

_Warum "teleturbis"?_ Dies dient als dedizierte **Sandbox-TLD**, um eine klare mentale und technische Trennung zu professionellen Kunden-Domains oder meiner Identitäts-Domain zu schaffen.

## Traefik als Ingress Controller

Traefik ist der Herzschlag des Clusters und wird rein deklarativ über **Docker Labels** konfiguriert. Dies ermöglicht GitOps-Workflows, da die Routing-Konfiguration direkt am Service liegt:

- **Dynamic Configuration**: Automatische Erkennung neuer Container anhand von Labels
- **Routing & Middleware**: Steuerung von Pfaden, Authentifizierung und Security-Headern
- **Wildcard-Zertifikate**: Automatischer Bezug über Let's Encrypt (DNS Challenge) für valide SSL-Verschlüsselung aller Domains

**Code-Beispiel: Service Definition**
Ein typischer Service im Swarm, der zeigt, wie Routing via Labels definiert werden:

```yaml
labels:
  - 'traefik.enable=true'
  # HTTP -> HTTPS Redirect
  - 'traefik.http.routers.app-staging.entrypoints=http'
  - 'traefik.http.routers.app-staging.rule=Host(`staging.example.com`)'
  - 'traefik.http.middlewares.app-staging-https-redirect.redirectscheme.scheme=https'
  - 'traefik.http.routers.app-staging.middlewares=app-staging-https-redirect'
  # HTTPS
  - 'traefik.http.routers.app-staging-secure.entrypoints=https'
  - 'traefik.http.routers.app-staging-secure.rule=Host(`staging.example.com`)'
  - 'traefik.http.routers.app-staging-secure.tls=true'
  - 'traefik.http.routers.app-staging-secure.tls.certresolver=letsencrypt'
  - 'traefik.http.routers.app-staging-secure.service=app-staging'
  - 'traefik.http.services.app-staging.loadbalancer.server.port=3000'
  - 'traefik.docker.network=proxy'
```

## Deployment & Updates

Updates erfolgen via **Rolling Update** Strategie von Docker Swarm.

- **Zero-Downtime**: Container werden nacheinander ausgetauscht. Traefik leitet Traffic erst um, wenn der Healthcheck des neuen Containers "grün" ist.
- **Placement Constraints**: Ressourcenintensive Dienste werden über Labels auf stärkere Nodes gepinnt, während leichte Dienste auf die Raspberry Pis verteilt werden können.
