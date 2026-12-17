---
title: "Merry Patchmas"
slug: merry-patchmas
date: 2026-12-17
lastmod: 2026-12-17
author: Ronny Roethof
categories: ["security-privacy", "career-sysadmin"]
tags: ["cve", "cisco", "fortinet", "linux-kernel", "php"]
summary: "Cisco, Fortinet, Oracle, the Linux kernel and PHP all have serious problems in the week before the holidays. The bugs are not the story. Our capacity to keep up is."
description: "A sysadmin's sarcastic look at the December 2026 vulnerability pile-up across Cisco, Fortinet, Oracle, Linux and PHP, and why patching is a capacity problem."
---

*Just when you thought you could start winding down.*

The plan was simple. Close the year, hand in the last tickets, buy the good cheese, and sit down to a quiet Christmas dinner with a clear head. Then Jan Guldentops posted a warning on LinkedIn this morning, and Frank Leest followed with four more. Cisco, VMware, Oracle and Linux all have a serious hole, PHP joined the list this afternoon, and Fortinet showed up uninvited. The attackers did not get the memo about the holidays.

## The Perimeter Is the Gift

Start with Cisco, because Cisco brought the big present. CVE-2026-131524 in ASA and Firepower Threat Defense scores a perfect 10.0. One crafted HTTP request to the VPN web server and the attacker runs code as root. Cisco says it has been exploited since November, so the attackers have had a head start on your holiday shopping. That makes 133 ASA releases and 60 FTD releases vulnerable, going back to ASA 9.16.1 and FTD 7.0.0. There is no workaround.

A VPN endpoint cannot hide behind another firewall. It has to be reachable, so it is the one door you cannot lock. Patch now.

Do not stop at one update. Cisco disclosed four more VPN vulnerabilities the same day, including a login bypass. The releases that fix the root flaw do not fix those four. Read both advisories and run Cisco's software checker against your exact release. Consider it a bonus round.

Fortinet is the same story with a different logo. CVE-2026-142383 in FortiWeb scores 9.8. A path traversal in the management interface gives an unauthenticated attacker administrator rights. Fortinet shipped the fix on 9 December. A public proof of concept appeared on 13 December. Lava Security saw real attacks on 15 and 16 December. That is about a week from patch to exploitation, which is faster than most of us get the Christmas tree upright.

The honeypot attack shows what the attacker does with it. A hidden admin account, a full copy of the configuration, the stored credentials and the TLS private keys, then internal applications exposed to the internet. Whether production appliances were hit that way, nobody knows yet.

Here is the part that matters. Patching does not remove the rogue admin account. It does not un-steal the private keys. After you upgrade to a fixed build (8.0.6, 7.6.10, 7.4.14 or 7.2.13, depending on the branch), go through the admin accounts and the recent config changes. Secure the logs first. Lock the management interface to trusted networks. If anything looks wrong, assume the whole configuration is gone, rotate every stored credential and replace every certificate whose key lived on the box. That is a lot of wrapping for one present.

We buy these products to protect the perimeter. They sit on the perimeter. When they fail, they fail with the keys to everything behind them.

Oracle also wants a seat at the table with Oracle24Shell, CVE-2026-127507, CVSS 9.8. Remote code execution, no login, public exploit code. Your databases are segmented and firewalled. Should be, anyway.

## Root in One Second

Then the kernel, as a stocking stuffer. Dirty Wrap, CVE-2026-145930, disclosed on 16 December with a public exploit. CVSS 7.8, local access required. It is tempting to file that under "January." Don't.

The bug sits in kTLS. A splice followed by a send can write into the page cache of a file the caller may only read. The exploit rewrites `su` in memory and runs it. Under a second, no disk writes, and a reboot or a dropped page cache restores the original binary. That also means rebooting an unpatched kernel hides the evidence and fixes nothing. Every kernel since 4.20 is affected, and the researcher got root on Ubuntu, Debian, RHEL, SUSE, Amazon Linux and Fedora. SELinux enforcing did not stop it. Neither did Ubuntu's AppArmor restriction.

Local access sounds like a high bar until you remember what the rest of this post hands out. One foothold from a Cisco box or a FortiWeb appliance and Dirty Wrap does the rest. Shared hosting, CI runners and container platforms live in that world every day. On hosts that load the `tls` module on their own, as Ubuntu does in some setups, the researcher even escaped a default Docker container to root on the host.

The timeline is the part I keep thinking about. A public patch showed up on 30 October. The fix hit mainline on 3 December. Stable kernels followed on 14 December. The CVE, the name and the exploit arrived on 16 December. The repair sat in plain sight for weeks. Almost nobody reads kernel mailing lists for a living, and nobody has time to, least of all in December.

Install your vendor's kernel update, check the vendor advisory and not the upstream version number, and reboot. If you cannot patch yet, block the `tls` module from loading. A plain blacklist does not work, because `bonding` pulls it in. The stopgap also breaks kTLS for software that uses it.

## PHP, Right on Schedule

