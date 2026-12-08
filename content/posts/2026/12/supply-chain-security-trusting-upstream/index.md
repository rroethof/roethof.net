---
title: "Supply Chain Security: 27 Years of Warnings, and We Still Trust Upstream"
slug: supply-chain-security-trusting-upstream
date: 2026-12-08
lastmod: 2026-12-08
draft: false
author: "Ronny Roethof"
cover: posts/2026/12/supply-chain-security-trusting-upstream/cover.png

categories:
- security-privacy
- devops-infrastructure

tags:
- supply-chain-security
- hashicorp
- patch-management
- renovate
- iso27001

summary: "The recent HashiCorp breach reignited a decades-old discussion about upstream trust, private repositories and dependency management."
description: "From FTP mirrors in 1999 to HashiCorp in 2026: managing software supply chain risks with private repositories, N-1 releases, pinning and Renovate."
---

The recent compromise of HashiCorp's CI infrastructure reignited a discussion I have been having for years about upstream software distribution, automated patch management and the amount of control we delegate to external suppliers. It is also a subject I believe deserves considerably more attention in 2027, particularly within organisations operating substantial infrastructure estates and those working towards more mature information security management.

The incident led to an interesting discussion with Henk from EHGN about version pinning, private mirrors and dependency management. His position was that dependencies should be explicitly pinned, with automation taking care of subsequent version changes. My preference, particularly for traditional Linux infrastructure, is to maintain private repositories and control software releases centrally. During that discussion, he introduced me to Renovate, a tool I had not previously worked with.

Considering that most of the infrastructure I work with still consists of physical servers and virtual machines, rather than infrastructure managed entirely through Kubernetes or other declarative platforms, my initial response was very much influenced by traditional operating system management. Maintaining individual package pins across hundreds of servers is not something I particularly want to introduce. However, the discussion made it clear that we were addressing essentially the same problem at different layers of the infrastructure.

Before getting into the technical implementation, I want to go back a few decades. Judging by some of the discussions surrounding HashiCorp, you would almost think software supply chain attacks were a consequence of modern DevOps practices. Those of us who have been maintaining Unix and Linux infrastructure since the days of FTP mirrors will remember otherwise.

## What happened at HashiCorp?

On 5 December 2026, HashiCorp identified suspicious activity involving its continuous integration infrastructure. [Research published by Aikido Security](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk) on 7 December describes the abuse of two HashiCorp bot accounts across twelve GitHub repositories. The researchers found evidence of credential exfiltration from at least six repositories, including Vault, Packer, the developer portal and several major Terraform providers.

According to the researchers, the potentially compromised secrets included release-signing credentials, Artifactory access, cloud identity tokens and credentials associated with the Terraform Registry. These credentials are particularly sensitive because they are associated with the infrastructure responsible for building, signing and publishing software that downstream organisations routinely install.

HashiCorp subsequently published security bulletin [HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844), confirming an investigation into unauthorised activity affecting its software build, signing and distribution infrastructure. The bulletin of 7 December 2026 states that HashiCorp had not identified evidence of compromise affecting published community or enterprise releases. At the time of the bulletin, the investigation remained ongoing, with restrictions on new releases while potentially affected credentials were being addressed.

It is important to distinguish between compromising the infrastructure responsible for publishing software and actually distributing compromised software. The former creates the possibility of the latter, but it does not automatically establish that downstream systems have been affected.

Of particular interest to me is HashiCorp's recommendation to use Terraform dependency lockfiles to prevent unintended changes to provider versions and temporarily suspend automated upgrades of Terraform, its providers and other HashiCorp software. The supplier itself is recommending that customers interrupt automated software upgrades while the integrity of its release infrastructure is being investigated.

This is precisely why I prefer to separate upstream synchronisation from production release approval. When a supplier issues such an advisory, I want to be able to suspend distribution centrally without having to modify hundreds of individual systems, deployment pipelines or application configurations.

Digital signatures remain essential for establishing authenticity and integrity. However, a signature establishes that particular content was signed using a particular key. It does not independently establish that the content is safe or that the infrastructure responsible for producing the signature was operating as intended.

If an attacker compromises the build infrastructure before an artifact is signed, or obtains access to the signing process itself, malicious software may successfully pass the verification mechanisms we rely on. The cryptography can function exactly as designed while the surrounding trust model fails.

This is a problem we have encountered several times over the past few decades.

## Some of us remember FTP mirrors

When I started working with Unix and Linux, installing software often involved downloading a tarball from an FTP server, verifying its checksum, compiling it and installing it. FreeBSD, Apache, qmail, djbdns, Sendmail and countless other open-source components formed the infrastructure many of us maintained. Although the tooling was considerably different from what we use today, we were already dependent on upstream software distribution infrastructure.

Operating system distributions, public FTP servers, university mirrors and individual software maintainers were all part of that ecosystem. We trusted the integrity of the files they provided, and where checksums or signatures were available, we used them to establish whether those files matched what the publisher intended to distribute.

In January 1999, CERT published an advisory concerning compromised TCP Wrappers source archives. Modified versions of the software had appeared on several FTP distribution servers, including infrastructure at Eindhoven University of Technology. TCP Wrappers was software specifically intended to improve the security of Unix systems, making its compromised distribution particularly concerning. Organisations installing a component intended to protect their infrastructure could instead introduce malicious code into that infrastructure.

In 2001, the Apache Software Foundation experienced a compromise of its infrastructure after credentials were captured through a modified SSH client at SourceForge. The affected server hosted source code repositories and served as a distribution point for Apache software. Following the incident, the foundation audited its source code and software distributions, reporting no evidence that either had been compromised.

The Apache incident is interesting because it illustrates how trust relationships between organisations can become part of the attack surface. The initial compromise did not need to originate within Apache's own software. A compromised component elsewhere in the ecosystem provided access to credentials that could subsequently be used against Apache's infrastructure.

The following year, OpenSSH, Sendmail, tcpdump and libpcap all experienced incidents involving compromised source code distribution. These were fundamental components of the infrastructure we were responsible for maintaining and securing, rather than obscure applications with limited adoption. OpenSSH provided remote administration, Sendmail handled electronic mail, and tcpdump and libpcap were essential network diagnostics tools.

In 2008, Red Hat reported an intrusion in which the attacker managed to get a small number of tampered OpenSSH packages signed. Red Hat stated that it was highly confident its official software distribution network, Red Hat Network (RHN), had not been compromised. The incident demonstrated the potential consequences of compromised package signing infrastructure: malicious software could carry a legitimate digital signature.

Nearly eighteen years later, we are discussing remarkably similar concerns surrounding HashiCorp. The mechanisms through which software is distributed have changed considerably, but the underlying trust relationships remain familiar.

What has changed is the speed and scale of distribution. Where a system administrator previously downloaded and installed software deliberately, contemporary infrastructure can retrieve thousands of external components through automated build systems, package managers, container registries and deployment pipelines without requiring a human to explicitly approve each retrieval.

That automation provides enormous operational benefits, but it also changes the potential impact of a compromised upstream source.

## Twenty-seven years of warnings

The following list is far from exhaustive, but it illustrates how frequently attackers have targeted the people, infrastructure and processes responsible for delivering software.

