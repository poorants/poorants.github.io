+++
title = "2035 Became 2031: Revising My Post-Quantum Timeline After One Month"
date = 2026-12-28T00:00:00+09:00
draft = false
tags = ["security", "cryptography", "post-quantum", "compliance", "tls"]
description = "Korea moved its target for critical systems up to 2031, and in December AI labs reported weaknesses in existing cryptography. I checked what in my two November posts is out of date and what still holds."
+++

On November 8 I put together a [post-quantum transition timeline](/en/blog/pqc-transition-timeline-2035/) and wrote in the title that 2035 is closer than it looks. Eight days after that post went up, Korea's National Intelligence Service (NIS) moved its transition target for critical systems up to 2031. Then, in the first week of December, the NSA, NIST, Chrome, and Anthropic and OpenAI all said "go faster" within a few days of each other.

The date I had called close got closer within a month, so I reopened the two posts I wrote back then and looked for what had gone stale. One was the timeline. The other was the [hybrid TLS experiment](/en/blog/pqc-hybrid-tls-interop/), which concluded "switch key exchange now, certificates slowly." Both needed corrections.

## Korea's 2035 became 2031

On November 16 the NIS, together with the National Security Research Institute, released drafts of a cryptographic security standard and a post-quantum transition guidebook. In them, the target for critical systems, such as those handling state secrets or running national infrastructure, moved from 2035 to 2031. The change came out of a joint meeting of the ministries involved, and the drafts will be finalized in the first half of 2027 after agencies send in their comments.

That does not make 2031 the deadline for every system. What moved is the date for critical systems, and the nationwide transition that includes everything else is still discussed with 2035 as the target. In practice the difference is still large. Under the notice the NIS posted in September, post-quantum key exchange becomes mandatory in cryptographic modules in January 2029. I had thought there would be about six years to move critical systems once validated modules were available, and that shrank to two or three.

The private sector moved too. On December 9 the Ministry of Science and ICT and KISA, Korea's internet security agency, released a draft transition guide for private companies. It says to take inventory of cryptographic assets first, to go hybrid by running existing and post-quantum algorithms together, and to build systems so that algorithms are easy to swap.

![The schedule as I wrote it in November next to the schedule as of late December. Korea's target for critical systems moved from 2035 to 2031, and Chrome's end of trust in P-256 CAs in March 2027 is new](timeline.en.webp)

## It wasn't a quantum computer that moved the dates

Up to my last post, the reason to hurry was the quantum computer. The reason that arrived in December was a different one.

On December 5 Anthropic and OpenAI published a joint statement. While testing unreleased models, each company had found weaknesses in some of the cryptography that protects the internet. They said the weaknesses are in the underlying mathematics rather than in implementations, and that they had been there all along. Both companies pulled the transition of their own systems, previously planned for several years out, into the first half of 2027.

Three days earlier, on December 2, the NSA had advised immediate transition for national security systems. The next day NIST said it still has confidence in its post-quantum standards, and that it will soon publish a more aggressive schedule for retiring existing algorithms. That means "deprecated after 2030, disallowed after 2035," the backbone of my timeline post, is also about to change.

Some caution is needed here. Nobody has disclosed which algorithm was weakened, or by how much. Some press reports pointed at elliptic curve cryptography, but neither the companies nor the authorities have confirmed that, and the joint statement said there is no immediate threat to the public. There is still no basis for saying that RSA is broken or that elliptic curves have fallen.

It also needs to be kept apart from another piece of news from around the same time. A paper Anthropic released on November 30 looked at the opposite side: the lattice problems that the new algorithms, ML-KEM and ML-DSA, rely on. The UK's NCSC judged that this research does not threaten the two standards, and it is a separate matter from the weaknesses in the joint statement. Mix the two stories together and it is easy to reach the wrong conclusion, that the new algorithms can't be trusted either and it is better to wait.

## "Certificates slowly" was only half right

In the experiment post I wrote that post-quantum certificates are 12 times larger and break connections with older versions, so there was no need to rush. For post-quantum certificates themselves I still think so. But if it read as "certificates in general can wait," that part needs correcting.

The reason is that Chrome will stop trusting certificate authorities (CAs) that use ECDSA P-256 keys on March 15, 2027. That is less than three months away. What counts is the key of the CA that signed the certificate, not the key in the server certificate, so looking at your own server key won't tell you whether you are affected. According to one analysis of certificate transparency logs, 27.5% of the TLS certificates newly issued in November came from CAs using P-256 keys.

