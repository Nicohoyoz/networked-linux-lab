# Networked Linux Infrastructure Lab — Mail, IDS, and Routing

A self-built, hands-on Linux lab spanning three Ubuntu 20.04 virtual machines. The goal was to stand up a small but realistic internal network and exercise the everyday work of a Linux administrator: configuring a mail system end to end, running an intrusion detection sensor, and routing traffic between two subnets. Every task below was built, run, and verified on the live systems.

> Identifiers removed. This writeup uses a neutral internal domain (`internal.lab`) in place of the original lab domain, and any personal or institutional details have been stripped. The screenshots included are the ones that contained no identifying information.

## Architecture

Three VMs on an internal network, reached over SSH through a gateway:

| Host | Address(es) | Roles |
|------|-------------|-------|
| VM1 | 192.168.1.80 | Webmail client, Postfix relay, DNS (NS1), Apache |
| VM2 | 192.168.1.81 / 10.8.9.104 | Router, Snort IDS, DNS (NS2) |
| VM3 | 192.168.1.82 / 10.8.9.39 | Postfix mail server, Dovecot IMAP, NFS, Apache |

The two subnets are `192.168.1.0/24` and `10.8.9.0/24`. VM2 sits between them and routes traffic.

![Lab architecture](screenshots/01-lab-architecture.png)

---

## Task 1 — Internal email through webmail

**Goal:** send an internal email to a user on VM3 using the webmail client on VM1.

Postfix on VM1 was set to listen on port 2525, the webmail client was pointed at it, a non-system user was created on VM3 to receive the mail, and a transport map relayed `internal.lab` mail to VM3.

```bash
# On VM1: add a Postfix listener on port 2525.
# Edit master.cf and add a line like:  2525  inet  n  -  y  -  -  smtpd
sudo nano /etc/postfix/master.cf
sudo systemctl restart postfix          # reload Postfix with the new listener

# Verify Postfix is actually listening on 2525 (proof below)
sudo ss -tlnp | grep 2525
```

Webmail client settings used: SMTP port 2525, SMTP server `localhost`, IMAP server `10.8.9.39`, domain `internal.lab`.

```bash
# On VM3: create the recipient account (a normal login user, not a system account)
sudo adduser testuser
```

On VM1, a transport map entry told Postfix to relay any `internal.lab` mail to VM3 at `10.8.9.39`, so messages composed in webmail landed in that user's mailbox.

![Postfix listening on port 2525](screenshots/02-postfix-port-2525.png)

**Result:** the message was delivered to `testuser@internal.lab` and appeared in that user's inbox.

---

## Task 2 — Internal email from the command line (VM3)

**Goal:** send mail from a shell on VM3, using the `mail` command, to a user on another mail host.

The key was making VM3's Postfix aware of both subnets and able to resolve the destination host.

```bash
# On VM3: edit Postfix main settings.
#   inet_protocols = ipv4                      -> use IPv4 only
#   mynetworks     = 127.0.0.0/8 192.168.1.0/24 10.8.9.0/24   -> trusted senders
#   myhostname     = mail.internal.lab         -> this server's name
#   myorigin       = internal.lab              -> domain stamped on outgoing mail
#   mydomain       = internal.lab
sudo nano /etc/postfix/main.cf

# Add a hosts entry so VM3 can resolve the destination by name
echo "10.8.9.155  mail.internal.lab" | sudo tee -a /etc/hosts

sudo systemctl restart postfix

# Send a test message from the command line
echo "test email body" | mail -s "Test email" user2@mail.internal.lab

# Confirm delivery in the mail log (look for status=sent)
sudo tail -20 /var/log/mail.log
```

**Result:** the mail log showed `status=sent`, confirming the message was delivered to the destination host.

---

## Task 3 — Outbound email to an external mailbox

**Goal:** send an outbound email from the webmail client on VM1 to a mailbox out on the internet.

No new configuration was needed beyond Task 1. Postfix on VM1 relayed the message out through the lab's internet path.

**Result:** the message was delivered, and it landed in the recipient's spam folder. That is the expected outcome for a lab mail server that has no SPF or DKIM records, since receiving providers treat unauthenticated senders with suspicion. Being able to explain that spam placement, rather than being surprised by it, is the real takeaway.

*(No screenshot is included for this task. The external-inbox capture exposed the mail provider and a personal address, so it was intentionally left out.)*

---

## Task 4 — Deep packet inspection with Snort

**Goal:** detect SMTP, IMAP, HTTP, NFS, and DNS traffic with Snort on VM2 and log the alerts.

```bash
# Run Snort on VM2:
#   -A console            print alerts to the screen
#   -i ens8               listen on this interface
#   -c .../snort.conf     use this ruleset and config
#   -l /var/log/snort     write logs to this directory
sudo snort -A console -i ens8 -c /etc/snort/snort.conf -l /var/log/snort
```

Custom rules were written to alert on each target protocol. Traffic was then generated from VM1 so it would flow through VM2 (where Snort was watching) on its way to VM3:

```bash
# Generate one flow per protocol, all from VM1 toward VM3 (10.8.9.39)
nslookup google.com 10.8.9.39          # DNS
curl http://10.8.9.39                  # HTTP
telnet 10.8.9.39 143                   # IMAP
sudo mount -t nfs 10.8.9.39:/var/nfs /mnt   # NFS
# SMTP: send a webmail message from VM1 to testuser@internal.lab on VM3 port 2525
```

A common gotcha worth calling out: Snort's `HOME_NET` variable in the config must match the subnet you are actually monitoring, or the rules never fire on the traffic you expect.

![Snort detecting HTTP traffic](screenshots/03-snort-http-detected.png)

![Snort detecting IMAP traffic](screenshots/04-snort-imap-detected.png)

**Result:** all five protocols were captured in the Snort log as the traffic crossed VM2. The HTTP and IMAP detections are shown above; DNS, SMTP, and NFS were captured the same way.

---

## Task 5 — Routing across two subnets

**Goal:** reach VM3's `10.8.9.x` address from VM1 by routing through VM2.

VM2 was configured as a router between the two subnets, and VM1 was given a static route pointing at it.

```bash
# On VM2 (the router): turn on IP forwarding permanently
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p                          # apply it now without a reboot

# On VM1: add a static route to the 10.8.9.0/24 network, via VM2 as the gateway
sudo ip route add 10.8.9.0/24 via 192.168.1.81

# Test reachability
ping 10.8.9.81
```

VM3's primary interface was disabled so that all traffic to it was forced through VM2, proving the route rather than a direct link. In the ping replies, `ttl=63` is the tell: a reply that passed through exactly one router lost one from the usual starting TTL of 64, which confirms the packets really traveled VM1 to VM2 to VM3.

![Ping with ttl=63 confirming one router hop](screenshots/05-routing-ping-ttl63.png)

**Result:** steady ping replies from `10.8.9.81` with `ttl=63`, confirming VM2 was routing correctly between the subnets.

---

## Skills demonstrated

Postfix configuration (listeners, transport maps, relay, network and hostname settings), Dovecot and IMAP, webmail integration, SMTP on a non-standard port, intrusion detection with Snort and custom rules, Linux routing with IP forwarding and static routes, log-based verification, and reading TTL to reason about network paths.

## A note on the screenshots

The screenshots in this repository are the ones that contained no identifying details. The mail-content captures from the original work showed the lab domain and personal data in the terminal text, which cannot be cleanly redacted without degrading the image. The cleanest way to produce publishable versions of those, if you want them, is to re-run the handful of relevant commands in the lab using the neutral `internal.lab` domain and a generic test body, then capture fresh screenshots.