| Year | Incident | Affected component or trust relationship |
|---|---|---|
| 1999 | TCP Wrappers | FTP distribution archives |
| 2001 | Apache / SourceForge | SSH client and infrastructure credentials |
| 2002 | OpenSSH | Source code distribution |
| 2002 | Sendmail | Official software distribution |
| 2002 | tcpdump / libpcap | Source code archives |
| 2007 | WordPress | Official release archive |
| 2008 | Red Hat / OpenSSH | Package signing infrastructure |
| 2010 | ProFTPD | Software distribution |
| 2011 | kernel.org | Linux development infrastructure |
| 2016 | Linux Mint | Operating system installation images |
| 2017 | CCleaner | Software release process |
| 2017 | NotPetya / M.E.Doc | Software update mechanism |
| 2018 | npm event-stream | Maintainer trust and dependencies |
| 2019 | PHP PEAR | Installation script distribution |
| 2020 | SolarWinds Orion | Build and release infrastructure |
| 2021 | Codecov | CI/CD upload script |
| 2021 | PHP | Attempted source code backdoor |
| 2023 | 3CX | Software build and distribution |
| 2024 | XZ Utils | Maintainer trust and release archives |
| 2024 | Polyfill.io | External JavaScript service |
| 2025 | tj-actions/changed-files | GitHub Actions |
| 2025 | Salesloft Drift | SaaS integration and OAuth credentials |
| 2025 | Shai-Hulud | npm packages and developer credentials |
| 2026 | HashiCorp | CI infrastructure and potentially exposed release credentials |

Not every incident in this table resulted in malicious software reaching end users. Some involved compromised development or distribution infrastructure where further distribution was prevented, while others involved abuse of trusted integrations rather than manipulation of software packages. That distinction is important when assessing the actual consequences of an incident, but all of them illustrate weaknesses in technical trust relationships.

Several cases deserve a closer look because they demonstrate different aspects of the problem.

### Linux Mint

In February 2016, the Linux Mint project reported that its website had been compromised and that visitors had been directed towards a modified installation ISO containing a backdoor. Users believed they were downloading an official operating system installation image through the project's website, while the actual image had been replaced.

This is particularly relevant to infrastructure provisioning. We often spend considerable effort defining hardening standards, configuration management policies and security baselines, but those measures assume that the operating system on which they are applied can be trusted.

A compromised installation image potentially undermines that assumption before the system has even entered production. Maintaining known installation media, verifying signatures and retaining provenance information should therefore be considered part of the infrastructure provisioning process.

### npm event-stream

The 2018 event-stream incident demonstrated a rather different problem. A new maintainer obtained control over a widely used npm package and introduced a malicious dependency targeting a particular downstream application.

The interesting aspect of the incident was that consumers did not necessarily introduce the malicious component explicitly. It arrived through a dependency of another package. This is a recurring problem in application ecosystems, where a relatively small application may depend on hundreds or thousands of components through several layers of transitive dependencies.

Maintaining an inventory of direct dependencies alone is insufficient in such environments. The resolved dependency tree, the lockfile and the resulting build artifact all need to be considered when determining what software has actually been introduced.

### SolarWinds

In 2020, malicious code was introduced into the SolarWinds Orion build process and distributed through official, digitally signed software updates. Customers installed those updates through the distribution channels they were expected to trust.

The incident demonstrated the limitations of relying on digital signatures without considering the integrity of the build and release process. The software had passed through an apparently legitimate distribution mechanism, and downstream organisations had little reason to suspect that the artifact itself was compromised.

It also illustrates why a vulnerability scanner or package signature check cannot be the only control relied upon when introducing software. Monitoring the behaviour of deployed software, limiting its privileges and controlling access between systems remain important even when that software originates from an established supplier.

### PHP

In March 2021, two malicious commits appeared in the official PHP Git repository. The modifications targeted `ext/zlib/zlib.c`, the PHP integration for zlib, and attempted to introduce a backdoor into PHP. Both commits were discovered before they reached an official release.

The subsequent investigation identified password-based authentication as the mechanism used to submit the malicious commits, with a potential compromise of the project's user database. Following the incident, the PHP project reset user passwords and moved its primary source code repositories to GitHub.

Considering how much of the internet depends on PHP, the potential consequences were substantial. The incident also illustrates why identity management, authentication controls and administrative access to development infrastructure are integral parts of software supply chain security.

### 3CX

The 2023 compromise of 3CX demonstrated how one supply chain attack can facilitate another. According to the investigation by Mandiant, the initial compromise involved a previously compromised version of X_TRADER software. This eventually led to the compromise of the software distribution process at 3CX itself, turning a downstream consumer of compromised software into an upstream supplier of compromised software.

This is particularly relevant when considering the scope of supplier risk assessments. A supplier's own security controls may be reasonably mature, but that supplier also depends on software, infrastructure and services operated by other organisations. The resulting dependency chain can extend far beyond the direct contractual relationship between an organisation and its supplier.

We cannot reasonably assess every organisation involved in every dependency chain, but we should at least understand the critical dependencies within the parts of the chain we can influence.

### XZ Utils

The XZ Utils incident in 2024 was particularly relevant to those of us operating Linux infrastructure. Malicious code was introduced into versions 5.6.0 and 5.6.1 after a prolonged period in which trust had been established within the project. The attack targeted the release process and attempted to interfere with SSH authentication under particular conditions.

The manipulation of release artifacts was particularly interesting, as reviewing the source repository alone would not necessarily have revealed everything introduced through the distributed release archives. This is one of the reasons reproducible builds and the relationship between source code, build processes and published artifacts deserve attention.

The compromise was discovered after a developer investigated unusual performance behaviour. Fortunately, many stable Linux distributions had not yet incorporated the affected versions. Their existing release policies limited the exposure of their users, providing a practical example of the benefits of not immediately following the latest upstream releases.

That does not mean stable release policies will prevent every supply chain attack. A malicious component can remain undetected long enough to reach stable distributions as well. Nevertheless, controlled release policies can reduce exposure to newly introduced problems and provide additional opportunities for independent investigation before widespread deployment.

## Systemic dependency risks

Supply chain security should not be limited to deliberately compromised software. A serious vulnerability in a widely used component can cause similar operational problems, particularly when organisations lack visibility into the dependencies used by their applications.

Some of us still remember the zlib vulnerability from March 2002. A memory management issue affected numerous applications, including software that incorporated its own copy of the library. Updating the operating system package did not necessarily resolve the vulnerability everywhere, as statically linked applications and software containing bundled copies required separate attention.

This remains an important distinction today. A package inventory may show that the system-provided library has been updated, while an application or container image continues to include a vulnerable copy. The presence of an updated operating system package does not establish that every dependent application has been remediated.

The same problem has appeared repeatedly since then, including Heartbleed in OpenSSL in 2014 and Log4Shell in 2021. These were vulnerabilities rather than established examples of deliberately compromised software distribution. Nevertheless, they exposed many of the same weaknesses in software inventory, dependency management and incident response.

Organisations needed to establish which applications contained the affected components, where they were running, whether the vulnerable functionality was exposed and how the software could be updated. For many, that turned into a considerable amount of manual investigation involving application owners, infrastructure administrators, suppliers and security teams.

The distinction between an intentional supply chain attack and a vulnerability in a shared dependency matters when determining the appropriate incident response. It does not remove the need for many of the same underlying capabilities, particularly accurate inventories, controlled software distribution and the ability to identify affected production workloads.

### PHP2Shell and the Dutch hosting industry

On 21 October 2026, the consequences of widespread technical dependency became particularly visible in the Netherlands. Two critical PHP vulnerabilities, collectively referred to as PHP2Shell, prompted hosting providers and government organisations to take websites offline as a precaution. Commercial websites, webshops and public services became temporarily unavailable, including the website of the Dutch National Cyber Security Centre.

