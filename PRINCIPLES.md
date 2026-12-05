# ACMP Fundamental Principles

English | [简体中文](PRINCIPLES.zh-CN.md) | [繁體中文](PRINCIPLES.zh-TW.md) | [Home](README.md)

Version: v0.1.0-draft. The five principles below are mandatory design requirements for future ACMP protocols and their implementation. A protocol or optional module must not override them.

## I. Separation of core content and hosting platforms

An ACMP rule must regulate the core content actually being shared, not a platform or tool that merely hosts, presents, transmits, or publishes that content.

- Core content is the work, information, or substantive contribution that is the object of a submission. A carrier is the infrastructure or tool used to deliver it.
- AI involvement in the design, development, hosting or operation of a carrier does not, by itself, make the content carried by it AI-created or AI-assisted.
- If the carrier itself is being presented as the work (for example, the source code of a website or a software product), it is core content for that submission and is evaluated accordingly.
- A submission with multiple substantive components should be assessed component by component where practical. Content scope must not be expanded merely because components share a host.

Example: a human-researched history archive is not AI-created merely because its website was built with AI. If the website implementation is submitted as a programming project, its code is the core content in that context.

This principle concerns AI content management; it does not exempt a hosting service from independently applicable security, privacy or legal requirements.

## II. Non-discrimination and technological neutrality

An ACMP rule must not impose discriminatory restrictions on creators or selectively permit or prohibit AI tools on the basis of their brand, provider, origin or licensing model alone.

- A community must not require that AI-created or AI-assisted content be produced using a particular AI product.
- Equivalent content and conduct must be subject to the same criteria, regardless of creator identity, personal characteristics or community role.
- Content categories and involvement types may be treated differently under clear, generally applicable rules.
- Independent legal, privacy and security requirements may address demonstrable risks or obligations, not serve as a pretext for discriminatory content restrictions.

Example: a uniform ban on AI-created images may be compatible with this principle. A rule permitting identical images only when made with a named AI service is not.

## III. Clear boundaries

An ACMP rule must be public, understandable, and sufficiently specific for ordinary members and moderators to apply in practice.

The adopted standalone AI policy must identify:
- The core content and content categories covered, including whether AI-related discussion is regulated.
- The restricted involvement types and actions, applicable conditions, and exceptions.
- The affected channels, boards, submission contexts, policy version, and effective date, including treatment of earlier posts.
- The grounds and procedure for moderation decisions and the available means of review or appeal.

Broad wording such as "anything related to AI is forbidden" is insufficient without defining its scope and application. A moderator should not infer a violation solely from appearance, suspicion or an uncertain classification. Detailed evidence and appeal procedures are reserved for later phases.

## IV. Freedom of reference

A community may restrict or prohibit the publication of AI-generated content, but must not prohibit creators from consulting such content as a reference, learning material or source of inspiration.

- Merely referring to AI-generated content does not constitute AI creative involvement in the resulting work.
- Creators may independently reproduce or imitate its style, composition, colors or technical ideas.
- Directly copying, embedding or modifying generated material is not automatically mere reference; assess the actual core content under the applicable classification.
- This principle does not exempt creators from independently applicable copyright or other legal obligations.

## V. Recognition of human creation

A work must not be classified as AI-created or AI-assisted solely because its style, appearance or resemblance to AI-generated content suggests AI use.

- Where authentic, sufficient creation records establish that the relevant core content was independently created by a human, moderators must recognize it as human-created and must not classify it as AI content without reliable contrary evidence.
- Relevant evidence may include creation videos, software operation records, original project files, drafts, intermediate versions or version-control history. Evidence must correspond to the work and establish the creation process, not merely show later editing.
- AI detector results or stylistic impressions alone must not override valid evidence of human creation.
- Complete creation recordings must not be a universal prerequisite for publishing human-created works. Absence of a recording alone does not establish AI involvement.

## Application

These principles do not require a community to allow AI-created content. They constrain how a community defines and applies AI-specific restrictions. Ordinary community rules remain separate and applicable; AI-specific restrictions must not circumvent these principles by being placed in general rules.

See [Classification and terminology](CLASSIFICATION.md).
