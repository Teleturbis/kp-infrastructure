# 🔐 Zero Trust Netzwerke & Security

Sicherheit ist kein Feature, sondern die Basis der Architektur. Ich verfolge einen **Defense-in-Depth** Ansatz.

## 1. Zero Trust Networking (Netbird)

Kein Server ist "einfach so" im Netz. Ich nutze **Netbird** (basierend auf WireGuard), um ein Mesh-Netzwerk aufzubauen.

- **Segmentierung:**
  - **Maintenance-Netz**: Zugriff auf Ansible, SSH und Management-Interfaces. Nur via MFA-gesichertem VPN erreichbar.
  - **Swarm-Overlay**: Dediziertes Netz für die Container-Kommunikation.
- **Automatisierung**: Neue Nodes erhalten ein Setup-Token, das sie automatisch in die korrekte ACL-Gruppe (z.B. "Docker-Host") einsortiert.

## 2. Identity & Access Management (IAM)

Zentrales Identitätsmanagement ist Pflicht. Ich vermeide lokale User-Datenbanken und fragmentierte Logins ("Silo-Identitäten") wo immer möglich. Meine Authentifizierungs-Strategie folgt einem klaren Entscheidungsbaum, um doppelte Logins zu vermeiden:

### Entscheidungsmatrix für Authentifizierung

```mermaid
---
config:
  theme: neo-dark
---
flowchart TD
    Start[Neuer Service] --> Q1{Bietet Service OIDC?}
    Q1 -- Ja --> OIDC[Nutze Keycloak OIDC Native]
    Q1 -- Nein --> Q2{Kann Service-Auth deaktiviert werden?}
    Q2 -- Ja --> OAuthProxy[Deaktiviere Auth & Nutze OAuth2-Proxy]
    Q2 -- Nein --> Native[Nutze Service Native Auth]
```

### Implementierung im Detail

1. **Priorität A: Native OIDC (Keycloak)**

   - Der Dienst kommuniziert direkt mit Keycloak.
   - _Beispiel_: Nextcloud, Portainer, Grafana.
   - _Vorteil_: Volle Integration, RBAC-Mapping (Keycloak-Rollen -> App-Rollen).

2. **Priorität B: Auth-Offload (OAuth2-Proxy)**

   - Wenn der Dienst kein OIDC kann, aber einen "No-Auth"-Modus hat, wird dieser aktiviert.
   - **OAuth2-Proxy** wird als Sidecar oder Middleware vor den Dienst geschaltet.
   - _Beispiel_: Legacy Web-Apps, einfache Dashboards, Prometheus Web-UI.
   - Beispiel-Konfiguration für OAuth2-Proxy mit Keycloak:

   ```yaml
   oauth2-proxy-regui:
   image: quay.io/oauth2-proxy/oauth2-proxy:v7.5.1
   environment: # Basic configuration
   OAUTH2_PROXY_HTTP_ADDRESS: 0.0.0.0:4180
   OAUTH2_PROXY_REVERSE_PROXY: 'true'

      # Upstream = Protected service
      OAUTH2_PROXY_UPSTREAMS: http://regui:80

      # Keycloak OIDC Provider
      OAUTH2_PROXY_PROVIDER: oidc
      OAUTH2_PROXY_OIDC_ISSUER_URL: https://auth.example.com/realms/master
      OAUTH2_PROXY_CLIENT_ID: registry-ui
      OAUTH2_PROXY_REDIRECT_URL: https://regui.example.com/oauth2/callback

      # Secrets (from environment variables)
      OAUTH2_PROXY_CLIENT_SECRET: ${OAUTH2_PROXY_CLIENT_SECRET}
      OAUTH2_PROXY_COOKIE_SECRET: <random-32-byte-string>

      # Cookie & Session settings
      OAUTH2_PROXY_COOKIE_SECURE: 'true'
      OAUTH2_PROXY_COOKIE_HTTPONLY: 'true'
      OAUTH2_PROXY_COOKIE_SAMESITE: lax
      OAUTH2_PROXY_COOKIE_DOMAINS: .example.com
      OAUTH2_PROXY_SESSION_STORE_TYPE: cookie
      OAUTH2_PROXY_COOKIE_EXPIRE: 24h
      OAUTH2_PROXY_COOKIE_REFRESH: 1h

      # Access control
      OAUTH2_PROXY_EMAIL_DOMAINS: '*'
      OAUTH2_PROXY_SKIP_PROVIDER_BUTTON: 'true'

      # Performance optimization (prevents large cookies)
      OAUTH2_PROXY_PASS_AUTHORIZATION_HEADER: 'false'
      OAUTH2_PROXY_PREFER_EMAIL_TO_USER: 'true'
      OAUTH2_PROXY_SKIP_CLAIMS_FROM_PROFILE_URL: 'true'
    networks:
      - proxy
    labels:
      - 'traefik.enable=true'
      # HTTP to HTTPS redirect
      - 'traefik.http.routers.regui.entrypoints=http'
      - 'traefik.http.routers.regui.rule=Host(`regui.example.com`)'
      - 'traefik.http.middlewares.regui-https-redirect.redirectscheme.scheme=https'
      - 'traefik.http.routers.regui.middlewares=regui-https-redirect'
      # HTTPS router
      - 'traefik.http.routers.regui-secure.entrypoints=https'
      - 'traefik.http.routers.regui-secure.rule=Host(`regui.example.com`)'
      - 'traefik.http.routers.regui-secure.tls=true'
      - 'traefik.http.routers.regui-secure.tls.certresolver=letsencrypt'
      - 'traefik.http.routers.regui-secure.service=oauth2-proxy-regui'
      - 'traefik.http.services.oauth2-proxy-regui.loadbalancer.server.port=4180'
   ```

3. **Priorität C: Native Service Auth**

- Fallback für Dienste, die weder OIDC können noch deren Login deaktiviert werden kann.
- _Grund_: Vermeidung von "Double Login" (erst OAuth, dann App-Login), was die UX zerstören würde.
- _Beispiel_: Ältere CMS-Systeme oder proprietäre Tools.

## 3. Secrets Management (Infisical)

**Keine Secrets im Code!**
Ich nutze **Infisical** (self-hosted, nur intern erreichbar) als Single Source of Truth für API-Keys, Datenbank-Passwörter und Zertifikate.

- Vorteil: Secrets können rotiert werden, ohne Images neu zu bauen.
- Zugriff: Streng reglementiert und auditiert.

## 4. Proaktive Sicherheit (Wazuh & Härtung)

Firewalls (UFW) reichen nicht! Deshalb setze ich auf mehrschichtige Sicherheitsmaßnahmen:

- **Wazuh (SIEM/HIDS)**: Läuft auf allen Endpunkten. Es überwacht Datei-Integrität (FIM), erkennt Anomalien in Logs und meldet Rootkit-Verdachtsmomente.
- **SSH**: Root-Login deaktiviert, Zugriff nur via Key-Auth und nur aus dem Maintenance-VPN erlaubt.
