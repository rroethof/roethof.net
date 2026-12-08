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

The recent compromise of HashiCorp's CI infrastructure reignited a discussion I have been having for years about upstream software distribution, automated patch management and the amount of control we delegate to external suppliers.

It also led to an interesting discussion with Henk from EHGN about version pinning.

His approach is to pin dependencies and use automation to manage subsequent updates. My preference, particularly for traditional Linux infrastructure, is to maintain private repositories and control software releases centrally.

During that discussion, he introduced me to Renovate, a tool I had not previously come across. It provides an interesting solution for application dependencies and infrastructure managed through declarative configuration.

Considering that most of the infrastructure I work with still consists of traditional physical servers and virtual machines, I tend to approach these problems from an operating system and infrastructure management perspective.

There is considerable value in combining both approaches.

Before getting into that, however, I want to go back a few decades. Judging by some of the discussions surrounding HashiCorp, you would almost think software supply chain attacks were something we invented alongside DevOps.

They aren't.

## What happened at HashiCorp?

On 5 December 2026, HashiCorp identified suspicious activity involving its continuous integration infrastructure.

[Research published by Aikido Security](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk) on 7 December describes the abuse of two HashiCorp bot accounts across twelve GitHub repositories. The researchers found evidence of credential exfiltration from at least six repositories, including Vault, Packer, the developer portal and several major Terraform providers.

According to the researchers, the potentially compromised secrets included release-signing credentials, Artifactory access, cloud identity tokens and credentials associated with the Terraform Registry.

HashiCorp subsequently published security bulletin [HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844), confirming an investigation into unauthorised activity affecting its software build, signing and distribution infrastructure.

HashiCorp's security bulletin of 7 December 2026 states that it has not identified evidence of compromise affecting published community or enterprise releases. At the time of the bulletin, the investigation remained ongoing, with restrictions on new releases while potentially affected credentials were being addressed.

HashiCorp recommends using Terraform dependency lockfiles to prevent unintended changes to provider versions and temporarily suspending automated upgrades of Terraform, its providers and other HashiCorp software.

The supplier itself is recommending that customers interrupt automated software upgrades while the integrity of its release infrastructure is being investigated.

This is precisely why I prefer to separate upstream synchronisation from production release approval. When a supplier issues such an advisory, I want to be able to suspend distribution centrally without having to modify hundreds of individual systems.

Digital signatures remain essential for establishing authenticity and integrity. However, when the infrastructure responsible for signing software is compromised, a valid signature may no longer provide the assurance we expect from it.

This is hardly a new problem.

## Some of us remember FTP mirrors

When I started working with Unix and Linux, installing software often involved downloading a tarball from an FTP server, verifying its checksum, compiling it and installing it.

FreeBSD, Apache, qmail, djbdns, Sendmail and countless other open-source components formed the infrastructure many of us maintained.

In January 1999, CERT published an advisory concerning compromised TCP Wrappers source archives. Modified versions of the software had appeared on several FTP distribution servers, including infrastructure at Eindhoven University of Technology.

TCP Wrappers was software specifically intended to improve the security of Unix systems.

In 2001, the Apache Software Foundation experienced a compromise of its infrastructure after credentials were captured through a modified SSH client at SourceForge.

The affected server hosted source code repositories and served as a distribution point for Apache software. Following the incident, the foundation audited its source code and software distributions, reporting no evidence that either had been compromised.

Even then, the integrity of software distribution infrastructure was already a significant concern.

Then came 2002.

OpenSSH, Sendmail, tcpdump and libpcap all experienced incidents involving compromised source code distribution.

These were fundamental components of the infrastructure we were responsible for maintaining and securing.

In 2008, Red Hat reported an intrusion in which the attacker managed to get a small number of tampered OpenSSH packages signed. Red Hat stated that it was highly confident its official software distribution network, Red Hat Network (RHN), had not been compromised.

The incident demonstrated the potential consequences of compromised package signing infrastructure: malicious software could carry a legitimate digital signature.

Nearly eighteen years later, we are discussing remarkably similar concerns surrounding HashiCorp.

The technology has changed considerably. The underlying trust relationships have not.

## Twenty-seven years of warnings

The following list is far from exhaustive.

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

Not every incident resulted in malicious software reaching end users. Some involved compromised development or distribution infrastructure where further distribution was prevented.

Several cases are particularly relevant to the way we manage infrastructure today.