The place to move to is not a post-quantum certificate. Getting a new certificate from a CA with a P-384 or RSA key is enough, so this is a different job from the one where I worried about cutting off older clients. Chrome also strongly recommended moving the server's own key off P-256, but that has no deadline yet. Private CAs are outside this change.

So there were two jobs in certificates, running at different speeds, and I had lumped them into one. Getting off P-256 CAs is a matter of months, and moving to post-quantum certificates is still a matter of years.

My explanation that signatures are not urgent also got a little weaker. I wrote that key exchange comes first because traffic recorded today can be decrypted later, and signatures come later because a forgery only matters if the algorithm is broken at that moment. The principle holds, but the assumption that the moment is the day a quantum computer arrives has been shaken. The NSA's advice also put first the things that are hard to change later, such as firmware signing and hardware roots of trust.

## Hybrid stays as it was

Fortunately, one conclusion needs no correction: switch key exchange now.

Hybrid key exchange (X25519MLKEM768) uses a classical elliptic curve and ML-KEM together, so the session key stays safe as long as either one holds. In the earlier post I mostly described it as insurance, with the old algorithm covering for a flaw in the new one. This time it turned out to insure the other direction as well. Even if the weakness is on the elliptic curve side, ML-KEM remains.

Chrome again recommended turning this hybrid on in its announcement, and Firefox said it will keep preferring it. What changed is what happens when a hybrid connection can't be made. In that case Firefox will now put P-384 ahead of X25519 and P-256. As the experiment showed, if one side is an old version, the connection drops to the old method without any warning. Recording which method each connection negotiated matters more than it did a month ago.

## The timeline, rewritten

| Item | What I wrote in November | As of late December |
|---|---|---|
| Korea, critical systems | 2035 | **2031** (draft, final in the first half of 2027) |
| US federal high-value systems | Key exchange by end of 2030, signatures by end of 2031 | Unchanged |
| NIST retirement of existing algorithms | Deprecated after 2030, disallowed after 2035 | Faster schedule announced (date not set) |
| Chrome trust in P-256 CAs | Not mentioned | **Ends March 15, 2027** |
| Hybrid key exchange | Fine to switch now | Unchanged |
| Post-quantum certificates | Slowly, alongside existing certificates | Unchanged. Replacing P-256 CAs is separate and comes first |

This is what I could confirm in late December, and I don't expect the table to last long either. When NIST's new schedule and the final NIS documents come out, at least two rows will change again. I left the two November posts as a record of what I knew then and added a link to this post at the top of each.

## Sources

- ZDNet Korea, [NIS moves PQC target up four years, to 2031 (Korean), 2026-11-16](https://zdnet.co.kr/view/?no=20261116155444)
- Boannews, [NIS presents guidance on cryptography for the quantum era (Korean), 2026-11-16](https://www.boannews.com/news/articleView.html?idxno=147297)
- Boannews, [KISA to release a PQC transition guide for the private sector (Korean), 2026-12-07](https://www.boannews.com/news/articleView.html?idxno=147802) / [PQC transition guideline for the private sector is out (Korean), 2026-12-09](https://www.boannews.com/news/articleView.html?idxno=147882)
- NSA, [NSA Advises Immediate Transition to Post-Quantum Cryptography, 2026-12-02](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- NIST, [Statement on the implications of recent research for cryptographic security, 2026-12-03](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)
- Anthropic and OpenAI, [Joint statement on cryptography, 2026-12-05](https://www.anthropic.com/news/joint-statement-cryptography)
- UK NCSC, [Statement on recent post-quantum cryptography research, 2026-12-01](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research)
- Google, [Keeping HTTPS Connections Safe in Chrome, 2026-12-03](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
- Mozilla, [Accelerating our post-quantum transition, 2026-12-03](https://blog.mozilla.org/en/mozilla/post-quantum-transition/)
- ctlogs.dev, [Analysis of the share of certificates issued by P-256 CAs](https://ctlogs.dev/blog/post-quantum-tls-certificates)
- PostQuantum.com, [256-Bit Elliptic Curves Broken? (algorithm still unconfirmed, updated 2026-12-23)](https://postquantum.com/security-pqc/256-bit-elliptic-curves-broken/)
