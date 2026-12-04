---
title: "Post-Quantum Cryptography: From Quantum Threat to a Question of Trust"
slug: post-quantum-cryptography-from-quantum-threat-to-a-question-of-trust
date: 2026-12-04
lastmod: 2026-12-04
draft: false
author: "Ronny Roethof"
cover: posts/2026/12/post-quantum-cryptography-from-quantum-threat-to-a-question-of-trust/cover.jpg

categories:
- security-privacy
- digital-sovereignty

tags:
- pqc
- ml-kem
- crypto-agility
- tls
- iso27001

summary: "The quantum threat is real, but can we blindly trust the cryptography designed to protect us against it?"
description: "A personal and technical perspective on post-quantum cryptography, historical cryptographic backdoors, hybrid TLS, crypto-agility, digital sovereignty and ISO 27001."
---

Edwin Ribbers has once again given me something to think about with his article [PQC-ophef: waar cryptografie echt knelt onder de Cbw en in een haperende keten](https://www.linkedin.com/pulse/pqc-ophef-waar-cryptografie-echt-knelt-onder-de-cbw-en-edwin-ribbers-4vpme/).

Coincidentally, I spent some time this week talking to a few friends from Ethical Hacker Groep Nederland (EHGN), the Dutch ethical hacking community. Naturally, post-quantum cryptography came up. However, our conversation quickly took a slightly different direction. While governments, intelligence agencies and technology companies are encouraging us to migrate to new cryptographic standards, another question emerged. **Should we blindly trust the cryptography that is supposed to protect us?**

## A Very Real Threat

Let me be clear. I am not denying the threat posed by quantum computing. A sufficiently powerful quantum computer could fundamentally undermine much of our current asymmetric cryptography, including RSA, Diffie-Hellman and elliptic curve cryptography. With *Harvest Now, Decrypt Later*, that threat is already relevant today. Encrypted traffic can be intercepted and stored with the intention of decrypting it ten or twenty years from now. For information that needs to remain confidential for decades, this presents a serious risk.

The development of post-quantum cryptography is therefore both logical and necessary. With ML-KEM, ML-DSA and SLH-DSA, we have had concrete NIST standards since August 2024. But that brings us to the slightly less comfortable side of the story.

## Who Watches the Watchers?

What if the cryptographic standards we are being encouraged to adopt contained a deliberately introduced weakness? What if certain parties possessed knowledge that allowed them to circumvent that cryptography? Considering our history, these are not particularly unreasonable questions.

Take Crypto AG. A Swiss supplier of cryptographic equipment that was secretly controlled by Western intelligence agencies for decades. Equipment used around the world to protect confidential communications had, in certain cases, been deliberately weakened. Or consider Dual_EC_DRBG, a cryptographic random number generator recommended by NIST. Researchers raised concerns about a potential backdoor as early as 2007. Following the Snowden disclosures, NIST advised against using the algorithm in September 2013. Its removal was announced in 2014, followed by the revised standard, SP 800-90A Rev. 1, in June 2015. This is not science fiction. It is our own cryptographic history.

Does this mean that today's PQC standards contain backdoors? There is no convincing evidence to support that claim. Furthermore, these algorithms are the result of years of public research involving international cryptographers, not just US government agencies. However, debate within the cryptographic community continues.

## A Familiar Name: Daniel J. Bernstein

One of the people who has raised concerns about the NIST standardisation process and the security margins of Kyber, the foundation of ML-KEM, is Daniel J. Bernstein, better known as djb. That name takes me quite a few years back into my own IT history. FreeBSD, djbdns and, of course, qmail. I used djbdns for years and was a big fan of qmail. We are talking about technology that was already part of our infrastructure around the turn of the century.

Small, specialised components, privilege separation, minimal complexity and security by design. Long before we had marketing departments inventing fashionable terminology for these principles. Over the past few decades, I have built, managed, secured and watched infrastructure evolve. Some of the principles presented as innovative today were already part of our daily work back then.

Seeing Bernstein's name again in a discussion about the future of cryptography brings that history full circle, especially given the influence of his later work on Curve25519, Ed25519 and ChaCha20. That does not mean I automatically accept every conclusion Bernstein reaches. Other cryptographers have challenged his arguments. But this is precisely the kind of independent technical debate that matters.

Cryptography does not become more secure because everyone agrees. It becomes more secure because people keep trying to prove each other wrong. Critical researchers deserve serious attention without their conclusions being accepted as unquestionable truth. The same principle applies to the organisations publishing the standards.

## Zero Trust, Except When It Comes to Cryptography?

Over the past few years, we have spent considerable time discussing Zero Trust, supply chain security and digital sovereignty. We do not blindly trust our suppliers, we assess software, conduct penetration tests and strive for greater control over our infrastructure. But what about the cryptographic foundations upon which that infrastructure depends?

I can run my entire infrastructure in my own datacentre, operate my own PKI and use exclusively open-source software. Yet I still depend on cryptographic algorithms, libraries, hardware, firmware and their associated software supply chains. A backdoor does not necessarily have to exist within the algorithm itself. A compromised cryptographic library, a predictable random number generator or a manipulated software update could be sufficient. You do not even need a quantum computer for that.

Digital sovereignty, to me, is therefore about more than owning the hardware on which my data resides. It is about understanding my dependencies, having the ability to independently examine them and being able to replace them when necessary.

## Why Hybrid Cryptography?

This is precisely why hybrid post-quantum cryptography appeals to me. A combination such as X25519 and ML-KEM-768 uses both classical and post-quantum cryptography. In a correctly designed hybrid construction, the resulting shared secret remains protected as long as at least one of the underlying mechanisms remains secure, within the security assumptions of that construction.

National cybersecurity agencies do not all recommend the same approach. The US National Security Agency, through CNSA 2.0 for National Security Systems, specifies ML-KEM-1024 and does not consider hybrid constructions necessary to achieve cryptographic security. Germany's BSI and France's ANSSI, on the other hand, recommend hybrid approaches during the transition. The Dutch PQC Migration Handbook, developed by AIVD, CWI and TNO, also recommends a hybrid approach. Different organisations, different approaches to risk. These differences are not evidence of manipulation, but they demonstrate that there is more than one defensible migration strategy.

Personally, I prefer a hybrid approach during this transition. Not because I inherently distrust ML-KEM, but because I would rather not become entirely dependent on a single new cryptographic assumption. Hybrid cryptography mitigates algorithmic risk. It does not eliminate implementation or supply chain risk.

## Meanwhile, I Am Ticking Off My Checklist

The amusing part of this entire discussion is that, while writing this article and questioning the trustworthiness of post-quantum cryptography, I am also validating it within the infrastructure I manage, partly in preparation for our upcoming ISO 27001 audit.

Today's results:

```text
Hybrid PQC confirmed           17
Handshake not validated         1
Total                          18
```

Seventeen out of eighteen web endpoints tested support hybrid post-quantum key exchange. The handshake for the remaining endpoint could not be validated. The cause still needs to be established. Am I quantum-safe now? Of course not. What I am primarily validating is the cryptography exposed by my reverse proxy. That tells me nothing about the underlying applications, databases, internal APIs or SSH connections.

Hybrid key exchange is also not the same as post-quantum authentication. TLS traffic can be protected against *Harvest Now, Decrypt Later* while authentication and certificate signatures still rely entirely on classical cryptography. My current testing does not establish post-quantum security for those signatures. Seventeen green checkmarks do not necessarily represent seventeen independent cryptographic implementations either.

I have established what I can technically measure. The fact that I simultaneously question the trustworthiness of that same technology is not contradictory. As far as I am concerned, that is simply part of the job.

## Crypto-Agility? Isn't That Just Good Architecture?

I have seen the transition from SSL to TLS, the retirement of SHA-1 and the removal of outdated cipher suites. These relatively straightforward technical changes regularly turn into entire projects within organisations. Not because changing a configuration file is particularly complicated, but because nobody knows exactly what will break afterwards. That forgotten application, that ageing appliance or that Java application with its own truststore. And now we call it crypto-agility.

Why would we design infrastructure in which a fundamental component cannot be replaced in a controlled manner in the first place? With Linux, Ansible, Git, NetBox, automated certificate issuance and technical security assessments, we can already gain considerable visibility and control over our cryptographic infrastructure.

I would like to see us move towards *CBOM as Code*. Rather than maintaining a cryptographic inventory in a spreadsheet that gets manually updated once a year, we should collect as much of that information as possible directly from the actual infrastructure. After all, you cannot replace something in a controlled manner if you do not even know you are using it. Crypto-agility must also work in both directions. Not just from classical cryptography to post-quantum cryptography, but also from post-quantum cryptography to an alternative should the need ever arise.

## Compliance Versus Trust

ISO/IEC 27001:2022 includes Annex A control 8.24, addressing the use of cryptography. NIS2 and the Dutch Cybersecurity Act (Cyberbeveiligingswet), which entered into force on 15 August 2026, also address cryptographic policies and supply chain dependencies. Fair enough. But a cryptographic policy, an ISO certificate or an approved cryptographic standard does not guarantee that our information is actually secure.

This is where my perspective connects with Edwin's article. We should not merely focus on which cryptography we use, but on how much control we actually have over it. Being able to manage our own keys, replace algorithms in a controlled manner and restore our cryptographic chain of trust after a disaster matters at least as much as having a *quantum-ready* label.

A vendor that supports post-quantum cryptography today but does not allow me to replace that cryptography tomorrow introduces a form of cryptographic vendor lock-in. That seems difficult to reconcile with digital sovereignty and crypto-agility.

## Final Thoughts

I am not opposed to post-quantum cryptography. Quite the opposite. I am actively working with it. However, after all these years in IT, I have learned to distinguish between what a vendor promises, what a standard specifies and what I can actually establish through technical validation. Technology changes. Marketing terminology changes. The fundamental principles of good infrastructure architecture and security change considerably less.

History has taught us that cryptography can be deliberately weakened. That is not evidence that it is happening again today, but it is sufficient reason to continue taking independent cryptanalysis, transparency and technical verification seriously. Whether a technology originates from a commercial vendor, an open-source project, a government or an international standards organisation makes no fundamental difference to me. Perhaps the greatest challenge surrounding post-quantum cryptography is not the quantum computer itself, but how much control we actually have over the technology that is supposed to protect us from it.

**Trust alone is not a security control.**

Meanwhile, I will just keep ticking off my ISO checklist. 😉

---

## Further Reading

- Edwin Ribbers: [PQC-ophef: waar cryptografie echt knelt onder de Cbw en in een haperende keten](https://www.linkedin.com/pulse/pqc-ophef-waar-cryptografie-echt-knelt-onder-de-cbw-en-edwin-ribbers-4vpme/)
- Daniel J. Bernstein: [cr.yp.to](https://cr.yp.to/)
- NIST: [Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography)
- NIST: [Removal of Dual_EC_DRBG](https://www.nist.gov/news-events/news/2014/04/nist-removes-cryptography-algorithm-random-number-generator-recommendations)
- NIST: [SP 800-90A Rev. 1, June 2015](https://csrc.nist.gov/pubs/sp/800/90/a/r1/final)
- The Washington Post: [Crypto AG and Operation Rubicon](https://www.washingtonpost.com/graphics/2020/world/national-security/cia-crypto-encryption-machines-espionage/)
- NSA: [CNSA Suite 2.0](https://www.nsa.gov/Resources/CNSA-Suite/)
- BSI: [Migration to Post-Quantum Cryptography](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Crypto/Migration_to_Post_Quantum_Cryptography.pdf)
- ANSSI: [Post-Quantum Cryptography](https://cyber.gouv.fr/en/technological-and-cybersecurity-challenges/post-quantum-cryptography/)
- AIVD, CWI and TNO: [The PQC Migration Handbook](https://www.aivd.nl/documenten/2024/12/3/het-pqc-migratie-handboek)
- European Union: [NIS2 Directive](https://eur-lex.europa.eu/eli/dir/2022/2555/oj)
- Dutch Government: [Cyberbeveiligingsbesluit, Staatsblad 2026, 189](https://zoek.officielebekendmakingen.nl/stb-2026-189.html)

---

**Build it. Secure it. Automate it. Own it.**