### SolarWinds

In 2020, malicious code was introduced into the SolarWinds Orion build process and distributed through official, digitally signed software updates.

Customers installed those updates through the distribution channels they were expected to trust.

The incident demonstrated the limitations of relying on digital signatures without considering the integrity of the build and release process.

### 3CX

The 2023 compromise of 3CX demonstrated how one supply chain attack can facilitate another.

According to the investigation by Mandiant, the initial compromise involved a previously compromised version of X_TRADER software. This eventually led to the compromise of the software distribution process at 3CX itself.

A downstream consumer of compromised software had become an upstream supplier of compromised software.

### XZ Utils

The XZ Utils incident in 2024 was particularly relevant to those of us operating Linux infrastructure.

Malicious code was introduced into versions 5.6.0 and 5.6.1 after a prolonged period in which trust had been established within the project.

The manipulation of release artifacts was particularly interesting. Reviewing the source repository alone would not necessarily have revealed everything introduced through the distributed release archives.

The compromise was discovered after a developer investigated unusual performance behaviour.

Fortunately, many stable Linux distributions had not yet incorporated the affected versions. Their existing release policies limited the exposure of their users.

### PHP

In March 2021, two malicious commits appeared in the official PHP Git repository.

The modifications targeted `ext/zlib/zlib.c`, the PHP integration for zlib, and attempted to introduce a backdoor into PHP.

Both commits were discovered before they reached an official release.

The subsequent investigation identified password-based authentication as the mechanism used to submit the malicious commits, with a potential compromise of the project's user database.

Following the incident, the PHP project reset user passwords and moved its primary source code repositories to GitHub.

Considering how much of the internet depends on PHP, the potential consequences were substantial. The incident also illustrates why identity management and authentication controls are an integral part of software supply chain security.

## Systemic dependency risks

Supply chain security should not be limited to deliberately compromised software.

A serious vulnerability in a widely used component can cause similar operational problems.

Some of us still remember the zlib vulnerability from March 2002. A memory management issue affected numerous applications, including software that incorporated its own copy of the library.

Updating the operating system package did not necessarily resolve the vulnerability everywhere. Statically linked applications and software containing bundled copies required separate attention.

The same problem has appeared repeatedly since then, including Heartbleed in OpenSSL in 2014 and Log4Shell in 2021.

These were vulnerabilities rather than established examples of deliberately compromised software distribution. Nevertheless, they exposed many of the same weaknesses in software inventory, dependency management and incident response.

Organisations needed to establish which applications contained the affected components, where they were running and how they could be updated.

For many, that turned into a considerable amount of manual investigation.

### PHP2Shell and the Dutch hosting industry

On 21 October 2026, the consequences of widespread technical dependency became particularly visible in the Netherlands.

Two critical PHP vulnerabilities, collectively referred to as PHP2Shell, prompted hosting providers and government organisations to take websites offline as a precaution.

Commercial websites, webshops and public services became temporarily unavailable. Even the Dutch National Cyber Security Centre took its own website offline.

The vulnerabilities themselves were not evidence of a deliberate supply chain attack. Subsequent assessments indicated that widespread exploitation was less likely than initially feared. Nevertheless, the precautionary shutdowns had already demonstrated the operational consequences of relying on a widely shared software component.

A website operator may depend on a hosting provider, which in turn depends on a control panel vendor, operating system maintainers and the PHP project.

When something goes wrong, the ability to resolve the problem depends on the entire chain.

This is why I believe supply chain risks deserve considerably more attention in 2027, both within technical infrastructure management and within broader information security programmes.

## Supplier management needs technical depth

Within information security management, supply chain risks are often addressed through supplier assessments, contractual agreements, certifications and periodic reviews.

I have seen plenty of supplier registers containing company names, contact details and contractual responsibilities.

What I see considerably less often is an accurate overview of the technical relationships between those suppliers and the organisation's infrastructure.

When a supplier reports a security incident, I want to know which applications depend on that supplier, which systems exchange data with it, which credentials are involved and who has the authority and technical ability to interrupt those connections.

Consider a typical API integration.

A development team connects an internal application to an external SaaS platform. A service account is created, an API token is generated and the integration is configured.

The project is completed and everyone moves on.

Several years later, the supplier reports a security incident.

Who still owns that integration? Which permissions were granted? What data can the supplier access? Can those credentials be revoked without affecting unrelated services?

