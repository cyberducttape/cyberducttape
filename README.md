# Stephan Loesevitz

**Linux Systems Engineer · Infrastructure Automation · Reliability Engineering · Open Source**

*Building software for the problems infrastructure engineers actually encounter.*

---

I'm a Linux systems engineer who enjoys understanding how infrastructure works beneath the abstraction layer — and building tools that make it more reliable, secure, and easier to operate.

My background is in production Linux environments, hosting infrastructure, server migrations, incident response, database recovery, security, and automation.

Many of my open-source projects started with a problem I encountered while operating real systems. Sometimes it was a repetitive administrative task. Sometimes it was a missing tool. Sometimes it was an existing solution that made a relatively simple problem unnecessarily complicated.

Rather than repeatedly working around those problems, I prefer building something that solves them.

**I believe good infrastructure software should make the operator's job easier without taking away the operator's control.**

---

## Featured Open-Source Projects

| Project | Language / Focus | Description |
|---|---|---|
| [**StePanel**](https://github.com/cyberducttape/StePanel) | Go · Infrastructure | Safety-first Linux hosting and infrastructure control plane |
| [**WayExpand**](https://github.com/cyberducttape/wayexpand) | Rust · Desktop Linux | Privacy-first, Wayland-native text expansion and workflow automation |
| [**MailSwiftSync**](https://github.com/cyberducttape/MailSwiftSync) | Mail Infrastructure | Observable, recoverable, and verifiable mailbox migrations |

### [StePanel](https://github.com/cyberducttape/StePanel)

**Infrastructure management without the black box.**

StePanel is an operator-focused Linux hosting control plane written in Go, designed around production safety, transparency, and recoverability.

Traditional hosting panels often hide the complexity of infrastructure. StePanel aims to manage that complexity without hiding what is happening underneath.

Development focuses on:

- Linux server and hosting administration
- cPanel and infrastructure migrations
- Durable background job execution
- Database administration
- Backup, restoration, and disaster recovery
- Resource management and capacity controls
- Operational auditing and diagnostics
- Failure recovery and production safety
- Reproducible releases

The objective is not to put a web interface on top of shell commands. It is to build infrastructure workflows that operators can inspect, understand, and trust.

[Explore StePanel →](https://github.com/cyberducttape/StePanel)

---

### [WayExpand](https://github.com/cyberducttape/wayexpand)

**Text expansion for the Linux desktop we actually use today.**

WayExpand is a privacy-first text expansion and productivity platform written in Rust, built specifically for modern Wayland environments.

Wayland introduces a fundamentally different approach to input handling, security, and application isolation. WayExpand embraces that architecture rather than treating Wayland as an inconvenient replacement for X11.

Features and development areas include:

- Native Wayland text expansion
- Graphical and command-line snippet management
- Developer and administrator workflow automation
- Espanso configuration import
- wlroots virtual keyboard integration
- libei/EIS integration
- Wayland input-method protocols
- Compositor and environment detection
- Local-first, privacy-conscious operation
- Backend diagnostics and troubleshooting

The goal is to make text expansion accessible to everyday Linux users while remaining powerful enough for developers, systems administrators, and infrastructure engineers.

*Text expansion on Wayland should be boringly reliable.*

[Explore WayExpand →](https://github.com/cyberducttape/wayexpand)

---

### [MailSwiftSync](https://github.com/cyberducttape/MailSwiftSync)

**Moving mail is easy. Proving that everything arrived is the difficult part.**

MailSwiftSync is a migration control plane designed around the operational challenges of moving mailboxes between environments.

Large mail migrations require more than transferring messages. They require visibility into what happened, what failed, what needs to be retried, and whether the destination contains what it should.

Development focuses on:

- Pre-migration discovery and validation
- Controlled mailbox synchronization
- Migration progress and visibility
- Failure detection and tracking
- Retry-safe operations
- Migration verification
- Operational audit history
- Recoverable migration workflows

The objective is to make mailbox migrations predictable, reviewable, recoverable, and verifiable.

Because a successful exit code is not necessarily proof of a successful migration.

[Explore MailSwiftSync →](https://github.com/cyberducttape/MailSwiftSync)

---

## Technical Toolbox

| Domain | Technologies |
|---|---|
| **Programming** | Go, Rust, Python, Bash |
| **Operating Systems** | RHEL, AlmaLinux, Debian, Ubuntu |
| **Infrastructure** | systemd, Docker, Kubernetes, Virtualization, VPS Infrastructure |
| **Automation** | Ansible, Git, Infrastructure as Code |
| **Web Infrastructure** | Apache, Nginx, cPanel/WHM, PHP-FPM |
| **Networking** | TCP/IP, DNS, Reverse Proxies, SSL/TLS |
| **Databases** | MySQL, MariaDB, PostgreSQL |
| **Security** | Linux Hardening, Firewall Management, Fail2ban |
| **Reliability** | Observability, Diagnostics, Capacity Planning, Disaster Recovery |
| **Operations** | Production Migrations, Incident Response, Performance Troubleshooting |

Technology is the toolbox. Understanding the system is the skill.

---

## What I Do

My work sits at the intersection of Linux systems engineering, infrastructure automation, software development, and operational reliability.

I'm particularly interested in solving problems involving:

- Production Linux infrastructure
- Complex server and application migrations
- Infrastructure automation and orchestration
- Database corruption, recovery, and reliability
- Application and infrastructure performance
- Observability and incident reconstruction
- Security hardening and infrastructure isolation
- Capacity planning and resource management
- Reliable operational tooling
- Reducing repetitive administrative work

I enjoy investigating not only why something failed, but also why the surrounding systems allowed that failure to become an operational problem.

---

## Engineering Philosophy

### Observe before changing.

Understand the current state of a system before attempting to modify it. Evidence is more useful than assumptions.

### Reduce the blast radius.

Infrastructure changes should have predictable consequences. A small failure should not become an unnecessarily large incident.

### Design for failure.

Retries, checkpoints, rollback strategies, useful logs, and recovery paths are part of the design — not features to add after something breaks.

### Automate repetition, not judgment.

Good automation removes repetitive work while preserving meaningful human control over high-impact decisions.

### Make infrastructure explainable.

An operator should be able to understand what a tool is doing, why it is doing it, and what happens when something goes wrong.

### Prefer reliability over unnecessary complexity.

The most impressive infrastructure is often the infrastructure nobody has to think about.

---

## Beyond the Happy Path

When building software, I'm often more interested in what happens when something goes wrong than when everything works as expected.

- What happens when a migration is interrupted?
- Can an operation be safely retried?
- What happens when a dependency becomes unavailable?
- Can an administrator understand the failure without reading the source code?
- Can someone unfamiliar with the project install and operate it successfully?
- Can the system recover without making the original problem worse?

These questions influence how I approach architecture, development, testing, documentation, and user experience.

Software is not finished simply because it works on the developer's machine.

---

## Currently Exploring

I'm continually expanding my knowledge across:

- Site Reliability Engineering (SRE)
- Platform engineering
- Distributed systems
- Kubernetes internals
- Infrastructure as Code
- Database storage engines and internals
- Linux kernel and operating system internals
- Observability and telemetry
- Secure systems programming with Go and Rust
- Infrastructure resilience and failure recovery

I enjoy taking technologies apart, understanding the underlying architecture, and exploring how I would build them from scratch.

---

## Open Source & Collaboration

I believe useful software comes from understanding real problems and being willing to question existing approaches.

My repositories are also places to experiment, learn, and collaborate.

Contributions, architecture discussions, bug reports, feature requests, documentation improvements, and constructive criticism are welcome.

You don't need to be a senior engineer to contribute. A fresh perspective, a well-described bug, or a confusing installation experience can be just as valuable as a pull request.

If you've encountered a Linux or infrastructure problem that you think deserves better tooling, I'd be interested in hearing about it.

---

## Connect With Me

| Platform | Link |
|---|---|
| LinkedIn | [Connect with me](https://www.linkedin.com/in/stephan-loesevitz-85646b225/) |
| Website | [cyberducttape.com](https://cyberducttape.com) |
| GitHub | [Explore my repositories](https://github.com/cyberducttape?tab=repositories) |

Open to conversations, collaboration, and opportunities involving **Linux systems engineering, infrastructure engineering, SRE, platform engineering, and infrastructure automation.**

---

*Understand the system. Question the abstraction. Reduce the complexity. Build something better.*
