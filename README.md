# Stephan Loesevitz | CyberDuctTape

**Linux Systems Engineer · Systems Administrator · Infrastructure Automation · Open-Source Developer**

*Building software for problems I've actually had to deal with.*

---

## 👋 About Me

I'm a Linux systems administrator who gradually went from writing scripts to make my own job easier to building full-fledged software.

My professional background includes production Linux infrastructure, web hosting, server migrations, database recovery, security, automation, and troubleshooting the kinds of problems that rarely have a convenient answer on Stack Overflow.

Many of my projects started with a simple question:

**Why am I still doing this manually?**

Others started because existing solutions were too complicated, too restrictive, or simply didn't solve the problem the way I needed them to.

I enjoy understanding how technology works beneath the abstraction layer. Whether it's recovering a corrupted database, investigating a Linux desktop integration issue, or building a hosting control panel, I want to understand what's actually happening.

And occasionally, a small weekend script turns into an entire software project.

That's how CyberDuctTape came to be.

---

## 🚀 My Open-Source Projects

| Project | Technology | Purpose |
|---|---|---|
| [StePanel](https://github.com/cyberducttape/StePanel) | Go | Linux hosting and infrastructure management |
| [WayExpand](https://github.com/cyberducttape/wayexpand) | Rust | Wayland text expansion and productivity |
| [MailSwiftSync](https://github.com/cyberducttape/MailSwiftSync) | Rust | Reliable, verifiable mailbox migrations |
| [Screamless](https://github.com/cyberducttape/ScreemLess) | Rust | Infrastructure dependency discovery |

### 🖥️ [StePanel](https://github.com/cyberducttape/StePanel)

**Infrastructure management without the black box.**

An open-source Linux hosting control panel designed around the needs of actual systems administrators.

- Website and hosting management
- cPanel migrations
- Database administration
- Backup verification and restoration
- Durable background jobs
- Security and operational auditing
- Resource management
- Disaster recovery

I wanted to build a hosting control panel that doesn't hide infrastructure from the people responsible for maintaining it.

A backup that has never been restored is an assumption, not a recovery strategy.

**Status:** Operator Beta.

[Repository](https://github.com/cyberducttape/StePanel) · [Releases](https://github.com/cyberducttape/StePanel/releases) · [Issues](https://github.com/cyberducttape/StePanel/issues)

---

### ⌨️ [WayExpand](https://github.com/cyberducttape/wayexpand)

**Type less. Keep your words local.**

A privacy-first text expansion and productivity application built for modern Wayland desktops.

- Local, offline text expansion
- Graphical and terminal-based snippet management
- Infrastructure and developer templates
- Espanso configuration import
- Desktop environment detection
- Guided first-time setup
- Multiple Wayland input backends
- No cloud account or telemetry

One of my biggest development priorities is making text expansion work across as many Linux desktop environments and Wayland compositors as possible.

Because working on my desktop isn't the same as working on yours.

**Status:** Active development, with compositor compatibility and reliability continuously being improved.

[Repository](https://github.com/cyberducttape/wayexpand) · [Releases](https://github.com/cyberducttape/wayexpand/releases) · [Issues](https://github.com/cyberducttape/wayexpand/issues)

---

### 📬 [MailSwiftSync](https://github.com/cyberducttape/MailSwiftSync)

**Moving email is easy. Proving everything arrived is the difficult part.**

A local-first mailbox migration control plane built around real-world migration challenges.

- Migration planning and validation
- Pre-migration rehearsals
- Bulk mailbox synchronization
- Migration progress monitoring
- Failure tracking
- Recoverable migration workflows
- Post-migration verification
- Operational audit history

Anyone who has performed large email migrations knows that a successful exit code doesn't necessarily mean a successful migration.

MailSwiftSync aims to make migrations predictable, observable, recoverable, and verifiable.

**Status:** Technical Preview.

[Repository](https://github.com/cyberducttape/MailSwiftSync) · [Releases](https://github.com/cyberducttape/MailSwiftSync/releases) · [Issues](https://github.com/cyberducttape/MailSwiftSync/issues)

---

### 🔍 [Screamless](https://github.com/cyberducttape/ScreemLess)

**Stop the scream test.**

Every experienced systems administrator has probably encountered this conversation:

> Can we shut down this server?
>
> What does it do?
>
> Nobody knows.
>
> Let's turn it off and see who complains.

Screamless is an experimental infrastructure dependency discovery and server archaeology tool intended to help administrators make better-informed decisions.

- Inbound and outbound dependency discovery
- Passive infrastructure observation
- Dependency confidence assessment
- Decommissioning analysis
- Preflight checks
- Infrastructure reporting

Because undocumented infrastructure should be investigated before it becomes an incident.

**Status:** Experimental.

[Repository](https://github.com/cyberducttape/ScreemLess) · [Releases](https://github.com/cyberducttape/ScreemLess/releases) · [Issues](https://github.com/cyberducttape/ScreemLess/issues)

---

## 🌍 Why My Software Speaks Multiple Languages

You might notice that several of my projects include language options beyond English.

There's a personal reason for that.

I'm originally from Germany, and my wife is from Indonesia. Coming from a multicultural household gives me an appreciation for how important language can be when interacting with technology.

That is why English, German, and Indonesian are among the languages I prioritize in my software.

- 🇺🇸 English — English
- 🇩🇪 German — Deutsch
- 🇮🇩 Indonesian — Bahasa Indonesia

But I don't want language support to stop there.

### Help My Software Speak Your Language

I would love to see my projects translated into more languages with the help of the open-source community.

Whether you speak Spanish, French, Portuguese, Japanese, Arabic, Hindi, Polish, Korean, or any other language, your contributions are welcome.

You can help by:

- Creating new language packs.
- Improving existing translations.
- Correcting awkward or inaccurate wording.
- Reporting untranslated interface elements.
- Identifying regional formatting and localization issues.
- Translating documentation and installation instructions.

**You don't need to be a programmer to make a meaningful contribution to open source.**

If you're interested in adding your language, open an issue in the relevant repository so we can work out the best approach together.

Good software shouldn't require everyone to speak the developer's language.

---

## 🛠️ My Technical Toolbox

| Area | Technologies |
|---|---|
| Programming | Go, Rust, Python, Bash |
| Linux | AlmaLinux, RHEL, Debian, Ubuntu |
| Infrastructure | systemd, Docker, Kubernetes, Virtualization |
| Automation | Ansible, Git, Infrastructure as Code |
| Web Infrastructure | Apache, Nginx, PHP-FPM |
| Hosting | cPanel/WHM, DirectAdmin, CWP |
| Databases | MariaDB, MySQL, PostgreSQL |
| Networking | TCP/IP, DNS, BIND, SSL/TLS, Reverse Proxies |
| Security | Linux Hardening, Firewalls, Fail2ban, ModSecurity |
| Disaster Recovery | Veeam, QNAP, Backup and Restoration |
| Operations | Incident Response, Migrations, Troubleshooting |
| Development | Automated Testing, CI/CD, Code Auditing, AI-Assisted Development |

Technology is the toolbox. Understanding the system is the skill.

---

## 🧠 How I Approach Software Development

Coming from a systems administration background influences how I build software.

I tend to think about failure before success.

- What happens if the process is interrupted?
- What happens if a dependency is unavailable?
- What happens if permissions are incorrect?
- Can the operation be safely retried?
- Can the user recover without losing data?
- Can someone install it without reading the entire source code?
- Will it work outside my own development environment?

These aren't edge cases. They're normal production conditions.

### My Engineering Principles

**Observe before changing.**  
Understand the current state before attempting to fix it.

**Reduce the blast radius.**  
A small failure shouldn't become a major incident.

**Design for failure.**  
Recovery, rollback, diagnostics, and useful error messages belong in the architecture.

**Automate repetition, not judgment.**  
Automation should reduce administrative work without removing meaningful human control.

**Make the first five minutes count.**  
Installation and first-time setup deserve just as much attention as advanced features.

**Never confuse a passing test with a working product.**  
Automated tests are essential, but real-world environments rarely behave exactly like development environments.

**Prefer useful software over impressive architecture.**  
Complexity should solve a problem, not create another one.

---

## 🤖 AI-Assisted Software Development

I'm also interested in how AI and coding agents are changing software development, particularly for people coming from an infrastructure and systems administration background.

I use AI-assisted development as part of an engineering workflow that includes:

- Architecture discussions and design reviews
- Implementation planning
- Independent code audits
- Regression testing
- Security analysis
- First-time installation reviews
- Cross-platform compatibility analysis
- Documentation and troubleshooting

AI can accelerate development, but it doesn't remove the need to understand architecture, verify assumptions, review code, and test against actual operating environments.

Generating code is becoming easier.

Building reliable software is still engineering.

---

## 📚 Currently Exploring

I'm continually expanding my knowledge in areas including:

- Site Reliability Engineering
- Platform Engineering
- Distributed Systems
- Database Storage Engines
- Database Corruption and Recovery
- Linux Kernel Internals
- Wayland Protocols
- Kubernetes Internals
- Secure Systems Programming
- Observability and Telemetry
- AI-Assisted Engineering Workflows
- Model Context Protocol (MCP)

I particularly enjoy taking existing technologies apart, understanding how they work, and exploring how I would build them from scratch.

There's a significant difference between knowing how to use a technology and understanding why it works.

---

## 🤝 Contributions Are Welcome

You don't need to be an experienced software engineer to contribute to my projects.

Some of the most valuable contributions come from people who simply try to use the software and report what doesn't work.

I'm interested in:

- Bug reports
- Language packs and translations
- Documentation improvements
- Installation and setup feedback
- Linux distribution compatibility testing
- Desktop and compositor compatibility testing
- Security reviews
- Performance improvements
- Feature suggestions
- Architecture discussions
- Pull requests
- Constructive criticism

Especially if you're using a different Linux distribution, desktop environment, hardware architecture, or language than I am.

Your environment may expose a problem that my own testing never would.

If something doesn't work, please tell me.

If something is unnecessarily complicated, please tell me that too.

That's how software gets better.

---

## 💼 Professional Interests

I'm open to professional conversations, collaboration, and opportunities involving:

- Linux Systems Engineering
- Infrastructure Engineering
- Site Reliability Engineering (SRE)
- Platform Engineering
- Infrastructure Automation
- Systems Programming
- Technical Operations
- Disaster Recovery and Infrastructure Resilience

I enjoy working where infrastructure, automation, and software development intersect.

---

## 🔗 Connect With Me

| Platform | Link |
|---|---|
| Website | [cyberducttape.com](https://cyberducttape.com) |
| LinkedIn | [Stephan Loesevitz](https://www.linkedin.com/in/stephan-loesevitz-85646b225/) |
| GitHub | [Explore my repositories](https://github.com/cyberducttape?tab=repositories) |

---

*Understand the system. Question the abstraction. Reduce the complexity. Build something better.*

**And when all else fails, there's always CyberDuctTape.**
