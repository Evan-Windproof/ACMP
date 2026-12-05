# AI Content Management Protocol (ACMP)

English | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md)

An open, standardized, and freely adoptable framework for AI content governance across online communities.

**Status: v0.1.0-draft — Open for public feedback.** This is a working draft, not a finalized or officially recognized standard.

## Why ACMP was created

I started ACMP because I believe many online community administrators simply want to prevent their communities from being overwhelmed by low-quality, mass-produced AI content, yet may find it difficult to write clear and practical AI content rules.

Vague or overly broad restrictions can unintentionally affect legitimate human-created works, AI-assisted projects, or ordinary discussions about AI. At the same time, communities should remain free to restrict AI content according to their own needs.

Inspired by the standardized adoption model of open-source licenses, I hope to provide a set of simple, publicly available and freely adoptable AI content management protocols. Administrators should be able to choose a suitable policy rather than write one from scratch, and community members should be able to understand its boundaries.

The goal is not to promote or oppose AI, but to make AI content management simpler, clearer, fairer and more practical. Feedback from community administrators and members is welcome, regardless of their views on AI.

## What is ACMP?

ACMP is a proposed general-purpose framework for forums, social platforms, group chats, open-source communities, and other online communities. Inspired by the standardized adoption model of open-source licenses, it aims to provide a family of reusable AI content management protocols with different levels of restriction.

Communities should be able to choose whether and how to restrict AI content. ACMP does not advocate either unrestricted AI use or a universal ban. Its purpose is to make restrictions clear, consistent, non-discriminatory, and practical to enforce.

An adopted AI Content Management Protocol should be published as a standalone policy, separate from ordinary community rules. General rules on spam, harassment, privacy, infringement, and other misconduct remain applicable. ACMP is a community governance framework, not a copyright license, law, or network communication protocol.

## Five fundamental principles

All ACMP protocols must respect:

1. **Separation of core content and hosting platforms.** Regulate the core content being shared, not the tools or platforms that merely host, display, or distribute it.
2. **Non-discrimination and technological neutrality.** Do not impose discriminatory restrictions based on who creates content or which AI product is used.
3. **Clear boundaries.** Define what is regulated, which conduct is restricted, where and when the rules apply, and how decisions are made.

4. **Freedom of reference.** Communities may restrict publication of AI-generated content, but must not prohibit using it as a reference.
5. **Recognition of human creation.** Works independently created by humans must not be classified as AI content solely because they imitate AI-generated works, particularly when supported by reliable creation records.

See [Fundamental Principles](PRINCIPLES.md).

## Content classification

ACMP distinguishes content produced with AI from content about AI.

| Group | Categories |
| --- | --- |
| AI-generated content (G) | G1: Video; G2: Images; G3: Articles and text; G4: Programming; G5: Other outputs |
| AI-related content (R) | R1: AI news; R2: AI usage; R3: General AI discussion |

Two AI involvement types are used: **AI-created content (AIC)**, where AI performs the core creative work, and **AI-assisted creation (AIA)**, where humans perform the core creative work and AI assists. No numerical AI-percentage thresholds are required.

The groups may overlap: a human-written AI news article is R1, while an AI-written AI news article may be both R1 and G3-AIC. Restrictions on generated content do not automatically apply to AI-related discussion.

See [Classification and terminology](CLASSIFICATION.md) for definitions and examples.

## Five protocol families

| Protocol | Initial scope |
| --- | --- |
| [ACMP-1 — Permissive Protocol](protocols/ACMP-1/README.md) | Broadly allows AI creation and discussion; disclosure and frequency conditions may apply. |
| [ACMP-2 — Weak Restriction Protocol](protocols/ACMP-2/README.md) | Generally allows AI content, with clear quality restrictions. |
| [ACMP-3 — Moderate Restriction Protocol](protocols/ACMP-3/README.md) | Selectively restricts specified categories or involvement types. |
| [ACMP-4 — Strong Restriction Protocol](protocols/ACMP-4/README.md) | Prohibits AIC, leaves room for AIA, and restricts or prohibits AI discussion. |
| [ACMP-5 — Prohibitive Protocol](protocols/ACMP-5/README.md) | Prohibits AIC and AIA, with strict restrictions or bans on AI discussion. |

All families must follow the five fundamental principles to qualify as official ACMP protocols. The variants are preliminary and may be refined.

## Optional clauses

[F — Frequency Limit and S — Separation](modules/README.md) are the only optional clauses. They may be combined within the base protocol's permitted scope. Community penalties and appeals remain outside ACMP's scope. Verified violations of Principle V by adopting administrators result in loss of official support under the [Terms of Service](TERMS.md), without affecting license rights.

## Participation

Suggestions, real-world moderation cases, terminology improvements, and translations are welcome through [Issues](https://github.com/Evan-Windproof/ACMP/issues) and pull requests. Please focus on the merits of the proposed rules rather than individual communities or AI vendors.

## License and terms of service

ACMP repository documentation and protocol texts are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE), SPDX: `CC-BY-4.0`. They may be used, shared and modified free of charge, including commercially, subject to the license. Attribution and indication of changes are required when sharing as specified by the license.

The [ACMP Terms of Service](TERMS.md) separately govern official listing and free support. Only officially listed protocols, adopted consistently with their provisions and the five fundamental principles, qualify for official support. Independently modified or unlisted protocols do not qualify unless officially listed in their own right. Permitted configuration is not modification. These support conditions do not limit the copyright permissions granted by CC BY 4.0.

Project initiated by [Evan Windproof](https://github.com/Evan-Windproof).