The vulnerabilities themselves were not evidence of a deliberate supply chain attack. By 23 October 2026, Kinsta alone had blocked more than 550,000 requests targeting the vulnerabilities, without finding evidence of successful breaches on its hosting platform. Regardless of whether individual exploitation attempts succeeded elsewhere, the precautionary shutdowns had already demonstrated the operational consequences of relying on a widely shared software component.

A website operator may depend on a hosting provider, which in turn depends on a control panel vendor, operating system maintainers and the PHP project. When something goes wrong, the ability to resolve the problem depends on the entire chain. A customer may be entirely dependent on its hosting provider, while that hosting provider may be waiting for updated packages from another supplier.

For organisations delivering critical online services, this creates a business continuity risk as well as a security risk. Even when the affected organisation has effective internal security controls, it may have limited influence over the availability of the software needed to restore its services.

This is one of the reasons I believe supply chain risks deserve considerably more attention in 2027, both within technical infrastructure management and within broader information security programmes.

## Supplier management needs technical depth

Within information security management, supply chain risks are often addressed through supplier assessments, contractual agreements, certifications and periodic reviews. I have seen plenty of supplier registers containing company names, contact details and contractual responsibilities. What I see considerably less often is an accurate overview of the technical relationships between those suppliers and the organisation's infrastructure.

When a supplier reports a security incident, I want to know which applications depend on that supplier, which systems exchange data with it, which credentials are involved and who has the authority and technical ability to interrupt those connections. Knowing the name of the supplier's account manager is useful, but it does not necessarily help an infrastructure administrator determine which systems need to be isolated or which credentials need to be revoked.

Consider a typical API integration. A development team connects an internal application to an external SaaS platform, creates a service account, generates an API token and configures the integration. The project is completed, the application is handed over and everyone moves on. Depending on the organisation, the integration may never have been formally registered within infrastructure management because it did not require a new server, firewall rule or other conventional infrastructure change.

Several years later, the supplier reports a security incident. Who still owns that integration? Which permissions were granted? What data can the supplier access? Is the original service account still being used, and can those credentials be revoked without affecting unrelated services?

These questions should not require an investigation involving half the organisation before incident response can even begin. The answers should already be available through the combination of supplier management, application ownership, configuration management and technical integration records.

## API integrations as part of the supply chain

The Salesloft Drift incident in 2025 illustrated the risks associated with trusted SaaS integrations. Compromised OAuth credentials associated with the integration were used to access Salesforce environments belonging to downstream customers. No malicious operating system update was required, as an existing integration already provided access.

This is particularly relevant to organisations increasingly adopting SaaS platforms, where integration between services can take place without any involvement from the traditional infrastructure team. A user or application administrator may grant an external application access to an existing platform without introducing any identifiable connection through the organisation's own network.

I would therefore like to see technical integration registers become a more common part of Information Security Management Systems (ISMS). For each relevant integration, the organisation should maintain information about:

- The applications and suppliers involved.
- Technical and business ownership.
- The purpose and direction of the integration.
- The data being exchanged and its classification.
- Authentication mechanisms and credential references.
- Granted permissions and OAuth scopes.
- Available logging and monitoring.
- Procedures for revoking credentials or suspending the integration.
- Dependencies on the continued availability of the supplier.

The credentials themselves should obviously remain within an appropriate secrets management system. An ISMS or CMDB should contain references to the relevant credentials and their owners, rather than becoming another location where API tokens, passwords or private keys are stored.

Outgoing integrations should receive the same attention as incoming connections. In traditional infrastructure management, we often focus on services exposed to the internet, while outbound connections are treated primarily as a firewall or proxy configuration issue. An outgoing integration may nevertheless provide an external party with access to sensitive information or create a dependency on the integrity and availability of an externally operated service.

SaaS-to-SaaS integrations deserve particular attention because they may operate entirely outside the organisation's own network. An organisation cannot rely exclusively on its firewalls and network monitoring to establish what happens between two externally hosted services.

I would periodically validate the integration register against available API logs, identity logs, cloud audit logs, DNS queries and network telemetry. The objective is to compare the documented technical relationships with the relationships actually observed within the available infrastructure and services.

There will inevitably be limitations. DNS and network telemetry do not necessarily reveal the purpose of an API call or the data exchanged, while some SaaS providers may offer only limited audit logging. Where visibility is insufficient, that limitation should be documented together with the associated risk and any available compensating measures.

The organisation should also establish who can suspend an integration during an incident. Revoking an OAuth grant, disabling a service account, blocking an endpoint or rotating an API token may require different administrative privileges. Those responsibilities should be established before they are needed.

## Automated patch management and upstream trust

I am a strong advocate of infrastructure automation, including automated patch management. Maintaining hundreds of Linux servers manually is inefficient, error-prone and difficult to scale. Configuration management and unattended updates are essential tools for maintaining a consistent security baseline, and I have no intention of returning to individually managing software updates on every server.

What concerns me is how frequently automated patching is implemented without equivalent control over the software source. Consider an organisation operating several hundred Debian or Rocky Linux servers. Each server communicates directly with public package repositories and installs whatever updates are available during its scheduled maintenance window.

When everything upstream works as intended, this is a perfectly functional patch management system. If upstream is compromised, however, that same infrastructure becomes an efficient distribution mechanism for compromised software. By the time the organisation becomes aware of an incident, the affected package may already have reached most of its production systems.

The potential exposure is particularly significant because operating system packages are generally installed with elevated privileges. A package installation can execute maintainer scripts, modify system configuration, replace executable files and introduce or modify system services. A package manager does not inherently know whether those actions are legitimate or malicious.

Operating system repositories are only part of the problem. A reasonably ordinary infrastructure environment may consume software from numerous independent sources:

- Debian and RPM package repositories.
- Third-party operating system repositories.
- Container registries.
- Python Package Index.
- npm registries.
- PHP Composer repositories.
- Terraform provider registries.
- Ansible Galaxy.
- Helm repositories.
- GitHub Actions.
- External installation scripts and standalone binaries.

Some of these sources are explicitly managed by infrastructure teams. Others are introduced through application builds, container definitions or deployment automation. Transitive dependencies make the situation more complicated, as a package explicitly selected by a developer may introduce several additional packages maintained by entirely unrelated parties.

Controlling the operating system repository does not prevent an application build from retrieving a compromised Python dependency, just as controlling a container registry does not prevent a Terraform deployment from obtaining a new provider directly from an external registry.

We cannot reasonably assess every maintainer or manually review every line of third-party code, but we can exercise considerably more control over when and how their software enters our infrastructure.

## Private mirrors and controlled releases

For larger organisations, particularly those maintaining substantial Linux estates, I would seriously consider operating internally managed software repositories. I am not referring to a caching proxy or a mirror that automatically republishes everything it receives from upstream, but to repository infrastructure that separates upstream synchronisation from production release approval.

A conventional caching proxy can reduce external bandwidth consumption and improve download performance. A conventional mirror can improve availability and reduce dependence on individual upstream servers. Both are useful, but neither necessarily provides control over which software versions are available to production systems.

What I want is the ability to retain a consistent repository state, validate it and decide when that state becomes available to production. Upstream synchronisation can run automatically without automatically changing the packages presented to production systems.

A simplified architecture could look like this:

![Controlled software distribution pipeline from external repositories through upstream verification, staging mirrors and immutable snapshots. Regular updates undergo an observation period and technical testing, while security updates follow an expedited review and focused testing process. Both paths require release approval before publication to the production repository, followed by canary deployment and phased rollout.](repository-release-pipeline.png)

The initial synchronisation process retrieves software and repository metadata from approved upstream sources. Incoming signatures, repository metadata and artifact checksums are verified before the software is accepted into the staging environment. Consistent repository snapshots are then created, providing identifiable candidate baselines for subsequent validation.

