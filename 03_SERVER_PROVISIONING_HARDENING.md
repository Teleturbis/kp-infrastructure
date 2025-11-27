# 🛠️ Server Provisioning & Hardening

Manuelle Konfiguration führt zu "Configuration Drift". Daher wird meine Infrastruktur als Code (IaC) behandelt.

## Der "Maintenance"-Hub

Ein dedizierter Server (Hetzner Cloud) dient als Command & Control Center.

- Beherbergt das **Ansible-Repository.**
- Dient als Einstiegspunkt für Fernwartung (via RustDesk) im Notfall.

## Ansible Automatisierung

Ich nutze Ansible Playbooks, um den gesamten Lebenszyklus eines Servers abzubilden. Ein neuer Server benötigt lediglich die Installation des Netbird-Clients; der Rest erfolgt automatisiert.

**Beispiel: Server Hardening & Base Setup**
Hier ein Auszug aus meinen Rollen, der zeigt, wie Sicherheit enforced wird:

```yaml
# Example from roles/common/tasks/firewall.yml
---
- name: UFW installieren
  apt:
    name: ufw
    state: present
  tags: ['firewall', 'security']

- name: UFW Standard-Policy für eingehende Verbindungen auf Deny setzen
  community.general.ufw:
    direction: incoming
    policy: deny
  tags: ['firewall', 'security']

- name: SSH Port über definierte Quellen erlauben
  community.general.ufw:
    rule: allow
    proto: tcp
    port: "{{ common_ssh_port | default('22') }}"
    from_ip: '{{ item }}'
    comment: 'SSH access from {{ item }}'
  loop: "{{ common_ssh_allowed_sources | default(['any']) }}"
  tags: ['firewall', 'security', 'ssh']

- name: UFW aktivieren
  community.general.ufw:
    state: enabled
  when: common_firewall_enabled | default(true) | bool
  tags: ['firewall', 'security']

# Example from roles/common/tasks/security.yml
---
- name: Fail2Ban installieren
  apt:
    name: fail2ban
    state: present
  tags: ['security', 'fail2ban']

- name: Fail2Ban Jail-Konfiguration erstellen
  copy:
    dest: /etc/fail2ban/jail.local
    content: |
      [DEFAULT]
      bantime = {{ common_fail2ban_bantime | default(600) }}
      findtime = {{ common_fail2ban_findtime | default(600) }}
      maxretry = {{ common_fail2ban_maxretry | default(5) }}

      [sshd]
      enabled = true
      port = {{ common_ssh_port | default('22') }}
      logpath = /var/log/auth.log
      backend = systemd
    mode: '0644'
  notify: restart fail2ban
  tags: ['security', 'fail2ban']
```

**Standard-Playbook Ablauf:**

1. System-Update: `apt update && upgrade -y`
2. **User-Management:**
   - Anlegen eines `admin`-Users.
   - Anlegen eines `docker`-Users.
   - Hinterlegen der SSH-Keys.
3. **Hardening (Security First)**:
   - **SSHD Config**: Deaktivierung von Root-Login und Password-Auth.
   - **UFW (Uncomplicated Firewall)**: "Deny all incoming" als Standard. Whitelisting nur für Port 22 (SSH) und 9100 (Node Exporter) innerhalb des VPN-Interfaces.
4. **Monitoring**: Installation und Konfiguration des Node Exporters.
5. **Docker Setup**: Installation der Engine und Join ins Swarm-Cluster.

## Ausblick: Terraform

Aktuell werden die VMs noch manuell/skriptbasiert erstellt. Der nächste Schritt auf der Roadmap ist die vollständige Provisionierung der Cloud-Ressourcen (Server, Volumes, Netzwerke) via Terraform, um echtes "Infrastructure from Scratch" zu ermöglichen.