On 17 December, the PHP team [released security updates](https://www.php.net/archive/2026.php#2026-12-17-1) for all five supported branches: 8.2.37, 8.3.38, 8.4.29, 8.5.14 and 8.6.1. In its pre-announcement, the team said the issues it rated critical require a non-default configuration or an uncommon setup.

This is not October. PHP2Shell was an out-of-cycle emergency, unauthenticated RCE on any web-facing install. Today's release is part of the regular four-week cycle, and the same warning went out before the 19 November release. That is the signal. Critical fixes in PHP are now a calendar item, like the office Christmas party, except nobody is looking forward to it. The question is whether your process treats it that way.

Frank Leest made the right point. Most organizations do not know which PHP versions they run, let alone with what configuration. PHP hides in monitoring tools, control panels and internal apps nobody has touched in years. Know where it runs before the next release lands.

Then the traps. On RHEL or Ubuntu LTS the fix is backported, so the version number does not move like upstream. Check the vendor advisory and the package changelog for the CVE, not the version string. Containers, third-party repos and PHP bundled inside other products are not touched by a system update. And restart PHP-FPM or Apache afterwards. A patched package with an unpatched process in memory protects nothing. PHP 8.2 also reaches end of life on 31 December. Plan that upgrade now, unless you enjoy starting the new year with an unsupported runtime.

## The Leftovers Are Still Hot

Meanwhile NemesIIS (CVE-2026-142748, CVSS 9.8) and the vCenter flaws (CVE-2026-123903 and CVE-2026-123890) are still being exploited at scale. Attackers do not care when a CVE was published. They care about the box you did not patch. An unpatched vCenter from last month is a better target than anything announced today, and unlike the Christmas ham, it does not improve with time.

## One Click and a Phone Buzz

This is where I get to feel smug for a moment. I run my updates through my own Ansible UI, [rroethof/ansible-ui](https://github.com/rroethof/ansible-ui), and on a week like this one it earns its keep. I press one button. The run starts, and a few minutes later my phone shows an overview per machine with the patches that were applied after the run began. No SSH loop, no spreadsheet, no guessing which box got skipped.

The button is the easy part, though. The real work sits underneath it, in the playbooks and roles. A UI that starts a sloppy playbook just fails faster and with a nicer progress bar. Good roles are boring on purpose: idempotent, tested, the same on every host, and written so that a failed machine is visible instead of silently skipped. I put the effort into those, and in return the update run on a week like this is a non-event. I would not go back to doing it by hand.

That per-machine overview is the part that matters. "I ran the update" and "all machines are patched" are two different statements, and the gap between them is where incidents live. A list per host tells you which machines took the patches and which did not, while you are still standing in the kitchen with a glass in your hand.

A few honest caveats. Automation does not replace knowing what you run. If a machine is not in the inventory, the button does not know it exists, and Dirty Wrap does not care about your inventory. A patch run is also not finished until the reboot, and the kernel fix from this week does nothing before it. And a tool that can patch every machine you own with one click is exactly the kind of product this post warns about. It holds the keys to the fleet, so it belongs on a locked-down management network with proper authentication, not on the open internet. I would not like to read about my own UI in someone else's blog post.

The code is on GitHub: [github.com/rroethof/ansible-ui](https://github.com/rroethof/ansible-ui).

## It Does Not Stop on Its Own

I have seen a lot of patch management policies. Most of them are well written. A policy in a PDF has never closed a CVE. A person with a maintenance window and the authority to use it does.

Look at the week. Four vendors, a dozen CVEs, one embargoed PHP release, and a year-end freeze that conveniently starts tomorrow. That is not a workload a small team absorbs between tickets. It needs people with time to read advisories, an inventory that tells you within the hour what runs where, a process that does not depend on one hero, and a manager who understands why a quiet week can still be an emergency. Teams running on the edge all year will break first, and December is when the edge is closest.

Jan Guldentops hopes for a Christmas truce. Attackers do not observe one. The only truce you get is the one you build before the holidays start.

The only way to win this race is to start it before the attacker does, and the attacker is fast. With the current AI tooling, turning a fresh patch or a public proof of concept into a working exploit takes minutes, not days. The week between the FortiWeb fix and the first attacks looks almost generous in that light, and I would not count on it staying that long. So the alert comes in, the patch is available, and I slam the button. No meeting about it, no waiting for the next maintenance window, no "let's look at it after the holidays." Minutes against minutes. The only reason I can compete is that the playbooks and roles were already in place before the alert arrived.

So patch. Reboot. Glance at the overview on your phone, go home, eat the dinner, and keep the phone on. Merry Patchmas.

## Sources

Jan Guldentops, LinkedIn post, 17 December 2026.

Frank Leest, LinkedIn posts on the upcoming PHP security release (16 December 2026), on Dirty Wrap (16 December 2026), on Fortinet FortiWeb CVE-2026-142383 (17 December 2026) and on Cisco ASA and FTD CVE-2026-131524 (16 December 2026).

Cisco Security Advisory cisco-sa-asaftd-vpn-rce-r4rHZ4QV, 16 December 2026.

Fortinet PSIRT advisory FG-IR-26-280, 9 December 2026.

Juan Agustin Niccolini, "Dirty Wrap: any user becomes root through kTLS", agus.red, 16 December 2026.

PHP.net news archive 2026: security releases for PHP 8.2 through 8.6 (17 December 2026), the pre-announcement (16 December 2026), and the remote code execution advisory (21 October 2026).