Regular updates follow an observation period and the relevant technical testing process, while urgent security updates have a separate, expedited release path. Once a candidate has been approved, the production repository can be updated to expose that specific repository state.

When a supplier reports compromised releases or signing infrastructure, the organisation can immediately suspend promotion while production systems continue consuming the previously approved repository state. There is no need to reconfigure hundreds of individual servers or hope that every system administrator has received and acted upon the advisory.

This is precisely the sort of capability that would be useful in responding to the recent HashiCorp advisory. The same principle can be applied to operating system packages, Terraform providers, container images and other internally managed software distribution channels.

### An N-1 release policy

My preference for regular infrastructure updates is to maintain an N-1 style release policy where appropriate. By N-1, I mean operating on a previously approved repository baseline rather than automatically consuming the newest upstream release.

I would not independently select the second-newest version of every package. Linux distributions contain thousands of interconnected packages, with dependencies that may require particular library versions or associated updates. Independently selecting previous package versions could introduce combinations that have never been tested together and may not even satisfy the package manager's dependency resolution requirements.

The release unit should therefore be a consistent repository snapshot or approved package set. In practice, the organisation maintains an internal release sequence that is independent of the number of releases published by upstream maintainers.

An organisation could maintain the following repository channels:

| Channel | Purpose |
|---|---|
| Upstream | Newly synchronised external packages |
| Staging | Candidate repository snapshots |
| Testing | Packages undergoing technical validation |
| Production | Current approved production baseline |
| Previous | Previous approved production baseline |
| Security | Expedited security updates |

For regular updates, an initial observation period of 24 hours could provide an opportunity to identify upstream problems before they reach production. Depending on the software, its release frequency and the criticality of the environment, a longer period may be appropriate.

The observation period should provide time to monitor upstream advisories, distribution security announcements, maintainer notifications and other relevant information. It should not simply be a scheduled delay after which every package is automatically considered trustworthy.

Production systems remain on the approved baseline until a new snapshot has completed the relevant checks and is promoted. The previous baseline remains available for reproducibility and recovery, while additional historical snapshots may be retained according to the organisation's operational and incident response requirements.

For organisations managing several operating system releases, the same process should be implemented independently for each supported distribution and release. A Debian stable repository snapshot is not interchangeable with a Rocky Linux repository snapshot, and different server profiles may have different third-party repository requirements.

The important aspect is that production consumes an identifiable and controlled release state. Two servers assigned to the same baseline should have access to the same approved package set, regardless of when they perform their scheduled update.

### What if an attacker publishes two versions?

During my discussion with Henk, he raised a valid objection to N-1: what happens if a malicious actor publishes two compromised versions? If our automation simply selects the second-most-recent release, it will still retrieve compromised software.

He is right. That is exactly why I would not implement N-1 as an algorithm that blindly follows upstream. A numerical offset between production and the latest external release is not a security control if an external party can manipulate both releases.

The production repository should reference a known, explicitly approved snapshot. Publishing additional upstream versions must not change that snapshot, and the organisation must be able to suspend promotion, exclude affected packages and retain previously approved artifacts.

The approval process itself needs to be supported by reasonable controls. Those might include reviewing package changes, checking security advisories, validating build provenance where available, scanning artifacts and performing representative technical tests. The level of validation should depend on the software and the potential consequences of its compromise.

Of course, malicious software can remain undetected for considerably longer than 24 hours, and an approved snapshot may already contain compromised software. A sophisticated backdoor may not produce an operational failure or an obvious security alert during testing.

The purpose of this approach is to control change, reduce immediate exposure and provide an opportunity to intervene. It does not establish that the software is safe. The same applies to version pinning: an explicitly pinned malicious dependency remains malicious.

A private repository without controlled promotion is simply another mirror. An N-1 policy without meaningful validation is simply delayed automation. Both can provide operational benefits, but neither should be presented as a complete solution to software supply chain security.

### Security updates require a separate release path

Delaying all updates by a fixed period is difficult to justify when an actively exploited vulnerability affects internet-facing infrastructure. An organisation needs to balance the risk of introducing newly published software against the risk of continuing to operate known vulnerable software.

For Debian, an internally managed mirror of the `debian-security` repository can provide a separate release path for urgent security fixes. Regular distribution updates can continue following the normal observation and validation process, while relevant security updates are made available through an expedited internal channel.

Rocky Linux requires a somewhat different approach, where security updates can be identified through repository advisory metadata and promoted through an expedited process, including any required dependencies. The technical implementation differs, but the objective is the same: urgent security fixes must not be unnecessarily delayed by the regular release policy.

Security updates should still undergo integrity verification and appropriate technical validation. The organisation should retain a record of what was approved, which systems received the update and whether the deployment required an exception to the standard process.

Where possible, expedited testing can be automated against representative infrastructure profiles. The security release path must take precedence over the regular N-1 policy where the severity and exploitability of a vulnerability justify it. Otherwise, maintaining an older baseline could introduce more risk than it removes.

Where representative testing is not immediately possible, the organisation may have to choose between expedited patching, temporary mitigation or taking the affected service offline. The PHP2Shell incident is a particularly good illustration of why that distinction matters.

An N-1 policy must never become an excuse for maintaining known exploitable vulnerabilities in production. The policy should explicitly define the circumstances in which the normal observation period can be bypassed, who can approve that decision and how the remaining risks are managed.

### Protecting the internal repository

An internally managed repository becomes a critical infrastructure component in its own right. If production systems trust that repository as their approved software source, compromising it could provide an attacker with access to a substantial part of the organisation's infrastructure.

It requires appropriate access controls, protected signing keys, monitoring, audit logging, backup and recovery procedures. For larger environments, I would also consider separate administrative roles for upstream synchronisation and production promotion. The ability to retrieve an external package should not automatically include the authority to publish that package to production.

Upstream signatures and artifact integrity should be verified before packages are admitted into the staging environment. Where internal repository metadata is generated, the organisation must also protect its own signing process. Internal signing should preserve the relationship between the externally obtained artifact and the internally approved artifact, rather than obscure its original provenance.

Repository metadata expiry and upstream key rotation need to be considered when retaining snapshots over longer periods. Disabling signature verification or repository freshness checks to keep an old snapshot operational is not an acceptable solution. Where appropriate, validated snapshots can be published with freshly generated, internally signed repository metadata while retaining the original artifacts and records of their verification.

Production systems should not silently fall back to external repositories when the internal repository becomes unavailable. Such fallback behaviour would undermine the release process precisely when the organisation may be experiencing an incident affecting its own distribution infrastructure.

This also means that availability needs to be considered. Depending on the size and criticality of the organisation, repository services may require redundancy, geographically distributed mirrors or appropriately designed caching infrastructure. Backup and recovery should cover both the repository contents and the metadata needed to reconstruct the approved release states.

