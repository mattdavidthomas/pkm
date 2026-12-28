A homelab Postfix relay **==gives every internal service (backups, switches, monitoring, containers) one unauthenticated-or-LAN-trusted SMTP endpoint so only the relay holds external mail credentials and queues/retries failed alerts==**. [[1](https://www.reddit.com/r/homelab/comments/17vvlmv/homelab_alerts_through_postfix_smtp_relay_i/), [2](https://prata0x.com/homelab/postfix-relay-undelivered-alert-mail/)]
How It Fits Together

- **Clients → Postfix relay:** Point LAN apps at (or `587` if configured) with no external creds in each app.
- **Postfix relay → Smart host:** Forward outbound mail over TLS (typically port `587`) to an upstream provider (Gmail app password, Microsoft 365 SMTP, Mailgun, SES, etc.).
- **Queueing & retries:** If upstream auth fails, rate-limits, or drops, mail stays in Postfix's queue rather than vanishing from a single container or appliance. [[1](https://paularquette.com/tag/ubuntu/), [2](https://hardforum.com/threads/homelab-mail-relay-server-for-cron.1992522/), [3](https://medium.com/@chribonn/821e783254b6), [4](https://www.facebook.com/fb-answers/homelab-email-server-setup-guide/), [5](https://prata0x.com/homelab/postfix-relay-undelivered-alert-mail/)]

Docker Option (Quickest on a Linux Host)
Running a relay container avoids touching host packages and keeps the mail queue on a persistent volume. Look at the [r/homelab Postfix SMTP relay thread](https://www.reddit.com/r/homelab/comments/17vvlmv/homelab_alerts_through_postfix_smtp_relay_i/) for practical container patterns, and Postfix Relay for Homelab Alerts for how queue/bounce handling behaves under upstream failures. [[1](https://www.reddit.com/r/homelab/comments/17vvlmv/homelab_alerts_through_postfix_smtp_relay_i/), [2](https://prata0x.com/homelab/postfix-relay-undelivered-alert-mail/)]
Bare-Metal / VM `main.cf` Baseline
If you install Postfix directly on Ubuntu/Debian:

- **Lock down relay scope:** Set `mynetworks` strictly to your LAN/Docker subnets and keep `smtpd_recipient_restrictions = permit_mynetworks, reject_unauth_destination` so you never become an open relay.
- **Force outbound TLS + SASL:** Point `relayhost` at `[example.com]:587`, enable `smtp_sasl_auth_enable = yes`, `smtp_tls_security_level = encrypt`, and store creds in `/etc/postfix/sasl_passwd` (`chmod 600`, then `postmap`).
- **Rewrite sender addresses:** If services send `root@homelab.local`, use canonical/sender rewriting so the upstream provider doesn't reject the `From` header. [[1](https://www.cybersylum.com/2023/06/26/smtp-forwarding-in-a-home-lab/), [2](https://www.cavelab.dev/posts/local-email-server/), [3](https://medium.com/@chribonn/821e783254b6), [4](https://hillnet.co.nz/projects/postfix-smart-host/)]

For a full walkthrough of the Gmail smart-host variant, see Install and configure Postfix using Gmail as SMTP relay. [[1](https://medium.com/@chribonn/821e783254b6)]
Gotchas to Watch

- **Provider throttling & auth churn:** Bursting cron/SMART alerts through consumer mailboxes can trigger temporary blocks or auth lockouts; a transactional relay (or dedicated account with SPF/DKIM/DMARC on your domain) is usually cleaner long term.
- **Port 25 & VLANs:** Keep the relay unreachable from WAN (no port 25/587 forwarding), and make sure firewall rules allow your management/IoT/Docker subnets to hit it.
- **Bounce visibility:** Decide early where undeliverable mail goes (a monitored `root` alias or dead-letter address) so silent queue buildup doesn't hide broken

1. If You Are Using Microsoft 365 (Exchange Online)
You have two paths depending on whether you want to use OAuth2 or avoid licensed mailboxes:

- **Option A: OAuth2 Relay via Entra App Registration (Recommended for M365).** Instead of `boky/postfix` with a static password, use an OAuth2-enabled Postfix image (such as [mauroreggio/postfix-365](https://github.com/mauroreggio/postfix-365)).
    
    1. **Register the App:** In [Microsoft Entra ID](https://www.google.com/url?sa=i&source=web&rct=j&url=https://learn.microsoft.com/en-us/entra/identity/&ved=2ahUKEwjo7fvauvWYAxW1sFYBHZejBGoQy_kOegYIAggjEAA&opi=89978449&cd&psig=AOvVaw3NSJ_IKMC64d2tq1T3jiWc&ust=1798525226063000), create a single-tenant App Registration, generate a **Client Secret**, and add the delegated Microsoft Graph permission **`SMTP.Send`** (with admin consent).
    2. **Authenticate Once:** Pass your `TENANT_ID`, `CLIENT_ID`, and `CLIENT_SECRET` to the container, then complete a one-time browser sign-in with your licensed M365 mailbox. Postfix will automatically refresh the OAuth token afterward. [[1](https://github.com/mauroreggio/postfix-365), [2](https://std.rocks/relay-ms365-oauth-debian-13.html)]
    
- **Option B: Direct Send / Inbound Connector (No Password or App Registration Needed).** If you have a static public IP and only need to send emails to your own domain, configure an Exchange Online Inbound Connector locked to your public IP and relay directly through `yourdomain-com.mail.protection.outlook.com` on port `25` with `RELAYHOST_USERNAME` and `RELAYHOST_PASSWORD` left blank. [[1](https://techcommunity.microsoft.com/blog/exchange/reminder-smtp-auth-basic-authentication-will-be-disabled-by-default-soon/4583078), [2](https://allitservices.com.au/microsoft-switches-off-basic-auth-for-email-in-december-what-australian-businesses-must-fix-so-their-scanners-and-apps-keep-sending/)]

2. If You Are Using Gmail / Google Workspace or a Transactional Provider
If you are not tied to Microsoft 365 for notifications, standard `boky/postfix` works directly with a static credential:

|Provider|What to Put in `RELAYHOST_PASSWORD`|Prerequisites|
|---|---|---|
|**Gmail / Google Workspace**|A 16-character **Google App Password**|2-Step Verification must be enabled on the Google account.|
|**Amazon SES / SMTP2GO / Brevo**|Generated **SMTP Credentials / API Key**|Free tiers exist; no OAuth2 token refresh or mailbox license required.|

2. If You Are Using Gmail / Google Workspace or a Transactional Provider
Export to Sheets

Which **SMTP provider** (Microsoft 365, Google, or a transactional relay like Amazon SES/SMTP2GO) are you planning to relay through so I can give you the exact configuration?

To use OAuth2 with Postfix—most commonly to relay mail to Microsoft 365 after SMTP Basic Auth deprecation—you pair Postfix with a SASL OAuth2 plugin like **`sasl-xoauth2`** (Cyrus SASL `XOAUTH2`), because Postfix delegates SASL authentication rather than speaking OAuth2 natively. For a full walkthrough on the Microsoft 365 relay setup, see the [Postfix + OAuth2 Relay Guide on std.rocks](https://std.rocks/relay-ms365-oauth.html), or the [mauroreggio/postfix-365 GitHub repository](https://github.com/mauroreggio/postfix-365) if you want a containerized relay. [[1](https://std.rocks/relay-ms365-oauth.html), [2](https://access.redhat.com/kb/7136832), [3](https://unix.stackexchange.com/questions/584125/postfix-using-oauth2-authentication-for-relay-host), [4](https://github.com/mauroreggio/postfix-365), [5](https://nramkumar.org/tech/blog/2026/02/21/sending-mail-from-your-home-lab-using-office-365/)]
How the pieces fit together

- **Outbound relay (`XOAUTH2` via Cyrus SASL):** `sasl-xoauth2` provides the `XOAUTH2` mechanism, exchanges/refreshes tokens against the IdP token endpoint, and points `sasl_passwd` entries to a token file path instead of a static password. [[1](https://github.com/mauroreggio/postfix-365), [2](https://std.rocks/relay-ms365-oauth.html), [3](https://nramkumar.org/tech/blog/2026/02/21/sending-mail-from-your-home-lab-using-office-365/)]
- **Inbound auth (optional, self-hosted mail server):** If you're accepting authenticated submissions _into_ Postfix, Dovecot (2.2.28+) can expose `OAUTHBEARER` / `XOAUTH2` over its SASL Unix socket (`smtpd_sasl_type = dovecot`) and validate tokens via OAuth2 introspection. [[1](https://documentation.open-xchange.com/7.10.5/middleware/mail/dovecot/oauth_2.0_with_postfix_and_dovecot.html), [2](https://blog.linux-ng.de/2025/10/12/oauth-oidc-for-dovecot-and-postfix/)]

Outbound Microsoft 365 relay checklist

- **Entra ID app & mailbox:** Register an app in Microsoft Entra ID, grant the required `SMTP.Send` permission (with admin consent where applicable), enable public client flows if using device code auth, and confirm Authenticated SMTP is enabled on the sending mailbox. [[1](https://std.rocks/relay-ms365-oauth-debian-13.html)]
- **SASL plugin config (`/etc/sasl-xoauth2.conf`):** Set `client_id`, `token_endpoint` (), and optional failure/syslog tracing. [[1](https://std.rocks/relay-ms365-oauth.html), [2](https://std.rocks/relay-ms365-oauth-debian-13.html)]
- **Token acquisition:** Mint the initial token (e.g., via `sasl-xoauth2-tool` device flow) into the chroot-accessible token directory owned by `postfix` (`700` on the dir). [[1](https://std.rocks/relay-ms365-oauth-debian-13.html), [2](https://nramkumar.org/tech/blog/2026/02/21/sending-mail-from-your-home-lab-using-office-365/)]
- **Postfix `main.cf`:**
    - Point `relayhost` to `[smtp.office365.com]:587` with `smtp_tls_security_level = encrypt`.
    - Enable SASL (`smtp_sasl_auth_enable = yes`), set `smtp_sasl_mechanism_filter = xoauth2`, and map `[smtp.office365.com]:587` in `smtp_sasl_password_maps` to `user@domain:/etc/tokens/user@domain` (path relative to Postfix's chroot).
    - Run `postmap` and lock down permissions (`600`) on `sasl_passwd` and its `.db` file.
    - Align `sender_canonical_maps` / `header_checks` if internal apps send from addresses the mailbox can't send as. [[1](https://github.com/mauroreggio/postfix-365), [2](https://zwiegnet.com/landing/postfix-oauth-rhel), [3](https://nramkumar.org/tech/blog/2026/02/21/sending-mail-from-your-home-lab-using-office-365/)]

Gotchas to watch

- **Chroot paths & CA certs:** Refresh/copy CA certs into `/var/spool/postfix/etc/ssl/certs/` if your distro chroots `smtp`, and verify the plugin loads with `saslpluginviewer -c`.
- **SASL buffer size:** Large OAuth2 tokens/headers can trip small Cyrus SASL buffers; check `maxbufsize` in your SASL client config if handshakes fail.
- **App-only vs. delegated flow:** Device-code/user tokens still tie to a mailbox identity and refresh lifecycle—if you're trying to avoid per-mailbox licensing/auth friction for app notifications, a dedicated transactional relay (or Graph-based sender where supported) is often simpler to maintain. [[1](https://std.rocks/relay-ms365-oauth.html), [2](https://std.rocks/relay-ms365-oauth-debian-13.html), [3](https://zwiegnet.com/landing/postfix-oauth-rhel), [4](https://nramkumar.org/tech/blog/2026/02/21/sending-mail-from-your-home-lab-using-office-365/)]