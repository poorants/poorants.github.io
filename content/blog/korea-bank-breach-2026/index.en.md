+++
title = "How the data got out: an analysis of the 2026 Korean financial-sector breaches"
date = 2026-12-01T00:00:00+09:00
draft = false
tags = ["security", "incident-analysis", "api-security", "ai-agent", "finance"]
description = "Sixteen Korean financial firms leaked about 100,000 records between late September and mid-October. No public CVE, and the leaks came from side systems, not online banking."
+++

The question going around the security industry in Korea right now is probably "Which product, which version, which CVE was behind the bank hacks?" When an incident happens, the familiar routine is to find the vulnerability ID, check whether you run that product, and report on patch status. But if you gather up the reporting and analysis on this incident and read it through, there isn't really an answer to give. Nowhere in the public material is a CVE named as the cause of the breaches at Korean banks.

The Financial Services Commission (FSC) alone counted 16 firms and about 100,000 records between late September and mid-October (as of October 14). Since then KB Kookmin has revised its count upward and Daishin Securities has reported another 38,000-plus customers, so the real total is larger. This post puts together, from public articles and analysis reports, where the incident started and how it unfolded. Quite a few numbers and explanations differ between reports, and where they do, I have said so rather than picking one.

## What happened from late September

It started on the last weekend of September. Early on September 27, Hyundai Capital's loan-agent page was attacked for 24 minutes. The company did not catch it in-house and only noticed five days later. That afternoon Welcome Savings Bank was hit, that night attacks on KB Kookmin Bank began, and the next evening it was Shinhan Bank's turn.

| Date | Institution | What was attacked | Size of leak |
|---|---|---|---|
| 9/27 | Hyundai Capital | Loan-agent page | 146 loan agents |
| 9/27 | Welcome Savings Bank | Corporate-client data (system not disclosed) | 2,370 records |
| 9/27–29 | KB Kookmin Bank | Employee mobile work-support system | 2,210 people |
| 9/28–30 | Shinhan Bank | Loan-agent mobile site | 25,729 people |
| 9/30 | Hana Bank | Sales-support system (ODS) | 89 people |
| 10/1 | BNK Busan Bank | Mobile sales-support system | 11 contractors |
| 9/16– | Yegaram Savings Bank | Customer-data server | 43,246 people |

※ For Yegaram Savings Bank there is a record of external access as early as September 16, earlier than the others. Its count was first reported as about 40,000 and corrected to 43,246 on October 16. KB Kookmin first announced 119 people, then on October 26 an FSS inspection found another 1,631 customers and 460 employees, bringing it to 2,210.

What stands out is how long the attacks ran. At KB Kookmin the attack went on for more than 42 hours, and at Shinhan it took 30 hours from the first anomalous access to the final block. Shinhan blocked IPs and halted the service partway through, but a second wave came in from new IPs. In mid-October Saemaul Geumgo, OK Savings Bank, DB Savings Bank and KDB Capital were added to the list, and in late October Daishin Securities and Mirae Asset affiliates followed.

Woori Bank and NH NongHyup Bank, on the other hand, blocked the same attempts, and the three internet-only banks saw only probing.

## The leaks did not come from online banking

Look again at the third column and a pattern shows. Among the institutions in the table, none leaked data from the core internet or mobile banking service. What was attacked were systems that sit next to the main service: a site used by loan agents, a mobile work app staff use outside the office, a branch sales-support system.

Customers don't use these systems every day, so they draw less attention, but they hold a fair amount of data the business needs. Shinhan lost not only names and phone numbers but annual income, loan limits and loan-product details, because that site was used for loan consultations. At Hana, resident registration numbers and employer details went too. No leak of account passwords or card numbers was announced, but in its revised disclosure KB Kookmin listed account numbers, deposit balances and credit ratings among the leaked fields. Being a side system did not make the data it held any lighter.