Tools such as [Aptly](https://www.aptly.info/) and [Pulp](https://pulpproject.org/) provide useful starting points for implementing repository snapshots and controlled software distribution. Aptly is particularly relevant to Debian-based environments, while Pulp supports several different types of software repositories through its plugin ecosystem.

The actual choice of tooling is less important to me than the ability to maintain reproducible repository states, preserve artifact integrity, control promotion and identify what was made available to production at a particular point in time.

## Centralised version pinning and Renovate

Henk's original suggestion was to pin software versions explicitly. My immediate response was based on years of managing Linux infrastructure. Maintaining individual APT pinning rules for thousands of packages across a substantial server estate is not something I particularly want to introduce. It adds administrative overhead and can make dependency resolution unnecessarily complicated.

A controlled repository snapshot achieves much of the same objective at a different layer. Rather than pinning every package individually on every server, the organisation controls the set of packages available to those servers. As Henk pointed out during our discussion, that is effectively pinning as well, just centrally.

There is a subtle distinction between making an exact software version available and explicitly recording the version installed on an individual system. An approved repository snapshot constrains the available packages, but servers may still have different installed versions because of their deployment history, package selections or update schedules. Package inventory and configuration management remain necessary to establish the actual state of each server.

Operating system repositories, however, do not address every dependency used by modern applications and infrastructure definitions. This is where [Renovate](https://github.com/renovatebot/renovate) becomes particularly interesting.

Renovate monitors declared dependencies and proposes updates through pull requests or merge requests. Instead of allowing deployment processes to retrieve new versions without an explicit configuration change, updates become part of the existing engineering workflow. The proposed change can be reviewed, tested and approved before it becomes part of the configuration used to build or deploy software.

This is relevant to Docker Compose environments, Terraform configurations, Ansible collections, Kubernetes manifests, Helm charts and declaratively managed infrastructure such as Talos. It is equally relevant to application dependencies managed through npm, Composer and Python tooling.

A typical workflow could look like this:

![Controlled dependency management workflow starting with existing dependency declarations. Renovate checks upstream repositories, detects a new version and creates an update pull request. The proposed change undergoes automated validation and technical approval before being merged, built and deployed.](renovate-dependency-workflow.png)

This provides a useful audit trail. The dependency change becomes visible in Git, together with the proposed version, associated release information, validation results and approval history. If the deployment process is also properly recorded, the organisation can establish when a dependency change entered production.

Renovate supports configurable release-age policies through settings such as `minimumReleaseAge`, allowing organisations to delay proposed updates where the relevant ecosystem provides sufficient publication metadata. Updates can also be grouped, scheduled or handled through different policies depending on the dependency and the type of change.

There are limitations. Release-age checks depend on the publication metadata available from the particular ecosystem, and not every upstream source provides reliable timestamps. Managing transitive dependencies may require lockfile maintenance or additional controls within the underlying package manager. Security updates can be handled through separate policies where supported, but those policies need to be designed and tested rather than assumed to work identically across every ecosystem.

I would be cautious about unrestricted automatic merging of dependency updates into critical production environments. Lower-risk updates may be suitable for automatic approval after successful validation, but that should be a deliberate decision. A passing test suite establishes that the tested functionality behaves as expected; it does not establish that a newly introduced dependency is free of malicious behaviour.

The HashiCorp incident provides a timely example, as Aikido Security specifically recommends pausing automated dependency upgrades through Renovate and Dependabot for the affected projects.

I would expect a dependency management platform to provide the operational controls needed to respond to such an advisory. Depending on the circumstances, monitoring upstream releases may remain useful while approval and deployment of affected versions are suspended. The organisation needs to be able to prevent automatic merging or deployment without necessarily losing visibility into subsequent upstream developments.

Renovate makes dependency changes visible and manageable, but it does not independently establish whether a dependency is trustworthy. It also does not replace repository management, artifact retention, vulnerability management or the need for representative technical testing.

For the environments I typically maintain, I see it as a useful addition to centrally controlled operating system repositories, particularly for the growing number of components managed through Git and container-based deployment definitions.

### Different layers require different controls

Traditional Linux infrastructure, containerised applications, declarative infrastructure and application source code all have different mechanisms for resolving and distributing dependencies. The appropriate controls vary accordingly.

| Component | Proposed approach |
|---|---|
| Debian packages | Private APT repositories and approved snapshots |
| Rocky Linux packages | Private RPM repositories and controlled promotion |
| Container images | Private registry and immutable image digests |
| Docker Compose | Explicit image versions, digests and Renovate |
| Terraform providers | Version constraints, dependency lockfiles and private mirrors |
| Terraform modules | Explicit version or commit references |
| Ansible collections | Versioned requirements and controlled artifact distribution |
| Python | Dependency constraints, lockfiles and internal package sources |
| PHP Composer | Version constraints and committed `composer.lock` |
| Node.js | Committed lockfiles and reproducible dependency installation |
| GitHub Actions | Full commit SHA references and controlled updates |
| Helm charts | Explicit versions and controlled artifact sources |
| Kubernetes and Talos | Declarative versions and reviewed configuration changes |

Where supported, Renovate can assist with maintaining these dependency declarations, while internally managed repositories and registries control the distribution of approved artifacts.

For Terraform, for example, a dependency lockfile establishes the selected provider version and its associated checksums. A private provider mirror adds control over the distribution and retention of those providers. Terraform's dependency lockfile currently addresses providers rather than remote modules, so module versions or commit references need to be managed separately.

The same principle applies to application dependencies. A committed lockfile is useful when the installation process respects that lockfile and does not independently resolve newer versions during deployment. Internal package sources can provide additional control over the availability and retention of the resolved dependencies.

For containerised workloads, retaining the actual approved image in an internal registry is important. A reference to an upstream artifact may allow us to identify what was deployed, but it does not necessarily guarantee that the artifact remains available when we need to reproduce or restore that environment.

Combining explicit version selection with internally retained artifacts improves both reproducibility and operational control.

### Stop using latest in production

One habit I would particularly like to see disappear is the use of unqualified `latest` references in production deployment definitions.

```yaml
services:
  application:
    image: vendor/application:latest
```

Recreating this environment may introduce different software without any corresponding configuration change. Depending on how image pulling is configured, two otherwise identical deployments may end up running different images while their deployment definitions remain identical.

An explicit version improves the situation by recording which release the deployment is intended to use.

```yaml
services:
  application:
    image: vendor/application:2.4.1
```

However, version tags can still be mutable. A publisher may replace the image associated with a version tag, and a compromised registry or publishing account may provide an attacker with the ability to do the same.

Referencing a verified image digest makes the intended artifact explicit.

```yaml
services:
  application:
    image: vendor/application:2.4.1@sha256:<approved-digest>
```

The digest identifies the image content rather than merely relying on the name assigned to it. An internally managed registry can additionally retain that image even if the upstream supplier removes or replaces it. The deployment process can then be restricted to the approved internal source.

Combined with Renovate, changes to these references become visible in Git and can be subjected to the same review process as other infrastructure changes. The organisation can retain a record of the previously approved image and the image introduced by the new deployment.

A digest does not establish who built the image or whether it contains malicious software. Where available, image signatures, attestations and build provenance can provide additional information about the origin of the artifact. These mechanisms should be considered alongside the digest rather than treated as alternatives to it.

For development environments, convenience may justify a more flexible policy. For production infrastructure, I prefer to know exactly what I am deploying.

## Controlled rollout and recovery

A controlled repository gives us control over software distribution, but it does not establish whether an update works with our applications and configurations. One problem I regularly encounter in traditional infrastructure environments is the absence of representative test and acceptance systems.

Software development teams are generally familiar with separating development, testing, acceptance and production. In the Netherlands, we commonly refer to this as OTAP: Ontwikkeling, Test, Acceptatie en Productie. Infrastructure changes are not always treated with the same level of discipline, despite the potentially significant consequences of an unsuccessful update.

A perfectly legitimate Linux update can introduce changes to system libraries, authentication behaviour, kernel interfaces, database compatibility or the configuration expected by monitoring and security agents. Changes to TLS libraries may affect communication with external services, while updates to authentication components may interfere with centrally managed access.

Waiting 24 hours before installing an update does not establish whether any of these problems will occur in our particular environment. The observation period may allow upstream users to identify general problems, but it cannot replace validation against the applications and configurations we actually operate.

### Representative infrastructure test environments

Significant infrastructure changes should ideally be validated against a representative environment before deployment. That does not necessarily require maintaining a complete duplicate of the production estate. An isolated test host or temporary virtual machine for each relevant server profile would already be a considerable improvement in many organisations.

Using automated provisioning and configuration management, those environments can be created with the same operating system baseline, hardening policies, software repositories and relevant application configuration as production. The same installation and configuration procedures used for production can be used to create temporary validation systems, reducing the administrative effort of maintaining separate environments.

For example, an organisation might maintain representative profiles for database servers, reverse proxies, web application servers, monitoring infrastructure, container hosts and authentication services. These profiles should reflect the actual technologies and relevant configuration settings used in production.

A database server should be tested as a database server, and a reverse proxy should be tested with representative proxying and TLS configuration. Checking whether a generic virtual machine still boots after installing an update is insufficient validation for critical infrastructure.

The validation process could include service availability checks, database connectivity, representative queries, authentication tests, TLS negotiation, application health endpoints and verification that monitoring and security agents continue to operate as expected.

The purpose is not to test every possible application function after every package update. It is to establish a reasonable level of confidence that the infrastructure continues to provide the services expected from it.

Test environments should also have restricted access to production networks, credentials and sensitive data. If a candidate package is malicious, testing it must not provide it with the same opportunities it would have in production. Representative configuration does not require unrestricted access to real production secrets or customer data.

Where possible, temporary infrastructure should use synthetic data, dedicated credentials and controlled network access. The test environment itself becomes part of the supply chain validation process and needs to be treated accordingly.

### Canary deployments and phased rollouts

Once a candidate snapshot has passed the relevant tests, I would deploy it progressively rather than immediately exposing the entire production estate to the change.

A possible deployment sequence could be:

1. Isolated infrastructure test systems.
2. A limited production canary group.
3. Non-critical production systems.
4. Redundant production infrastructure.
5. Remaining critical systems.

The actual order depends on the infrastructure architecture and the dependencies between systems. In some environments, the most appropriate canary systems may be redundant components of a critical service, provided that their role in the service and the impact of their failure are sufficiently understood.

Where infrastructure is redundant, that redundancy can be used to limit the operational impact of an unsuccessful update. However, redundancy should not be confused with unlimited tolerance for simultaneous changes. Updating every node in a redundant cluster at the same time may remove the very resilience the architecture was designed to provide.

A clustered database environment requires different handling from a fleet of independent web servers. Quorum, replication, state synchronisation and version compatibility need to be considered when defining the rollout process. A failed database node may require different recovery procedures from a failed stateless application container.

Application availability, error rates, authentication behaviour, resource utilisation and security telemetry should be monitored throughout deployment. Where practical, deployment automation should use health checks and explicit criteria to determine whether the next deployment phase can proceed.

Unexpected results should trigger a halt to further rollout. The organisation must be able to stop the process before an affected package reaches additional systems.

Not every malicious package will produce an obvious operational anomaly. A backdoor may remain dormant or behave normally under the conditions used for testing. Phased rollout nevertheless limits the initial exposure and provides additional opportunities to identify unexpected behaviour before the entire estate is affected.

### Recovery is part of the release process

Retaining the previous approved repository snapshot is useful, but it does not constitute a complete rollback strategy. Some updates introduce database migrations, changes to on-disk formats or configuration changes that cannot safely be reversed by reinstalling an older package.

A kernel update may require booting into a previous kernel. A database update may require restoring data or rebuilding a cluster node. An application update may modify its database schema in a way that is incompatible with the previous application version. Firmware updates may have entirely different recovery requirements.

Recovery procedures should therefore be established and tested before deploying changes to critical systems. For each relevant infrastructure profile, the organisation should understand whether recovery involves a package downgrade, restoration from backup, replacement of an application instance, rebuilding a virtual machine or another procedure.

The availability of previous software artifacts is an important part of that capability. An organisation cannot reliably restore a previous environment if the required packages, container images or application dependencies are no longer available from upstream.

There is an additional consideration during an actual supply chain attack. Reinstalling an earlier version does not necessarily remove the consequences of having executed compromised software. If the affected component had access to credentials, sensitive data or other systems, the incident may extend considerably beyond the original software package.

Depending on the privileges and access available to the affected component, incident response may also require isolation, forensic investigation, credential rotation and rebuilding affected infrastructure. The organisation may need to investigate persistence mechanisms or lateral movement before returning the affected systems to service.

A previously approved artifact can assist with restoring functionality, but it cannot independently establish that an already compromised system is trustworthy again.

### Know what runs where

During a supply chain incident, I want to be able to answer a fairly simple question: where are we running the affected software? The answer requires more than a list of servers.

An organisation may have a CMDB containing information about its servers, a vulnerability scanner reporting installed packages, a container registry holding images and a Git repository containing application code. All of these systems contain useful information, but they do not necessarily provide a complete picture independently.

Ideally, we should be able to establish the relationship between the upstream software source and the business service that ultimately depends on it.

![Software supply chain traceability from the upstream software source to the approved artifact, repository snapshot or application build, deployment record, production workload and ultimately the dependent business service.](software-supply-chain-traceability.png)

For Linux infrastructure, this means maintaining records of installed packages, their versions, repository provenance where available and the repository baseline from which updates were deployed. Repository promotion records alone establish which software was available to production; they do not establish which individual servers actually installed it.

For application builds, it means retaining dependency information, build metadata and the identity of the resulting software artifact. For containers, it means knowing which image digest is running and which dependencies were included in that image, rather than simply recording the image tag from the deployment configuration.

This distinction is particularly important when a newly discovered vulnerability affects a library that may be bundled inside applications. The operating system package inventory may not identify the affected component if it was introduced during an application build or incorporated into a container image.

This is where a Configuration Management Database (CMDB), Software Bill of Materials (SBOM), software provenance, vulnerability management and configuration management complement one another.

An SBOM helps identify the components included in an artifact. Build provenance provides information about how that artifact was produced. Deployment records and infrastructure inventories establish where it is being used, while the CMDB can provide the relationship between that workload and the business services depending on it.

If a supplier reports that a particular package version or artifact digest has been compromised, the organisation should be able to query this information and identify affected systems and services. The same information can support incident prioritisation by identifying internet-facing systems, workloads processing sensitive data and components with privileged access to other infrastructure.

For organisations developing their own software, frameworks such as [SLSA](https://slsa.dev/) and projects such as [in-toto](https://in-toto.io/) provide useful approaches to establishing and verifying provenance across the software delivery process. Standards such as CycloneDX and SPDX provide mechanisms for describing software components and their associated relationships.

An SBOM is not evidence that the components themselves are trustworthy, and provenance does not guarantee that the original source code is free of malicious changes. Both provide information that can be used to establish and verify the software's history.

The value of this information depends heavily on its accuracy and how frequently it is updated. A spreadsheet updated once a year is unlikely to provide the visibility required during an active supply chain incident. Wherever possible, the relevant information should be collected as part of the existing build, configuration management and deployment processes.

## Supply chain security and ISO 27001

These concerns extend well beyond infrastructure management. ISO/IEC 27001:2022 already provides a framework for addressing many of the relevant risks through its Annex A controls.

| Control | Subject |
|---|---|
| A.5.9 | Inventory of information and other associated assets |
| A.5.19 | Information security in supplier relationships |
| A.5.20 | Addressing information security within supplier agreements |
| A.5.21 | Managing information security in the ICT supply chain |
| A.5.22 | Monitoring, review and change management of supplier services |
| A.5.23 | Information security for use of cloud services |
| A.5.30 | ICT readiness for business continuity |
| A.8.8 | Management of technical vulnerabilities |
| A.8.9 | Configuration management |
| A.8.13 | Information backup |
| A.8.15 | Logging |
| A.8.16 | Monitoring activities |
| A.8.19 | Installation of software on operational systems |
| A.8.25 | Secure development life cycle |
| A.8.29 | Security testing in development and acceptance |
| A.8.31 | Separation of development, test and production environments |
| A.8.32 | Change management |

ISO 27001 does not prescribe that every organisation must operate private package mirrors, use Renovate or implement an N-1 release policy. These are possible technical measures to address identified risks, and their applicability depends on the organisation, its architecture and the outcome of its risk assessment.

What I would like to see is a stronger connection between the organisational controls defined in an ISMS and the technical measures implemented within the infrastructure. Too often, supplier management, vulnerability management, change management and infrastructure operations are treated as separate disciplines, even though a supply chain incident can involve all of them simultaneously.

The supplier assessment may establish contractual responsibilities and security expectations. Vulnerability management may identify an affected component. Configuration management may establish where the component is deployed, while change management governs how it can be replaced. Logging and monitoring provide information about possible compromise, and business continuity arrangements determine how the affected service can be restored.

Each of these activities contributes to managing the same underlying risk. The effectiveness of the individual controls therefore depends, at least in part, on how well they work together.

There are several practical ways in which the approaches described in this article can contribute to those controls and provide evidence of their implementation.

| ISMS control area | Practical implementation and evidence |
|---|---|
| Supplier risk management | Technical dependency and API integration registers |
| ICT supply chain security | Approved software sources, repository policies and artifact verification |
| Asset inventory | Installed package inventories, SBOMs and deployment records |
| Configuration management | Version-controlled baselines and dependency declarations |
| Vulnerability management | Security advisories, patch deadlines and expedited release procedures |
| Logging and monitoring | API, identity, network and repository audit logs |
| Change management | Snapshot promotion records, reviewed pull requests and deployment approvals |
| Environment separation | Representative test systems and restricted access to production |
| Business continuity | Tested recovery procedures and retained software artifacts |

This is also relevant from an audit perspective. Rather than relying exclusively on written procedures or manually maintained lists, the organisation can provide evidence generated through its actual operational processes.

Repository promotion records can establish when particular software versions were approved. Git history can establish when dependencies changed. Automated validation results can demonstrate that defined tests were performed. Deployment records can establish which systems received the update, while configuration management and vulnerability scanning can help verify their current state.

These records do not automatically establish compliance with ISO 27001. They do, however, provide useful evidence that the relevant technical measures are operating and that the organisation has some degree of control over its software supply chain.

### The relationship between patch deadlines and testing

Where a representative test environment is missing, that limitation should be recognised within the risk assessment. For critical services, I would expect the organisation to document how updates are validated, how failed deployments are recovered and who accepts the remaining risk when adequate testing is not possible.

This is particularly relevant when defining patching deadlines. An organisation may commit itself to installing critical security updates within 24 or 48 hours, but whether it can actually meet that commitment safely depends on its technical architecture, test capabilities, software suppliers and recovery procedures.

A patch management policy should not assume that an update will always be available immediately. The organisation may depend on an external supplier to provide a supported package, may require compatibility validation against other software or may need to coordinate changes across several interdependent systems.

These dependencies should be considered when establishing the policy, rather than discovered when the first critical vulnerability needs to be addressed.

Where the organisation cannot meet a defined patching deadline, the relevant exception process should establish why the deadline cannot be met, which systems remain exposed, what compensating measures are available and who is authorised to accept the remaining risk.

For example, temporarily restricting access to a vulnerable service may be an appropriate mitigation while a supported update is being prepared. In other circumstances, the risk of continued exposure may justify an expedited deployment with reduced testing. Neither decision should be left entirely to the individual system administrator without an established process for assessing and accepting the associated business risk.

### Supplier management and operational evidence

The same applies to supplier management. Reviewing a supplier annually is of limited operational value if nobody can establish which applications communicate with that supplier or which software components originate from it.

The organisation should be able to identify relevant technical dependencies and validate the documented relationships against available operational evidence. This includes the external repositories used by production systems, application dependencies retrieved during builds and integrations operating through externally hosted platforms.

Where the organisation cannot establish a complete overview, the limitations should be documented. An inability to monitor a particular SaaS integration or independently verify the provenance of a supplier's software does not necessarily mean that the supplier cannot be used. It does mean that the organisation should understand the limitation and decide whether the resulting risk is acceptable.

For me, this is where information security management and infrastructure engineering need to work much more closely together. The policies and risk assessments should reflect the technical capabilities of the organisation, while infrastructure decisions should provide evidence that the associated risks are being managed.

An ISMS should help organisations manage these relationships throughout their operational life cycle, providing information that is useful to the people responsible for maintaining and securing the infrastructure. It should not be necessary to wait for an audit or a security incident to discover whether the documented controls correspond to what actually happens in production.

## What I would like to see in 2027

For larger organisations, I believe supply chain security should become a more explicit part of infrastructure architecture, information security management and operational planning during 2027.

I would start by establishing a reliable inventory of technical supplier dependencies and external API integrations, including SaaS-to-SaaS communication. That inventory should be periodically validated against available operational telemetry, with particular attention to integrations that cannot be adequately monitored or suspended during an incident. Technical and business ownership should be established, together with the permissions, data flows and procedures required to interrupt those relationships when necessary.

Organisations maintaining substantial infrastructure estates should evaluate whether internally managed software repositories and container registries would provide sufficient additional control to justify the operational effort. Separating upstream synchronisation from production release approval, retaining immutable repository snapshots and introducing an N-1 style release policy for regular updates would be a reasonable starting point, provided that urgent security fixes have an expedited release path.

Application dependencies and declarative infrastructure should be managed through explicit dependency declarations, lockfiles and immutable artifact references. Tools such as Renovate can reduce the administrative effort associated with keeping those declarations up to date, while reviewed changes and internally retained artifacts provide greater control over what is eventually deployed.

Representative infrastructure test environments, phased production deployments and tested recovery procedures should accompany these measures. An organisation does not necessarily need an entire duplicate of its production infrastructure, but it should be able to establish whether significant changes have been validated against the relevant operating system and application profiles.

Organisations also need sufficient inventory and deployment information to establish where affected software is running, together with practical procedures for suspending distribution, revoking supplier access and isolating potentially compromised systems. These capabilities, including their limitations and the ownership of any remaining risks, should be reflected in the ISMS.

The resulting priorities can be summarised as follows:

| Area | Priority for 2027 |
|---|---|
| Supplier dependencies | Maintain technical dependency and integration registers |
| Operational visibility | Validate recorded integrations against available telemetry |
| Software distribution | Introduce controlled repositories and private registries where appropriate |
| Release management | Separate upstream synchronisation from production promotion |
| Regular patching | Use approved snapshots and an N-1 style release policy |
| Urgent patching | Maintain an expedited security release process |
| Dependency management | Introduce explicit version selection, lockfiles and Renovate |
| Infrastructure testing | Establish representative test and acceptance environments |
| Production deployment | Implement canary deployments and phased rollouts |
| Software inventory | Maintain package inventories, SBOMs and deployment records |
| Incident response | Establish procedures for suspending distribution and revoking access |
| Recovery | Retain approved artifacts and test recovery procedures |
| Information security management | Document ownership, limitations and residual risk acceptance |

Not every organisation needs to build and maintain all of this independently. Smaller organisations may reasonably rely on managed repository services, shared infrastructure or facilities provided by their existing software suppliers. They may also benefit from simpler measures, such as explicit dependency versions, controlled container deployments and more accurate records of external integrations.

Larger organisations with hundreds or thousands of systems, particularly those delivering critical services, have a stronger case for maintaining direct control over their software distribution processes. The operational benefits extend beyond security. Controlled repositories can improve reproducibility, reduce external bandwidth consumption, support recovery procedures and provide more consistent software baselines across infrastructure estates.

There is an operational cost associated with maintaining repositories, retaining artifacts, testing updates and administering release processes. That cost should be weighed against the consequences of a compromised dependency reaching an entire production estate, as well as the time and effort required to investigate and recover from such an incident.

A reasonable implementation can be introduced progressively. An organisation could initially establish an inventory of its existing software sources, introduce an internal repository for its most common Linux distribution and create representative test systems for its critical infrastructure profiles. Additional repositories, private container registries, dependency automation and provenance verification can be introduced as the organisation develops the operational capability to manage them properly.

The objective should be to improve actual control over the infrastructure, rather than introduce another collection of tools that nobody has the time or responsibility to maintain.

## Taking back control

The recent HashiCorp incident is another reminder of how much trust we place in software distribution infrastructure operated by external parties. We cannot eliminate that trust entirely, as even an internally managed repository ultimately depends on software developed elsewhere. We can, however, determine how much authority those external parties have over our production environments.

I remain a strong advocate of open-source software, automated infrastructure management and automated patching. I have spent a considerable part of my professional life working with those technologies, and I have no intention of returning to manually maintaining individual servers. The ability to automate repetitive infrastructure operations is one of the most significant improvements in the way we manage systems today.

I do, however, want to retain control over the software entering the infrastructure I am responsible for. I want to know which version was approved, where it came from, when it was deployed and which systems are running it. I want to be able to reproduce an environment without depending on the continued availability of a mutable upstream reference.

When a supplier reports a compromise, I want to be able to suspend distribution centrally and identify affected systems without first spending days discovering undocumented dependencies. If the incident involves an external integration rather than a software package, I want to know which systems and data are involved, which credentials need to be revoked and who has the authority to interrupt the connection.

This is why I see value in combining centrally managed repositories, controlled releases, explicit dependency management, representative testing and operational visibility. The discussion with Henk about version pinning reinforced that these approaches are complementary. Controlling the software available through operating system repositories addresses one part of the problem, while tools such as Renovate help establish similar control over application dependencies and declaratively managed infrastructure.

In 1999, we were dealing with compromised FTP archives, and in 2008, we were dealing with compromised package signing infrastructure. In 2026, HashiCorp is advising customers to pin Terraform provider versions using dependency lockfiles and suspend automated upgrades while it investigates the integrity of its CI infrastructure.

The technology has changed considerably over those twenty-seven years. We have moved from manually downloaded source archives to automated build pipelines, container registries, dependency resolution systems and externally hosted platforms. We can distribute software across thousands of systems with remarkably little effort, but that capability should be accompanied by an equivalent ability to control, verify and interrupt the distribution process.

For 2027, I would like to see more organisations recognise supply chain security as an operational infrastructure responsibility, rather than something addressed primarily through supplier questionnaires and contractual agreements. The technical capabilities required to manage these risks should be reflected in the ISMS, and the ISMS should reflect the actual technical capabilities and limitations of the organisation.

After twenty-seven years of warnings, I think we have accumulated more than enough evidence to justify taking greater control over the software entering our infrastructure.

---

*Build it. Secure it. Automate it. Own it.*

---

## References and further reading

### HashiCorp

- [HashiCorp: HCSEC-2026-64, Security Update Regarding HashiCorp CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)
- [Aikido Security: Stolen HashiCorp release keys put Terraform and Vault users at risk](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)
- [BleepingComputer: HashiCorp GitHub breach exposes keys used to publish software](https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/)
- [IT Pro: Researchers issue alert after HashiCorp breach exposes credentials](https://www.itpro.com/cyber-resilience/data-breaches/hold-off-on-new-releases-of-affected-projects-researchers-issue-alert-after-hashicorp-breach-exposes-credentials)

### Historical incidents

- [CERT Advisory CA-99-01: TCP Wrappers Trojan Horse](https://seclists.org/bugtraq/1999/Jan/282)
- [Apache Software Foundation: Apache.Org compromise report, May 2001](https://www.apache.org/info/20010519-hack.html)
- [Red Hat: OpenSSH security incident and blacklist, August 2008](https://security.access.redhat.com/data/openssh-blacklist.html)
- [CNCF: Software Supply Chain Compromises](https://tag-security.cncf.io/community/catalog/compromises/)
- [Linux Mint: Beware of hacked ISOs](https://blog.linuxmint.com/?p=2994)
- [npm: Details about the event-stream incident](https://blog.npmjs.org/post/180565383195/details-about-the-event-stream-incident)
- [PHP Internals: Update on git.php.net incident](https://news-web.php.net/php.internals/113981)
- [Mandiant: 3CX Software Supply Chain Compromise](https://cloud.google.com/blog/topics/threat-intelligence/3cx-software-supply-chain-compromise)
- [Google Threat Intelligence: Data Theft from Salesforce Instances via Salesloft Drift](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift)

### Systemic dependency risks

- [Debian Security Advisory DSA-122-1: zlib, 11 March 2002](https://seclists.org/bugtraq/2002/Mar/174)
- [CERT VU#368819: Double Free Bug in zlib Compression Library](https://www.kb.cert.org/vuls/id/368819/)
- [Dutch Ministry of Justice and Security: PHP vulnerabilities, 22 October 2026](https://www.eerstekamer.nl/overig/20261022/beslisnota_bij_kamerbrief_over_4/document)
- [NSO: PHP2Shell, critical PHP vulnerabilities](https://www.nso.eu/kennisbank/php2shell-kritieke-lekken-in-php/)
- [Hostinger: PHP2Shell, what it is and why you don't need to panic](https://www.hostinger.com/blog/what-is-php2shell/)
- [Kinsta: Inside Kinsta's emergency PHP2Shell patch rollout](https://kinsta.com/blog/php2shell-patch-rollout/)

### Software repositories and dependency management

- [Renovate: GitHub repository](https://github.com/renovatebot/renovate)
- [Renovate: Documentation](https://docs.renovatebot.com/)
- [Renovate: Minimum Release Age](https://docs.renovatebot.com/key-concepts/minimum-release-age/)
- [Debian Security Information](https://www.debian.org/security/)
- [Debian Snapshot Archive](https://snapshot.debian.org/)
- [Aptly: Debian Repository Management](https://www.aptly.info/)
- [Pulp: Software Repository Management](https://pulpproject.org/)
- [Terraform: Dependency Lock File](https://developer.hashicorp.com/terraform/language/files/dependency-lock)
- [Terraform: Provider Network Mirror Protocol](https://developer.hashicorp.com/terraform/internals/provider-network-mirror-protocol)

### Software provenance and information security

- [SLSA: Supply-chain Levels for Software Artifacts](https://slsa.dev/)
- [in-toto: Securing the Software Supply Chain](https://in-toto.io/)
- [CycloneDX: Software Bill of Materials Standard](https://cyclonedx.org/)
- [SPDX: Software Package Data Exchange](https://spdx.dev/)
- [ISO/IEC 27001:2022: Information Security Management Systems](https://www.iso.org/standard/27001)