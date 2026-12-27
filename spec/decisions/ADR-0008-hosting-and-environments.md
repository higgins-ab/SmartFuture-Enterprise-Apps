# ADR-0008: Host at home on Apple hardware with a fixed IP address

- **Status:** Accepted (hosting location); machine roles Proposed
- **Date:** 2026-12-12

## Context
SmartFuture has a **Mac mini (M4, 64 GB)** and a **Mac Studio (M1)**. There is also a PC, which is
not to be used because it is too noisy. The web app is built first and the iPhone app later.

A cloud-hosted production environment was proposed and **declined**: SmartFuture prefers
to run the system at home and pay for a **fixed IP address**.

The production system will hold client personal data (APPI) and bank transactions, connect to
Mizuho's API and Odoo Online, and later be reached by the iPhone app.

## Decision
**Production runs at home, on SmartFuture's own Apple hardware, reachable on a fixed IP
address.** Development and test also run on the Macs.

### Machine roles (proposed)
| Environment | Machine | Notes |
|---|---|---|
| **Production** | **Mac Studio M1**, dedicated as a server | Not used for day-to-day work, so updates, restarts and experiments on a desktop machine can't take the live system down. An M1 Mac Studio is far more powerful than 50 users need |
| **Development** and **test / staging** | **Mac mini M4** (daily computer) | Development, plus a separate test copy of the system in containers, with test data only. Later, building the iPhone app in Xcode. |
| **AI matching model** | **Mac mini M4** (64 GB) | Kept separate from development and test: see [ADR-0009](ADR-0009-local-ai.md) |
| **Backups** | Off the premises (see below) | Never only in the same house as production |

If preferred, the roles can be swapped (Mac mini as production); the requirements below
apply to whichever machine is production.

### Safeguards required for home hosting
Running production at home moves the reliability and security responsibilities from a cloud
provider to SmartFuture. The new requirements NFR-057 to NFR-065 cover:

1. **Power:** the house has two Powerwall 3 batteries. Whether they switch over fast enough to
   replace a UPS is being checked (OQ-032). Until confirmed: a UPS (battery backup) for the production Mac, router and fibre terminal, with
   automatic clean shutdown when the battery runs low, and automatic restart when power
   returns.
2. **Internet:** the current provider is NURO; its fixed IP address options are being checked
   (OQ-032). A fibre line with a fixed IP address; optionally a backup mobile
   (4G/5G) connection. During a failover the IP address changes, so the bank and Odoo
   connections may pause, but staff can still work through the backup route.
3. **Backups off the premises:** encrypted daily backups, plus hourly copies of database
   changes (NFR-005, NFR-069), to an off-site
   location in Japan (for example encrypted cloud storage in a Japan region, or a device at
   another site), so a fire, theft or flood at home does not lose the data.
4. **Recovery:** if the production Mac fails, the system can be restored onto the other Mac
   from the off-site backups within the recovery target.
5. **Security of the home network:** only HTTPS (port 443) is open to the internet, through
   a firewall and reverse proxy; all administration happens over a private VPN (on the
   router or another always-on device), never directly from the internet; the server sits on a separate network
   segment from home devices.
6. **Encryption at rest:** disks are encrypted (FileVault). With FileVault on, a Mac that
   restarts after an unplanned power loss waits for someone to unlock it, so the UPS
   and clean shutdown matter. The Mac restarts automatically and
   then needs a login (NFR-064). With macOS 26 or later on Apple silicon, that unlock can be
   done remotely over SSH, so the VPN must not run on the locked Mac itself (NFR-068). When
   the owner is unavailable, a second trusted person at home does it (NFR-070).
7. **Monitoring from outside:** an external check alerts the owner's phone if the system
   becomes unreachable.
8. **Keeping up to date:** macOS, container and application security updates applied on a
   schedule.

### Packaging
The application is packaged as **containers** (NFR-051), so it can move to another Mac, or to
a cloud provider later, without changes.

## Alternatives considered
- **Cloud region in Japan for production:** higher reliability and less operational work, but
  a monthly cost and not SmartFuture's preference. Declined. Kept as a later option, since
  NFR-051 keeps the move possible.
- **Production on the PC:** rejected (noise).

## Consequences
- No monthly hosting bill; costs are the fixed IP line, UPS, off-site backup storage and electricity.
- The owner is responsible for keeping production running, including after power cuts,
  hardware failures and security incidents.
- Availability and recovery targets are adjusted to what a single home site can deliver
  (NFR-004, NFR-005; to confirm in OQ-028).
- Mizuho may assess the hosting set-up during API onboarding (OQ-009); the safeguards above
  should be documented for that review.