That is also why, after its emergency meeting on October 2, the FSC ordered firms to "check every IT asset reachable from outside, whether or not it faces customers." The systems in question were not "customer-facing," and very likely sat low on the inspection priority list.

## How the data got out

Reports describe the attack method a little differently. Putting together what has come out so far, it falls into three broad strands.

**First, record-level authorization checks were missing.** In the Shinhan case, the attacker was reported to have fed in arbitrary input values to obtain customer numbers and then looked up contact details with them. Among the overseas analyses, Miggo, reconstructing the attack flow, likewise found that the requests that pulled the data carried nothing malicious and were well-formed, legitimate-looking API calls. If a request came in with only the customer number changed, the server returned the record without checking again whether that user was allowed to see it. The industry calls this IDOR, and the API-security world calls it BOLA; it has sat at the top of the OWASP API Security Top 10 for years. KISA's emergency advisory of October 3 singled out the same thing: "use test accounts to check whether changing a document or user ID exposes someone else's data."

**Second, identity verification was skipped.** In the Shinhan case, traces of access that bypassed the normal identity check were found together with attempts to get around phone authentication. There were also reports of unauthorized access that abused the structure of the bank's internal messaging format.

**Third, credential stuffing and IP rotation.** Some reports mention credential stuffing, replaying account details leaked elsewhere, and an anonymous source mentioned packet replay. The attacker kept rotating IPs to dodge blocks. The FSS counted 28 distinct IPs used against Korean financial firms; the 359 IPs found by Oasis Security cover all ARTEX-related activity worldwide, so the two figures measure different things.

The three are not mutually exclusive. The attacker may have obtained one account and then scraped an API that lacked authorization checks, or the way in may have differed from one institution to the next. Whichever explanation you follow, though, none of them says a known vulnerability in a software product was used.

![An AI penetration agent rotates IPs, gets into side systems open to the internet, and repeatedly pulls customer records through a lookup API with no authorization check](bank-breach-attack-flow.webp)

## Who, and with what

In early October the security vendor Genians found something interesting on a server suspected of being used in the Shinhan attack. The web page title contained the string "ARTEX-自主渗透测试控制台", roughly "autonomous penetration-testing console."

ARTEX is an open-source penetration-testing framework developed in China and published on GitHub. Several LLM agents split reconnaissance, vulnerability discovery and exploitation between them, and it was originally known as a prize winner in a Baidu Security Response Center competition. As the incident grew, the developer took the project closed-source and the original repository and Docker image came down on October 11, but forks and mirrors remain.

Who used it is still hard to pin down. In its October 7 analysis CrowdStrike assessed, with moderate confidence, that the attacker was likely a Chinese speaker with a financial motive, and did not tie the activity to any named group. The main model was DeepSeek, reached through a reseller, supplemented by GLM and Grok. Hunt.io narrowed this further to a single individual. Analyses linking China-nexus state groups to ARTEX did appear, but they concern other campaigns after the bank breaches and do not connect directly to this one. Korean authorities have confirmed traces of ARTEX, but their position is that it has not been established whether every incident was the same attacker, or which specific steps the AI carried out.

## Why now, and why all at once

The techniques ARTEX used are not new. Missing authorization checks and credential stuffing are old attacks, and the flaws are ones a person could find by hand. What changed was speed and breadth. Five institutions were hit back to back in the four days from September 27 to 30, and at a single target the lookups went on for dozens of hours, swapping IDs without tiring. The agent repeated work that would have been tedious to do by hand.

And what that agent went after happened to be the less-inspected side systems. External services get regular penetration tests and vulnerability assessments, but a loan-agent site or a staff app is often missing from the asset inventory or outside the assessment scope. Common flaws, systems nobody was looking at, and a tool that sweeps through them quickly, all meshing at once: that is the most measured reading the available material supports.

## Which is why there is no CVE

