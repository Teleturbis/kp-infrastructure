# 🔮 Perspektivischer Ausblick & Roadmap

Infrastruktur ist nie "fertig". Dieses Lab dient dazu, neue Technologien zu evaluieren, bevor sie in Kundenprojekten eingesetzt werden. Hier ist der aktuelle Status meiner Evolution von "Managed" zu "Cloud Native".

## Kurzfristige Ziele (Q4 2025)

- [ ] **Automated Rollbacks**: Implementierung von Health-Check-basierten Auto-Rollbacks im Deployment-Skript (´teleport deploy´), um die _Mean Time To Recovery (MTTR)_ zu minimieren.
- [ ] **Vulnerability Scanning**: Integration von **Trivy** in die CI/CD-Pipeline. Blocksatz für Images mit "High Severity" CVEs vor dem Push in die Registry.

- [ ] **Registry-Fix**: Ablösung der aktuellen Registry durch eine OIDC-fähige Lösung (z.B. Harbor oder GitLab Registry) zur Behebung des Auth-Cookie-Bugs.

## Mittelfristige Ziele (2026)

- [ ] **Terraform (IaC)**: Vollständige Ablösung manueller Server-Erstellung. Definition der gesamten Cloud-Infrastruktur als Code.
- [ ] **Kubernetes Migration**:
  - Aufbau eines HA-Clusters (3 Control Planes) auf Basis von K3s oder RKE2.
  - Migration der Swarm-Services auf Helm Charts.
  - Einsatz von ArgoCD für GitOps (Pull-Prinzip).
- [ ] **Observability 2.0**: Migration von Promtail/Node-Exporter auf **Grafana Alloy** für vereinheitlichtes Telemetry-Collecting.

## Strategische Einordnung

Aktuell bewege ich mich bewusst im Bereich **"High-Efficiency Swarm"**. Ich kenne die Vorteile von Kubernetes, setze es aber erst ein, wenn die Hardware-Basis (SSD IOPS für etcd) und die Provisionierung (Terraform) bereit für einen echten **HA-Betrieb** sind. Ich vermeide "Cargo Culting" (K8s nutzen, nur um es zu nutzen) und priorisiere stattdessen **Stabilität und Sicherheit**.
