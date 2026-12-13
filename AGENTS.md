# AGENTS.md

Ansible (`ansible-pull`) playbook provisioning the Gentoo `mail-mcp` server behind NGINX HTTPS and Bunny CDN.

## Related Repositories

Sibling checkouts may exist at `../<repo>`:

- https://github.com/compact-orb/solid-octo-couscous — Co-hosted `gcm-control` playbook sharing the same host, NGINX vhost, Bunny CDN IP list, and lock file.
- https://github.com/compact-orb/automatic-journey — Gentoo overlay (`net-mail/mail-mcp` package and `mail-mcp.service`).
- https://github.com/compact-orb/potential-memory — Host Gentoo baseline (`optimize` profile and overlay setup).

## Invariants & Conventions

- **Secrets & immediate apply:** Secrets and OAuth tokens live at `/etc/ansible/secrets.d/probable-doodle.yml` (`0700` dir, `0600` file). Mark tasks rendering `/etc/mail-mcp/mail-mcp.env` `no_log: true`. `ansible-apply-probable-doodle.path` re-applies `local.yml` automatically on secrets save without waiting for git (`--only-if-changed`); both `ansible-pull` and `ansible-apply` serialize via `/usr/bin/flock /run/ansible-local.lock`.
- **Shared NGINX vhost layout:** Both this repo and `solid-octo-couscous` write the shared `server {}` block at `/etc/nginx/conf.d/{{ domain_name }}.conf` (`roles/nginx/templates/vhost.conf`) and drop location snippets into `/etc/nginx/locations.d/{{ domain_name }}/mail-mcp.conf` (keep `proxy_buffering off;`, `proxy_http_version 1.1;`, `proxy_read_timeout 3600s;`, and `proxy_set_header Connection "";`).
- **Byte-identical co-hosting parity:** Keep `roles/bunny_cdn/`, `roles/nginx/templates/vhost.conf`, and `roles/nginx/handlers/main.yml` identical to `solid-octo-couscous` so hourly runs never fight over shared NGINX files.
- **Systemd & scope:** Keep `[Section]` keys alphabetical (`C` locale) with single trailing newlines in `roles/ansible_pull/files/*`; leave Portage package management to Portage rather than Ansible.

## Verification

```bash
ansible-playbook --connection=local --inventory=localhost, --syntax-check local.yml
systemd-analyze verify roles/ansible_pull/files/*
diff -ru roles/bunny_cdn ../solid-octo-couscous/roles/bunny_cdn
diff -u roles/nginx/templates/vhost.conf ../solid-octo-couscous/roles/nginx/templates/vhost.conf
diff -u roles/nginx/handlers/main.yml ../solid-octo-couscous/roles/nginx/handlers/main.yml
```
