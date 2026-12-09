# probable-doodle

Ansible playbook to provision a Gentoo Linux `mail-mcp` server directly behind NGINX HTTPS.

## Prerequisites

Configure the `automatic-journey` Gentoo overlay and `optimize` profile (for example via `potential-memory`), and emerge `app-crypt/certbot`, `net-mail/mail-mcp`, and `www-servers/nginx`. Portage configuration and package installation are left to Portage rather than this playbook.

## Secrets Setup

Place host-specific secrets in `/etc/ansible/secrets.d/probable-doodle.yml`:

```yaml
---
secrets:
  domain_name: "mail.example.com"
  certbot_email: "admin@example.com"
  mcp_secret_path: "generate-a-secure-random-token"

  gmail_personal:
    user: "personal@gmail.com"
    client_id: "google-oauth-client-id"
    client_secret: "google-oauth-client-secret"
    refresh_token: "google-oauth-refresh-token"

  outlook_personal:
    user: "personal@outlook.com"
    client_id: "microsoft-oauth-client-id"
    client_secret: "none"
    refresh_token: "microsoft-personal-refresh-token"
    # Optional: Microsoft Graph API token to enable sending
    graph_refresh_token: "microsoft-graph-refresh-token"

  outlook_work:
    user: "work@company.com"
    client_id: "microsoft-oauth-client-id"
    client_secret: "none"
    refresh_token: "microsoft-work-refresh-token"

  gmail_school:
    user: "school@university.edu"
    client_id: "google-oauth-client-id"
    client_secret: "google-oauth-client-secret"
    refresh_token: "google-oauth-refresh-token"
```

Lock down permissions:

```bash
sudo install --directory --mode=0700 /etc/ansible/secrets.d
sudo chmod 0600 /etc/ansible/secrets.d/probable-doodle.yml
```

Settings and OAuth tokens are written to `/etc/mail-mcp/mail-mcp.env`. After initial deployment, `ansible-apply-probable-doodle.path` watches `/etc/ansible/secrets.d/probable-doodle.yml` and re-applies `local.yml` automatically on save so secret updates take effect without waiting for a git commit.

NGINX restricts `/<mcp_secret_path>/mcp` to Bunny CDN edge IPs via `roles/bunny_cdn` and co-hosts cleanly with other playbooks via `/etc/nginx/conf.d/<domain_name>.conf` and `/etc/nginx/locations.d/<domain_name>/*.conf`. In Bunny Pull Zone settings, disable response buffering, compression, and caching on `/<mcp_secret_path>/mcp`.

## Deployment

```bash
sudo ansible-pull \
  --directory=/var/lib/ansible/probable-doodle \
  --url=https://github.com/compact-orb/probable-doodle.git
```
