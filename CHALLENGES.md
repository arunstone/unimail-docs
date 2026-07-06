# The blockers we faced (and how we solved them)

Building a real, self-hosted email stack looks simple on paper — one Docker
container, a few DNS records. In practice, these are the walls we actually hit.
Each one cost hours; maybe this list saves you those hours.

## 1. Mail silently never arrived — port 25 was blocked in *two* places

Everything looked healthy, but no inbound mail ever landed. The server's own
firewall was open — the catch was that our VPS provider **also has a
panel-level firewall** in its web console, and it was still blocking port 25.
Nothing logs an error when this happens; mail just never arrives.

**Fix:** open the mail ports (25, 143, 465, 587, 993) in *both* the OS firewall
and the provider's control-panel firewall. If mail "just doesn't arrive,"
check the provider panel first.

## 2. Cloudflare's proxy quietly breaks mail

Putting the domain behind Cloudflare is great for the website — but if the
mail hostname is proxied (the orange cloud), IMAP and SMTP stop working:
Cloudflare only proxies web traffic, so mail clients connect to Cloudflare's
IP and find no mail server there.

**Fix:** the mail DNS record must stay **DNS-only** (grey cloud). Website
proxied, mail direct.

## 3. Gmail junked everything until reverse DNS (PTR) was set

SPF, DKIM and DMARC were all passing — and Gmail still treated our mail as
spam. The missing piece was the **PTR (reverse DNS) record**, which is set at
the VPS provider's panel, *not* at the DNS host. Big providers treat a missing
PTR as a strong spam signal.

**Fix:** set the PTR for the server IP to the mail hostname at the VPS
provider. After that (plus SPF + DKIM + DMARC), the stack scored **10/10 on
mail-tester.com**.

## 4. Config changes that silently didn't apply

We hardened the SMTP server to refuse logins over unencrypted connections
(`smtpd_tls_auth_only`) — restarted the container — and the setting wasn't
active. With docker-mailserver, config overrides are applied by a startup
script that only runs when the container is **re-created**, not merely
restarted.

**Fix:** after changing overrides, run `docker compose up -d` (re-create),
not `docker compose restart`. Then verify the running config instead of
trusting the file.

## 5. The reverse proxy returned 502 for a healthy app

The app containers ran fine, yet nginx answered 502 Bad Gateway. In a
multi-project Docker host, nginx can only reach containers that share a
Docker network with it.

**Fix:** every app container that nginx proxies must be attached to the shared
`proxy` network. "App healthy + 502" almost always means a network mismatch,
not an app bug.

## 6. Bots were breaking our own logins

Within days of going live, credential-stuffing bots hammered SSH and the mail
ports around the clock. The flood was so constant that the SSH daemon's
default connection-burst limit (`MaxStartups`) started randomly rejecting
*our own* logins. And the first fail2ban config was so strict it banned the
admin for his own password typos.

**Fix:** fail2ban on mail + SSH with sane thresholds (typo-tolerant for
humans, merciless for bots), a raised `MaxStartups`, and key-based SSH with
2FA as fallback. A public mail server is under attack from day one — plan
for it.

---

*The takeaway: none of these were code bugs. Self-hosting email is 20%
software and 80% understanding the infrastructure around it — DNS, firewalls,
reputation, and the quirks of the tools in between.*