These questions should not require an investigation involving half the organisation before incident response can even begin.

### API integrations

The Salesloft Drift incident in 2025 illustrated the risks associated with trusted SaaS integrations.

Compromised OAuth credentials associated with the integration were used to access Salesforce environments belonging to downstream customers.

No malicious operating system update was required. An existing integration already provided access.

I would therefore like to see technical integration registers become a more common part of Information Security Management Systems (ISMS).

For each relevant integration, the organisation should maintain information about:

- The applications and suppliers involved.
- Technical and business ownership.
- The purpose and direction of the integration.
- The data being exchanged.
- Authentication mechanisms and credential references.
- Granted permissions and OAuth scopes.
- Available logging and monitoring.
- Procedures for revoking credentials or suspending the integration.
- Dependencies on the continued availability of the supplier.

The credentials themselves should obviously remain within an appropriate secrets management system.

Outgoing integrations should receive the same attention as incoming connections. SaaS-to-SaaS integrations are particularly interesting because they may operate entirely outside the organisation's own network.

I would periodically validate the integration register against available API logs, identity logs, cloud audit logs, DNS queries and network telemetry.

Where visibility is limited, document that limitation and assess the associated risk.

An organisation cannot rely exclusively on its firewalls and network monitoring to establish what happens between two externally hosted services.

## Automated patch management and upstream trust

I am a strong advocate of infrastructure automation, including automated patch management.

Maintaining hundreds of Linux servers manually is inefficient, error-prone and difficult to scale. Configuration management and unattended updates are essential tools for maintaining a consistent security baseline.

What concerns me is how frequently automated patching is implemented without equivalent control over the software source.

Consider an organisation operating several hundred Debian or Rocky Linux servers. Each server communicates directly with public package repositories and installs whatever updates are available during its scheduled maintenance window.

When everything upstream works as intended, this is a perfectly functional patch management system.

When upstream is compromised, that same infrastructure becomes an efficient distribution mechanism for compromised software.

By the time the organisation becomes aware of an incident, the affected package may already have reached most of its production systems.

Operating system repositories are only part of the problem. Container images, Terraform providers, Ansible collections, Python packages, Composer dependencies, npm packages and GitHub Actions may all be retrieved through separate mechanisms.

The number of external software sources used by an organisation can become surprisingly large.

We cannot reasonably assess every maintainer or manually review every line of third-party code. We can exercise more control over when and how their software enters our infrastructure.

## Private mirrors and controlled releases

For larger organisations, particularly those maintaining substantial Linux estates, I would seriously consider operating internally managed software repositories.

I am not referring to a caching proxy or a mirror that automatically republishes everything it receives from upstream.

I am referring to repository infrastructure that separates upstream synchronisation from production release approval.

Production systems should consume a repository state that has been explicitly approved for deployment.

Upstream synchronisation can run automatically. Promotion into production repositories should be governed by a separate release process.

A simplified architecture could look like this:

![Controlled software distribution pipeline from external repositories through upstream verification, staging mirrors and immutable snapshots. Regular updates undergo an observation period and technical testing, while security updates follow an expedited review and focused testing process. Both paths require release approval before publication to the production repository, followed by canary deployment and phased rollout.](repository-release-pipeline.png)

When a supplier reports compromised releases or signing infrastructure, the organisation can immediately suspend promotion.

Production systems continue consuming the previously approved repository state.

There is no need to reconfigure hundreds of individual servers.

This is precisely the sort of capability that would be useful in responding to the recent HashiCorp advisory.

### An N-1 release policy

My preference for regular infrastructure updates is to maintain an N-1 style release policy where appropriate.

By N-1, I mean operating on a previously approved repository baseline rather than automatically consuming the newest upstream release.

I would not independently select the second-newest version of every package. Linux distributions contain thousands of interconnected packages, and doing so could introduce combinations that have never been tested together.

The release unit should be a consistent repository snapshot or approved package set.

An organisation could maintain the following repository channels:

| Channel | Purpose |
|---|---|
| Upstream | Newly synchronised external packages |
| Staging | Candidate repository snapshots |
| Testing | Packages undergoing technical validation |
| Production | Current approved production baseline |
| Previous | Previous approved production baseline |
| Security | Expedited security updates |

For regular updates, an initial observation period of 24 hours could provide an opportunity to identify upstream problems before they reach production.

Depending on the software, its release frequency and the criticality of the environment, a longer period may be appropriate.

