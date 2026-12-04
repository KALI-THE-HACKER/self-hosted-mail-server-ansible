# Self hosted Mail Server (Ansible)

Automated Ansible setup for a self-hosted mail server on a fresh **Debian 13 (Trixie)** VM with **Postfix**, **Dovecot 2.4**, **OpenDKIM**, **Let's Encrypt (Certbot)**, and **UFW**.

## Stack

- **OS:** Debian 13 (Trixie)
- **MTA:** Postfix 3.10 (SMTP, Submission 587 STARTTLS, SMTPS 465 SSL/TLS, virtual mailboxes)
- **IMAP / LMTP:** Dovecot 2.4 (Maildir, IMAPS 993 SSL/TLS, SASL auth, `{SHA512-CRYPT}` virtual users)
- **DKIM:** OpenDKIM (2048-bit RSA signing via `inet:8891@localhost` milter)
- **TLS:** Let's Encrypt via Certbot (`--standalone`) with automatic renewal deploy hook
- **Firewall:** UFW (optional, enabled by default)

## Prerequisites

1. A fresh **Debian 13 (Trixie)** VM with SSH access and `sudo` / `root` privileges.
2. A domain name with an **A record** pointing your mail hostname (e.g. `mail.example.com`) to the VM's public IP before running the playbook (required for Let's Encrypt verification on port `80`).
3. **Firewall / Cloud Security Group (NSG)** — open these ports in your cloud provider's firewall (UFW on the VM is configured automatically by the playbook):

   **Inbound:**

   | Port | Protocol | Service / Purpose |
   | :--- | :--- | :--- |
   | `22` | TCP | SSH / Ansible |
   | `25` | TCP | SMTP (incoming mail from external servers) |
   | `80` | TCP | HTTP (Let's Encrypt Certbot issuance & renewal) |
   | `465` | TCP | SMTPS (mail clients sending via implicit SSL/TLS) |
   | `587` | TCP | SMTP Submission (mail clients sending via STARTTLS) |
   | `993` | TCP | IMAPS (mail clients reading mail via SSL/TLS) |

   **Outbound:** *(Allow All Outbound works by default; if restricting outbound, open these)*

   | Port | Protocol | Purpose |
   | :--- | :--- | :--- |
   | `25` | TCP | Sending outgoing mail to external mail servers *(some cloud providers block outbound 25 by default and require a support request to unblock)* |
   | `53` | UDP / TCP | DNS lookups (MX, A, SPF, DKIM) |
   | `80`, `443` | TCP | `apt` package updates & Let's Encrypt ACME API |

## Project Structure

```text
.
├── ansible.cfg
├── site.yml
├── inventory/
│   └── hosts.yml.example
├── group_vars/
│   └── all/
│       ├── vault.yml
│       └── vault.yml.example
└── roles/
    └── mailserver/
        ├── defaults/main.yml
        ├── handlers/main.yml
        ├── tasks/
        │   ├── main.yml
        │   └── dkim.yml
        └── templates/
            ├── dovecot.conf.j2
            ├── dovecot_auth.conf.j2
            ├── dovecot_users.j2
            ├── opendkim.conf.j2
            ├── opendkim_keytable.j2
            ├── opendkim_signingtable.j2
            ├── opendkim_trustedhosts.j2
            ├── postfix_main.cf.j2
            ├── postfix_master.cf.j2
            └── virtual_mailboxes.j2
```

## Quick Start

### 1. Configure Inventory

Copy the example inventory and set your VM's IP, SSH user, and private key:

```bash
cp inventory/hosts.yml.example inventory/hosts.yml
```

### 2. Configure Secrets (Ansible Vault)

Create a `.vault_pass` file (ignored by git) and your encrypted `group_vars/all/vault.yml`:

```bash
echo "your-vault-passphrase" > .vault_pass
chmod 600 .vault_pass

cp group_vars/all/vault.yml.example group_vars/all/vault.yml
# Edit vault.yml with your real mailbox passwords, then encrypt it:
ansible-vault encrypt group_vars/all/vault.yml
```

### 3. Customize Domain & Accounts

Edit [roles/mailserver/defaults/main.yml](roles/mailserver/defaults/main.yml) (or override them in `group_vars/all/vars.yml`):

- `mail_domain`: Your email domain (e.g. `example.com`)
- `mail_hostname`: Your mail server FQDN (e.g. `mail.example.com`)
- `mail_configure_firewall`: `true` to manage UFW rules automatically
- `mail_install_rsyslog`: `false` by default (Debian 13 uses `journalctl`; set `true` if you want `/var/log/mail.log`)
- `mail_users`: Virtual email accounts automatically created by the playbook (registered in `/etc/postfix/virtual_mailboxes` and `/etc/dovecot/users`, with Maildirs under `/var/mail/vhosts/<domain>/<user>/Maildir`).

By default, two accounts are created in [roles/mailserver/defaults/main.yml](roles/mailserver/defaults/main.yml) using passwords from `group_vars/all/vault.yml`:

```yaml
mail_users:
  - email: admin@example.com
    password: "{{ vault_mail_admin_password }}"
  - email: info@example.com
    password: "{{ vault_mail_info_password }}"
```

To add or remove accounts, update `mail_users` (and add any new password variables to `group_vars/all/vault.yml`), then re-run `ansible-playbook site.yml`.

### 4. Run the Playbook

Test connectivity and run:

```bash
ansible mailserver -m ping
ansible-playbook site.yml
```

*(Add `-K` if your SSH user requires a `sudo` password.)*

## Post-Install DNS Setup

After the playbook finishes, it prints your generated **DKIM** public key. Add these DNS records (replace `<VM_IP>` and `example.com`):

| Type | Host / Name | Value |
| :--- | :--- | :--- |
| `A` | `mail.example.com` | `<VM_IP>` |
| `MX` | `example.com` | `10 mail.example.com` |
| `TXT` (SPF) | `example.com` | `v=spf1 mx -all` |
| `TXT` (DKIM) | `mail._domainkey.example.com` | Output from `Show DKIM DNS TXT record to add` |
| `TXT` (DMARC) | `_dmarc.example.com` | `v=DMARC1; p=quarantine; rua=mailto:postmaster@example.com` |
| `PTR` (rDNS) | `<VM_IP>` (VPS provider panel) | `mail.example.com` |

## Mail Client Settings (Thunderbird)

1. Open **Thunderbird** → **Settings** → **Account Settings** → **Account Actions** → **Add Mail Account**.
2. Enter your **Your name**, **Email address** (e.g. `admin@example.com`), and **Password**, then click **Configure manually**.
3. Fill in the server details:

   | Setting | Incoming Server | Outgoing Server |
   | :--- | :--- | :--- |
   | **Protocol** | `IMAP` | `SMTP` |
   | **Hostname** | `mail.example.com` | `mail.example.com` |
   | **Port** | `993` | `587` *(or `465`)* |
   | **Connection security** | `SSL/TLS` | `STARTTLS` *(or `SSL/TLS` for `465`)* |
   | **Authentication method** | `Normal password` | `Normal password` |
   | **Username** | `admin@example.com` | `admin@example.com` |

4. Click **Re-test** to verify Thunderbird detects the settings, then click **Done**.

## Useful Commands on the VM

```bash
# Watch live mail logs (Debian 13 uses systemd journal by default)
sudo journalctl -u postfix -u dovecot -u opendkim -f

# Test Dovecot authentication locally
sudo doveadm auth test admin@example.com '<password>'

# Test Postfix STARTTLS handshake
openssl s_client -starttls smtp -connect localhost:25

# Check mailboxes on disk
sudo ls -la /var/mail/vhosts/<domain>/<user>/Maildir/new/
```

## References

- Base files and initial configuration adapted from: [How to Use Ansible to Set Up a Mail Server (Postfix + Dovecot)](https://oneuptime.com/blog/post/2026-02-21-ansible-mail-server-postfix-dovecot/view) (OneUptime Blog), updated for Debian 13 (Trixie) and Dovecot 2.4.
