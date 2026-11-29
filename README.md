## Andrei Ushakov

CIS student at Temple University Japan, based in Tokyo. I spend most of my time on
cloud networking and backend code, and the rest on offensive security.

### What I built this semester

**[multi-cloud-terraform](https://github.com/0xume/multi-cloud-terraform)** —
the same Linux web server in AWS, Azure and GCP from one Terraform root module.
I wrote it to pin down where the three providers actually diverge: a subnet sits
in exactly one AWS availability zone, spans every zone in Azure, and belongs to a
global network in GCP. Firewall rules attach to the instance in AWS, need a
mandatory priority in Azure, and attach to the network in GCP.

**[Class Schedule Builder](https://github.com/Naiipes/Class-Schedule-Builder)** —
a four-person project; I owned the backend. A backtracking generator that builds
conflict-free schedules from a course shortlist and prunes a branch the moment two
meetings overlap, a ranking score that orders results by free days, late starts and
gap time, and iCalendar export (RFC 5545) that imports straight into Google
Calendar with weekly recurrence and the right timezone. 225 pytest tests, GitHub
Actions on every pull request.

**Cyber Search** — a search engine over security write-ups and shell commands. I
built the Python pipeline: eleven sources, Atom feeds merged with sitemaps so the
whole back catalogue is covered and not just the newest ten posts, `robots.txt`
honoured, per-host rate limiting and a response cache so a failed rebuild falls
back to the last good copy. Metadata only, never article bodies, every entry
deep-linking back to its author. 6,670 entries validated against a JSON Schema and
deployed to Pages by a scheduled Action.

### Also

- GCP ↔ AWS Partner Cross-Cloud Interconnect over Terraform, dual-stack IPv4 and
  IPv6, stood up and torn down for a live demo
- Working through AWS SAA-C03
- Swift and SwiftUI apps from 2022 — SwiftUI animation, Combine, RxSwift, CoreData,
  ARKit body tracking. Archived, but they are where I started.

### Tools

Terraform · Python · Bash · Docker · AWS, GCP and Azure CLIs · Wireshark · Burp Suite

[@fragrantume](https://twitter.com/fragrantume)