Production systems remain on the approved baseline until a new snapshot has completed the relevant checks and is promoted.

The previous baseline remains available for reproducibility and recovery.

### What if an attacker publishes two versions?

During my discussion with Henk, he raised a valid objection.

What happens if a malicious actor publishes two compromised versions?

If our automation simply selects the second-most-recent release, it will still retrieve compromised software.

That is exactly why I would not implement N-1 as an algorithm that blindly follows upstream.

The production repository should reference a known, explicitly approved snapshot. Publishing additional upstream versions must not change that snapshot.

The organisation must be able to suspend promotion, exclude affected packages and retain previously approved artifacts.

Of course, malicious software can remain undetected for considerably longer than 24 hours. An approved snapshot may already contain compromised software.

The purpose of this approach is to control change and reduce immediate exposure. It does not establish that the software is safe.

The same applies to version pinning. An explicitly pinned malicious dependency remains malicious.

### Security updates require a separate release path

Delaying all updates by a fixed period is difficult to justify when an actively exploited vulnerability affects internet-facing infrastructure.

For Debian, an internally managed mirror of the `debian-security` repository can provide a separate release path for urgent security fixes.

Rocky Linux requires a somewhat different approach. Security updates can be identified through repository advisory metadata and promoted through an expedited process, including any required dependencies.

These updates should still undergo integrity verification and appropriate technical validation.

Where representative testing is not immediately possible, the organisation may have to choose between expedited patching, temporary mitigation or taking the affected service offline.

An N-1 policy must never become an excuse for maintaining known exploitable vulnerabilities in production.

The PHP2Shell incident is a particularly good illustration of why that distinction matters.

### Protecting the internal repository

An internally managed repository becomes a critical infrastructure component in its own right.

It requires appropriate access controls, protected signing keys, monitoring, audit logging, backup and recovery procedures.

For larger environments, I would also consider separate administrative roles for upstream synchronisation and production promotion.

Production systems should not silently fall back to external repositories when the internal repository becomes unavailable.

Upstream signatures and artifact integrity should be verified before packages are admitted into the staging environment. Where internal repository metadata is generated, the organisation must also protect its own signing process.

Repository metadata expiry and upstream key rotation need to be considered when retaining snapshots over longer periods. Disabling signature verification or repository freshness checks to keep an old snapshot operational is not an acceptable solution.