Back to the opening question. A CVE is an ID assigned to a vulnerability in a software product used in many places. If an API on a loan-agent site a bank built itself returns other people's records, that is a design flaw in that one service and not something a CVE covers. There is no patch to download and apply, and no product version to check.

The contrast with a Java vulnerability from the same period makes the difference clear. CVE-2026-114938, the so-called "Java4Shell" that Oracle patched on November 17, is a memory-corruption bug in the OpenJDK Base64 decoder, rated 9.2 under CVSS 4.0. With a vulnerability like that, you find the Java versions in your asset inventory, update them, and you are done. The bank breaches were the kind that approach does not catch. Part of why so many people are asking about "the bank hack CVE" right now may simply be that the two arrived at the same time.

## How the authorities responded

The direction of the response points back to the cause. KISA's advisory of October 3 listed server-side authorization checks on every request, ID-tampering tests, parameterized queries and restrictions on outbound URL fetches (SSRF) as items to check. It did not ask for any specific product to be patched. On November 17 the Financial Supervisory Service called in 227 electronic financial business operators and 47 online investment-linked finance operators and required a full review of every externally exposed IT asset, service and API. If a vulnerability threatening customer funds or personal data turns up, they are to stop the service and cut external access at once, and if an incident happens after the review, the regulator said it will look at whether the review was done properly.

## Summary

Here is what has been established so far. Between late September and mid-October, about 100,000 records leaked from 16 financial firms, and the damage has since spread to securities firms. The leaks came from externally exposed side systems such as loan-agent sites and staff apps. Missing record-level authorization checks, bypassed identity verification and credential stuffing are the causes named, and traces of the open-source AI penetration tool ARTEX were found on an attack server. There is no public CVE. Who the attacker is, and how much the AI actually did, have not been confirmed, and I plan to add to this post when the investigation results come out.

---

**References**

- [2026 financial-sector AI hacking and data-leak incident — IT Wiki (Korean)](https://itwiki.kr/w/2026%EB%85%84_%EA%B8%88%EC%9C%B5%EA%B6%8C_AI_%ED%95%B4%ED%82%B9_%EB%B0%8F_%EC%A0%95%EB%B3%B4%EC%9C%A0%EC%B6%9C_%EC%82%AC%ED%83%9C)
- [Unknown Threat Actor Uses AI-Driven ARTEX to Target South Korean Finance — CrowdStrike](https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/)
- [Leak came through the loan-agent site — Segye Ilbo (Korean)](https://www.segye.com/newsView/20261001516802)
- [KB Kookmin leak revised from 119 to 2,210 — MTN (Korean)](https://news.mtn.co.kr/article/2026102620431848443)
- [AI swept financial-sector vulnerabilities; bank hacking damage mounts — Electronic Times (Korean)](https://www.etnews.com/20261003000032)
- [Financial sector on alert over AI hacking — Dailian (Korean)](https://www.dailian.co.kr/news/view/1697599)
- [Emergency advisory to strengthen security after financial-sector hacks — MTN (Korean)](https://news.mtn.co.kr/news-detail/2026100412104913447)
- [FSS inspects 274 electronic finance firms — Digital Daily (Korean)](https://www.ddaily.co.kr/page/view/2026111715402467129)
- [ARTEX Exposed: Infrastructure Behind the South Korea Bank Hack — Hunt.io](https://hunt.io/blog/artex-south-korea-bank-infrastructure)
- [ARTEX and the Korean Bank Breaches: What to Check First — Miggo](https://www.miggo.io/post/artex-korean-bank-breaches-what-to-check)
- [Open-Source AI Agent Hacked Seven South Korean Banks — TechTimes](https://www.techtimes.com/articles/328541/20261005/open-source-ai-agent-hacked-seven-south-korean-banks-exposing-65000-records.htm)
- [Oracle issues emergency patch for 11 RCE flaws including "Java4Shell" — Boannews (Korean)](https://www.boannews.com/news/articleView.html?idxno=147336)