Tools such as [Aptly](https://www.aptly.info/) and [Pulp](https://pulpproject.org/) provide useful starting points for implementing repository snapshots and controlled software distribution.

The objective is to gain control over the distribution process without creating another poorly protected point of trust.

## Centralised version pinning and Renovate

Henk's original suggestion was to pin software versions explicitly.

My immediate response was based on years of managing Linux infrastructure. Maintaining individual APT pinning rules for thousands of packages across a substantial server estate is not something I particularly want to introduce.

A controlled repository snapshot achieves much of the same objective at a different layer.

Rather than pinning every package individually on every server, the organisation controls the set of packages available to those servers.

As Henk pointed out during our discussion, that is effectively pinning as well.

Centrally.

Operating system repositories, however, do not address every dependency used by modern applications and infrastructure definitions.

This is where [Renovate](https://github.com/renovatebot/renovate) becomes particularly interesting.

Renovate monitors declared dependencies and proposes updates through pull requests or merge requests. Instead of allowing deployment processes to retrieve new versions without an explicit configuration change, updates become part of the existing engineering workflow.

This is relevant to Docker Compose environments, Terraform configurations, Ansible collections, Kubernetes manifests, Helm charts and declaratively managed infrastructure such as Talos.

It is equally relevant to application dependencies managed through npm, Composer and Python tooling.

A typical workflow could look like this:

![Controlled dependency management workflow starting with existing dependency declarations. Renovate checks upstream repositories, detects a new version and creates an update pull request. The proposed change undergoes automated validation and technical approval before being merged, built and deployed.](renovate-dependency-workflow.png)

Renovate also supports configurable release-age policies through settings such as `minimumReleaseAge`, allowing organisations to delay proposed updates where the relevant ecosystem provides sufficient publication metadata.

Security updates can be handled through separate policies where supported.

I would be cautious about unrestricted automatic merging of dependency updates into critical production environments. Lower-risk updates may be suitable for automatic approval after successful validation, but that should be a deliberate decision.

The HashiCorp incident provides a timely example. Aikido Security specifically recommends pausing automated dependency upgrades through Renovate and Dependabot for the affected projects.

I would expect a dependency management platform to provide the operational controls needed to respond to such an advisory. Depending on the circumstances, monitoring upstream releases may remain useful, while approval and deployment of affected versions are suspended.

Renovate makes dependency changes visible and manageable. It does not independently establish whether a dependency is trustworthy.

### Different layers require different controls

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

Where supported, Renovate can assist with maintaining these dependency declarations.

Internally managed repositories and registries can then control the distribution of approved artifacts.

For Terraform, for example, a dependency lockfile establishes the selected provider version and its associated checksums. A private provider mirror adds control over the distribution and retention of those providers.

Both measures are useful.

### Stop using latest in production

One habit I would particularly like to see disappear is the use of unqualified `latest` references in production deployment definitions.

For example:

```yaml
services:
  application:
    image: vendor/application:latest
```

Recreating this environment may introduce different software without any corresponding configuration change.

An explicit version improves the situation:

```yaml
services:
  application:
    image: vendor/application:2.4.1
```

However, version tags can still be mutable.

Referencing a verified image digest makes the intended artifact explicit:

```yaml
services:
  application:
    image: vendor/application:2.4.1@sha256:<approved-digest>
```

The digest identifies the image content rather than merely relying on the name assigned to it.

An internally managed registry can additionally retain that image even if the upstream supplier removes or replaces it.

Combined with Renovate, changes to these references become visible in Git and can be subjected to the same review process as other infrastructure changes.

For development environments, convenience may justify a more flexible policy. For production infrastructure, I prefer to know exactly what I am deploying.

## Controlled rollout and recovery

A controlled repository gives us control over software distribution. It does not establish whether an update works with our applications and configurations.

One problem I regularly encounter in traditional infrastructure environments is the absence of representative test and acceptance systems.

Software development teams are generally familiar with separating development, testing, acceptance and production. In the Netherlands, we commonly refer to this as OTAP: Ontwikkeling, Test, Acceptatie en Productie.

Infrastructure changes are not always treated with the same level of discipline.

A perfectly legitimate Linux update can introduce changes to system libraries, authentication behaviour, database compatibility or the configuration expected by monitoring and security agents.

Waiting 24 hours before installing it does not resolve that problem.

Ideally, significant infrastructure changes should be validated against a representative environment before deployment.

That does not necessarily require maintaining a complete duplicate of the production estate.

An isolated test host or temporary virtual machine for each relevant server profile would already be a considerable improvement in many organisations.

Using automated provisioning and configuration management, those environments can be created with the same operating system baseline, hardening policies, software repositories and relevant application configuration as production.

A database server should be tested as a database server. A reverse proxy should be tested with representative proxying and TLS configuration.

Checking whether a generic virtual machine still boots after installing an update is insufficient validation for critical infrastructure.

Test environments should also have restricted access to production networks, credentials and sensitive data. If a candidate package is malicious, testing it must not provide it with the same opportunities it would have in production.

### Phased deployment

Once a candidate snapshot has passed the relevant tests, I would deploy it progressively.

Start with isolated test systems, followed by a limited production canary group and subsequently larger groups of production systems.

Where infrastructure is redundant, use that redundancy to limit the operational impact of an unsuccessful update.

A clustered database environment requires different handling from a fleet of independent web servers. Quorum, replication and version compatibility need to be considered when defining the rollout process.

Application availability, error rates, authentication behaviour, resource utilisation and security telemetry should be monitored throughout deployment.

Unexpected results should be able to halt further rollout.

### Recovery

Retaining the previous approved repository snapshot is useful, but it does not constitute a complete rollback strategy.

Some updates introduce database migrations, changes to on-disk formats or configuration changes that cannot safely be reversed by reinstalling an older package.

Recovery procedures should be established and tested before deploying changes to critical systems.

During an actual supply chain attack, reinstalling an earlier version does not necessarily remove the consequences of having executed compromised software.

Incident response may also require isolation, forensic investigation, credential rotation and rebuilding affected infrastructure.

### Know what runs where

During a supply chain incident, I want to be able to answer a fairly simple question: where are we running the affected software?

The answer requires more than a list of servers.

Ideally, we should be able to establish the relationship between the upstream software source and the business service that ultimately depends on it.

![Software supply chain traceability from the upstream software source to the approved artifact, repository snapshot or application build, deployment record, production workload and ultimately the dependent business service.](software-supply-chain-traceability.png)

For Linux infrastructure, this means maintaining records of installed packages, their versions and the repository baseline from which updates were deployed.

For application builds, it means retaining dependency information, build metadata and the identity of the resulting software artifact.

For containers, it means knowing which image digest is running and which dependencies were included in that image.

This is where a Configuration Management Database (CMDB), Software Bill of Materials (SBOM), software provenance, vulnerability management and configuration management complement one another.

An SBOM helps identify the components included in an artifact. Build provenance provides information about how that artifact was produced. Deployment records and infrastructure inventories establish where it is being used.

For organisations developing their own software, frameworks such as [SLSA](https://slsa.dev/) and projects such as [in-toto](https://in-toto.io/) provide useful approaches to establishing and verifying provenance across the software delivery process.

An SBOM is not evidence that the components themselves are trustworthy, and provenance does not guarantee that the original source code is free of malicious changes. Both provide information that can be used to establish and verify the software's history.

The information needs to be sufficiently current to be useful during an incident.

A spreadsheet updated once a year is unlikely to provide that visibility.

## Supply chain security and ISO 27001

These concerns extend well beyond infrastructure management.

ISO/IEC 27001:2022 already provides a framework for addressing many of the relevant risks through its Annex A controls.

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

ISO 27001 does not prescribe that every organisation must operate private package mirrors, use Renovate or implement an N-1 release policy.

These are possible technical measures to address identified risks. Their applicability depends on the organisation, its architecture and the outcome of its risk assessment.

What I would like to see is a stronger connection between the organisational controls defined in an ISMS and the technical measures implemented within the infrastructure.

For example:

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

Where a representative test environment is missing, that limitation should be recognised within the risk assessment.

For critical services, I would expect the organisation to document how updates are validated, how failed deployments are recovered and who accepts the remaining risk when adequate testing is not possible.

This is particularly relevant when defining patching deadlines.

An organisation may commit itself to installing critical security updates within 24 or 48 hours. Whether it can actually meet that commitment safely depends on its technical architecture, test capabilities, software suppliers and recovery procedures.

Those dependencies should be considered when establishing the policy.

The same applies to supplier management. Reviewing a supplier annually is of limited operational value if nobody can establish which applications communicate with that supplier or which software components originate from it.

An ISMS should help organisations manage these relationships throughout their operational life cycle.

For me, this is where information security management and infrastructure engineering need to work much more closely together.

## What I would like to see in 2027

For larger organisations, I believe the following would provide a reasonable starting point:

1. Maintain an inventory of technical supplier dependencies and external API integrations, including SaaS-to-SaaS communication.
2. Periodically validate that inventory against available operational telemetry and document visibility limitations.
3. Introduce internally managed software repositories and container registries where the size and criticality of the infrastructure justify them.
4. Separate upstream synchronisation from production release approval, retaining immutable repository snapshots.
5. Introduce an N-1 style release policy for regular updates where appropriate, with an expedited process for urgent security fixes.
6. Use explicit dependency declarations, lockfiles and immutable artifact references, supported by tools such as Renovate.
7. Establish representative infrastructure test environments and phased production deployments.
8. Maintain sufficient inventory and deployment information to establish where affected software is running.
9. Test procedures for suspending software distribution, revoking supplier access, isolating systems and recovering infrastructure.
10. Integrate these technical measures into the ISMS, including ownership, exceptions and residual risk acceptance.

Not every organisation needs to build and maintain all of this independently.

Smaller organisations may reasonably rely on managed repository services, shared infrastructure or facilities provided by their existing software suppliers.

Larger organisations with hundreds or thousands of systems, particularly those delivering critical services, have a stronger case for maintaining direct control over their software distribution processes.

There is an operational cost associated with maintaining repositories, retaining artifacts, testing updates and administering release processes.

That cost should be weighed against the consequences of a compromised dependency reaching an entire production estate.

## Taking back control

The recent HashiCorp incident is another reminder of how much trust we place in software distribution infrastructure operated by external parties.

We cannot eliminate that trust entirely. Even an internally managed repository ultimately depends on software developed elsewhere.

I remain a strong advocate of open-source software, automated infrastructure management and automated patching. I have spent a considerable part of my professional life working with those technologies, and I have no intention of returning to manually maintaining individual servers.

I do, however, want to retain control over the software entering the infrastructure I am responsible for.

I want to know which version was approved, where it came from, when it was deployed and which systems are running it.

When a supplier reports a compromise, I want to be able to suspend distribution centrally and identify affected systems without first spending days discovering undocumented dependencies.

In 1999, we were dealing with compromised FTP archives.

In 2008, we were dealing with compromised package signing infrastructure.

In 2026, HashiCorp is advising customers to pin Terraform provider versions using dependency lockfiles and suspend automated upgrades while it investigates the integrity of its CI infrastructure.

Twenty-seven years later, the fundamental problem remains remarkably familiar.

Perhaps 2027 is a good time to put more of those lessons into practice.

---

*Build it. Secure it. Automate it. Own it.*

---

## References and further reading

### HashiCorp

- [HashiCorp – HCSEC-2026-64: Security Update Regarding HashiCorp CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)
- [Aikido Security – Stolen HashiCorp release keys put Terraform and Vault users at risk](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)
- [BleepingComputer – HashiCorp GitHub breach exposes keys used to publish software](https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/)
- [IT Pro – Researchers issue alert after HashiCorp breach exposes credentials](https://www.itpro.com/cyber-resilience/data-breaches/hold-off-on-new-releases-of-affected-projects-researchers-issue-alert-after-hashicorp-breach-exposes-credentials)

### Historical incidents

- [CERT Advisory CA-99-01 – TCP Wrappers Trojan Horse](https://seclists.org/bugtraq/1999/Jan/282)
- [Apache Software Foundation – Apache.Org compromise report, May 2001](https://www.apache.org/info/20010519-hack.html)
- [Red Hat – OpenSSH security incident and blacklist, August 2008](https://security.access.redhat.com/data/openssh-blacklist.html)
- [CNCF – Software Supply Chain Compromises](https://tag-security.cncf.io/community/catalog/compromises/)
- [Linux Mint – Beware of hacked ISOs](https://blog.linuxmint.com/?p=2994)
- [npm – Details about the event-stream incident](https://blog.npmjs.org/post/180565383195/details-about-the-event-stream-incident)
- [PHP Internals – Update on git.php.net incident](https://news-web.php.net/php.internals/113981)
- [Mandiant – 3CX Software Supply Chain Compromise](https://cloud.google.com/blog/topics/threat-intelligence/3cx-software-supply-chain-compromise)
- [Google Threat Intelligence – Data Theft from Salesforce Instances via Salesloft Drift](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift)

### Systemic dependency risks

- [Debian Security Advisory DSA-122-1 – zlib, 11 March 2002](https://lists.debian.org/debian-security-announce/2002/msg00032.html)
- [CERT VU#368819 – Double Free Bug in zlib Compression Library](https://www.kb.cert.org/vuls/id/368819/)
- [Dutch Ministry of Justice and Security – PHP vulnerabilities, 22 October 2026](https://www.eerstekamer.nl/overig/20261022/beslisnota_bij_kamerbrief_over_4/document)
- [NSO – PHP2Shell: critical PHP vulnerabilities](https://www.nso.eu/kennisbank/php2shell-kritieke-lekken-in-php/)

### Software repositories and dependency management

- [Renovate – GitHub repository](https://github.com/renovatebot/renovate)
- [Renovate – Documentation](https://docs.renovatebot.com/)
- [Renovate – Minimum Release Age](https://docs.renovatebot.com/key-concepts/minimum-release-age/)
- [Debian Security Information](https://www.debian.org/security/)
- [Debian Snapshot Archive](https://snapshot.debian.org/)
- [Aptly – Debian Repository Management](https://www.aptly.info/)
- [Pulp – Software Repository Management](https://pulpproject.org/)
- [Terraform – Dependency Lock File](https://developer.hashicorp.com/terraform/language/files/dependency-lock)
- [Terraform – Provider Network Mirror Protocol](https://developer.hashicorp.com/terraform/internals/provider-network-mirror-protocol)

### Software provenance and information security

- [SLSA – Supply-chain Levels for Software Artifacts](https://slsa.dev/)
- [in-toto – Securing the Software Supply Chain](https://in-toto.io/)
- [CycloneDX – Software Bill of Materials Standard](https://cyclonedx.org/)
- [SPDX – Software Package Data Exchange](https://spdx.dev/)
- [ISO/IEC 27001:2022 – Information Security Management Systems](https://www.iso.org/standard/27001)